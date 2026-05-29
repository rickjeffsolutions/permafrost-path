# PermafrostPath — System Architecture

**Last updated:** 2026-03-11 (but honestly I kept editing it after that, the date is a lie)
**Author:** me, obviously. also Reza touched the risk scoring section don't blame me for that part
**Status:** ~90% accurate. the webhook stuff is wrong, TODO fix before the Reykjavik demo

---

## Overview

PermafrostPath is a parametric insurance platform for infrastructure built on or near degrading permafrost zones. The core idea: instead of waiting for a claim adjuster to fly out to some pipeline in Yakutia and argue about whether the ground actually moved, we trigger payouts automatically when satellite + sensor data crosses predefined thresholds.

This doc covers the three main pipeline branches:

1. Data Ingestion (satellite, ground sensor, third-party feeds)
2. Risk Scoring Engine
3. Parametric Trigger + Payout Pipeline

There's also a "Policy Management" layer but Fatima is still building that and I don't want to document something that changes every week.

---

## High-Level Architecture

```
                        ┌──────────────────────────────┐
                        │       External Data Sources   │
                        │  (ESA, USGS, our IoT sensors) │
                        └────────────┬─────────────────┘
                                     │
                                     ▼
                        ┌──────────────────────────────┐
                        │      Ingestion Layer          │
                        │  (Kafka + custom connectors)  │
                        └────────────┬─────────────────┘
                                     │
                    ┌────────────────┼──────────────────┐
                    ▼                ▼                   ▼
             ┌──────────┐    ┌────────────┐    ┌─────────────────┐
             │  Raw Lake │    │  Normalizer│    │ Sensor Registry │
             │  (S3)     │    │  Service   │    │ (Postgres)      │
             └──────────┘    └─────┬──────┘    └─────────────────┘
                                   │
                                   ▼
                        ┌──────────────────────────────┐
                        │      Risk Scoring Engine      │
                        │  (Python, runs on ECS Fargate)│
                        └────────────┬─────────────────┘
                                     │
                    ┌────────────────┴──────────────────┐
                    ▼                                    ▼
          ┌──────────────────┐               ┌────────────────────┐
          │  Risk Score DB   │               │  Threshold Monitor  │
          │  (TimescaleDB)   │               │  (perpetual worker) │
          └──────────────────┘               └─────────┬──────────┘
                                                        │ TRIGGER
                                                        ▼
                                             ┌────────────────────┐
                                             │  Payout Orchestrator│
                                             │  (see section 5)   │
                                             └────────────────────┘
```

sorry the ASCII diagram is slightly off, it looked perfect in my terminal. Tobias said to just use Mermaid but I don't like how it renders in our wiki.

---

## 1. Data Ingestion Layer

### 1.1 Sources

We pull from:

- **ESA Sentinel-1 SAR** — surface deformation, updated ~6 days depending on orbit. We're using the Copernicus API, credentials in 1Password under `esa-copernicus-prod`. Rate limits are brutal, we batch requests overnight (UTC 02:00–05:00).
- **USGS permafrost ground temperature** — JSON feed, surprisingly stable. Endpoint: `https://perm.usgs.gov/api/v2/groundtemp` (not publicly documented, Dmitri found it)
- **Our own IoT sensors** — deployed at 14 sites so far (target was 40 by Q1, lol). MQTT over TLS, broker is at `mqtt.permafrost-path.io:8883`. Auth cert rotation is every 90 days, last rotated 2026-01-08, so... we need to do that soon. TODO: JIRA-3341
- **Norwegian Meteorological Institute (MET Norway)** — frost index data, FTP pull ugh. FTP in 2026. I'm not proud of this.
- **Planet Labs** — optical imagery for visual change detection. This is expensive and mostly used for report generation, not real-time triggering.

### 1.2 Kafka Topics

| Topic | Partition Count | Retention | Notes |
|-------|----------------|-----------|-------|
| `raw.sar.deformation` | 12 | 30d | SAR interferometry outputs |
| `raw.groundtemp` | 4 | 90d | USGS + our sensors merged |
| `raw.frostindex` | 4 | 60d | MET Norway primarily |
| `processed.risk_signals` | 8 | 180d | output of normalizer |
| `triggers.payout_events` | 2 | 365d | immutable once written |

Kafka runs on MSK. Topic `triggers.payout_events` has delete disabled — it's append-only for audit. Do NOT mess with this. Ask before touching. Seriously.

### 1.3 Normalizer Service

Converts everything into our internal `RiskSignal` protobuf schema. Source at `services/normalizer/`. The SAR-to-displacement conversion uses a factor of 0.057 rad/mm — this was calibrated against the Yamal Peninsula reference stations in Q3 2023 and I'm not changing it until we have more ground truth data.

---

## 2. Sensor Registry

Simple Postgres DB. Stores:
- sensor_id, lat/lon, installation date, site name
- associated policy IDs (one sensor can be linked to multiple policies, although this is rare)
- hardware type + firmware version (firmware updates are a whole mess, tracked separately)
- calibration history

Schema migrations in `db/migrations/`. We use Flyway. Do not run migrations manually against prod. I'm looking at you, Reza.

API: `GET /sensors/{id}`, `GET /sensors?bbox={minLat},{minLon},{maxLat},{maxLon}`. The bbox query is slow for large areas, we have a GIN index but it's still not great. CR-2291 is open on this.

---

## 3. Risk Scoring Engine

This is the core of the product. Python service, lives in `services/risk-scorer/`.

### 3.1 Signal Fusion

We combine three primary signals:

1. **Ground temperature trend** — exponential weighted moving average over 90 days. Weights calibrated against historical thaw events in Alaska North Slope (2018–2024 dataset, ~847 station-years of data — this number matters for our Lloyd's filing, don't change it)
2. **Surface displacement velocity** — derived from SAR, mm/year. Threshold varies by infrastructure type (pipeline vs. road vs. building foundation)
3. **Active layer thickness change** — from our sensors where available, interpolated from temperature+frost index elsewhere

Output is a composite `thaw_risk_index` (TRI) from 0.0 to 1.0. Anything above 0.72 goes to the threshold monitor. Why 0.72? It's in the actuarial memo from March 2025. Basically it's where false positive rate becomes acceptable for our current sensor density.

### 3.2 Model Details

I keep meaning to write this up properly. For now: it's gradient boosting (XGBoost, not LightGBM, don't ask). Feature engineering is in `risk_scorer/features.py`. The model artifact is in S3 at `s3://permafrost-models/prod/tri_model_v4.pkl`. v3 is still there as fallback.

v4 was promoted 2026-02-14. v5 is in training, blocked on getting labeled data from the Svalbard sites — Ingrid is handling this.

**Known issue:** the model underperforms on coastal permafrost relative to continuous permafrost zones. We have a correction factor (`coastal_bias_correction = 1.14`) hardcoded in `scoring.py` line 203. Это временно, обещаю.

### 3.3 Infrastructure

Runs as ECS Fargate tasks. Scoring jobs triggered by Kafka consumer in `risk_scorer/consumer.py`. Each message from `raw.groundtemp` or `raw.sar.deformation` triggers a rescore for affected sensor/policy combos.

Compute: 4 vCPU / 16GB per task, scales up to 20 concurrent tasks during batch SAR processing windows. Costs are... not ideal. See cost dashboard. Tobias has opinions.

---

## 4. Threshold Monitor

Perpetual worker (`services/threshold-monitor/`), subscribes to TimescaleDB continuous aggregates via LISTEN/NOTIFY. When a policy's TRI crosses its trigger threshold, it emits a `TriggerEvent` to `triggers.payout_events`.

Thresholds are per-policy and set at underwriting. They're in the Policy DB (Fatima's domain). We pull them on startup and refresh every 10 minutes. This is fine until we have >10,000 active policies, at which point we'll need to rethink. Currently we have 47. So fine.

The monitor also handles hysteresis — to prevent rapid trigger/de-trigger oscillation we require the TRI to exceed threshold for 3 consecutive evaluation windows (each window = 6 hours). This was Reza's idea and it's actually good.

---

## 5. Payout Orchestrator

Listens to `triggers.payout_events`. For each event:

1. Validates the trigger against policy terms (is this peril covered? is the policy active? any exclusions?)
2. Calculates payout amount — parametric, so it's a formula based on TRI value at trigger time + policy coverage tier
3. Initiates bank transfer via our payment processor (currently Stripe, moving to direct ACH eventually — JIRA-4102)
4. Sends notification to policyholder (email + SMS)
5. Writes audit record to `audit.payout_log`

This pipeline must be idempotent. We use the Kafka message offset as idempotency key. This has been tested. Mostly.

The payout calculation formula is in `orchestrator/payout.py::calculate_payout()`. The actuarial team reviews this quarterly. Do NOT change this function without sign-off from Linnea.

---

## 6. Infrastructure & Deployment

- **Cloud:** AWS (eu-north-1 primary, us-east-1 for some non-prod stuff and the Planet Labs integration for weird latency reasons)
- **IaC:** Terraform in `infra/`. State in S3 + DynamoDB lock. Don't run `terraform apply` directly, use the GitHub Actions workflow.
- **CI/CD:** GitHub Actions. Main pipeline: lint → test → build → deploy to staging → smoke test → manual approve → prod. Prod deployments require 2 approvals.
- **Secrets:** AWS Secrets Manager for most things. There are some exceptions. They are being cleaned up. (JIRA-2887, open since August, I know)
- **Observability:** Datadog for metrics/logs, PagerDuty for alerts. On-call rotation is in PagerDuty, currently just me and Tobias. Fatima is joining the rotation next sprint.

---

## 7. Data Retention & Compliance

Raw satellite data: 7 years (regulatory requirement, Norwegian insurance law + Lloyd's requirements)
Risk scores: 7 years
Payout records: 10 years, do not touch

GDPR applies to policyholder PII. We have a DPA with our payment processor. Sensor data is not PII (it's geographic readings). Legal reviewed this in 2025-Q2.

---

## 8. Known Issues / TODO

- [ ] Webhook delivery for trigger events is unreliable, we retry 3x but error handling is bad. See `#441` in the GitHub issues.
- [ ] The MET Norway FTP client will timeout on large monthly files. Workaround: it auto-retries at 03:00 UTC. Real fix in progress.
- [ ] Sensor firmware OTA update pipeline is not documented anywhere. It exists. Mostly.
- [ ] No disaster recovery runbook. I keep saying I'll write one.
- [ ] TimescaleDB continuous aggregate refresh interval is 1 hour — this means there's up to 1 hour lag between a sensor reading and a potential trigger. This is a known business risk, documented in the product spec. Underwriters know.
- [ ] bbox query performance (see CR-2291 above)

---

## Appendix: Glossary

**TRI** — Thaw Risk Index, our composite risk score 0.0–1.0
**ALT** — Active Layer Thickness
**SAR** — Synthetic Aperture Radar
**Parametric insurance** — insurance that pays automatically when a predefined measurable event occurs, no loss assessment needed
**Continuous permafrost** — ground that is at or below 0°C for at least 2 consecutive years, 90-100% areal coverage
**Sporadic/discontinuous permafrost** — patchy, more sensitive to warming, our worst-case policies

---

*nb: если найдёшь что-то совсем сломанное в этом документе, напиши мне в Slack а не открывай PR на документацию в 2 часа ночи*