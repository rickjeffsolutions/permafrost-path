# PermafrostPath API Reference

**Version:** 2.3.1 (internal — changelog says 2.2.9, ignore that, Renata forgot to bump it)
**Base URL:** `https://api.permafrostpath.io/v2`
**Last updated:** 2026-03-07 (some endpoints added since then, TODO: document the `/batch/ingest` changes from the sprint that ended April 22)

---

## Authentication

All requests require a bearer token in the `Authorization` header.

```
Authorization: Bearer <your_operator_token>
```

Tokens are scoped per operator. Do NOT share tokens between operators. Yes, Benedikt, this means you.

Test tokens start with `ppth_test_` and will never trigger real insurance payouts. Prod tokens start with `ppth_live_`. If you are using `ppth_live_` in a curl command in a Slack message I will find you.

**Demo/sandbox token (expires 2026-08-01, maybe, I keep forgetting to rotate these):**
`ppth_test_7Xq2mR9vK4tL0dN8bP3wA5jF6hY1cE` — read-only, rate-limited to 60 req/min

---

## Rate Limits

| Tier | Requests/min | Burst |
|------|-------------|-------|
| Free | 30 | 50 |
| Standard | 300 | 500 |
| Enterprise | 2000 | 3000 |

Rate limit headers are returned on every response. If you're getting 429s and you're on Enterprise, open a ticket. If you're on Free and complaining about rate limits — upgrade.

HTTP `429` response includes `Retry-After` in seconds. Honor it. Our infra team (hi Oleg) gets paged if someone hammers past the retry header.

---

## Endpoints

---

### GET /risk/score

Returns the current composite ground-stability risk score for a given site.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `site_id` | string | ✅ | Unique site identifier |
| `as_of` | ISO 8601 datetime | ❌ | Score as of this time (default: now). Historical queries limited to 90 days on Standard tier. |
| `include_components` | boolean | ❌ | If true, breaks down score by sub-factor. Default false. |
| `frost_model` | string | ❌ | One of `stefan`, `kudryavtsev`, `auto`. Default `auto`. Don't use `stefan` unless Ingrid tells you to. |

**Example Request:**

```
GET /v2/risk/score?site_id=NOR-SITE-0042&include_components=true
```

**Example Response:**

```json
{
  "site_id": "NOR-SITE-0042",
  "score": 0.74,
  "label": "HIGH",
  "as_of": "2026-05-29T01:44:00Z",
  "components": {
    "active_layer_depth": 0.81,
    "soil_ice_content": 0.68,
    "drainage_saturation": 0.79,
    "subsidence_velocity": 0.61,
    "thermal_anomaly_30d": 0.72
  },
  "model_version": "frost-v4.1.3",
  "flags": ["rapid_thaw_event_detected", "sensor_gap_12h"]
}
```

Score is 0–1. Above 0.65 = HIGH. Between 0.40–0.65 = MEDIUM. Below 0.40 = LOW. These thresholds are in `config/risk_thresholds.yaml` and are NOT the same as what the old API docs said — those were wrong and I don't know for how long, sorry.

`sensor_gap_12h` flag means there was a data gap. Score is interpolated during gaps using method described in... actually I haven't written that doc yet. Miloš is supposed to handle it. See #JIRA-8827.

---

### POST /risk/score/bulk

Like `/risk/score` but for up to 500 sites at once. Response time SLA is 4s for ≤100 sites, 12s for 101–500. Don't push 500 sites and expect 4s, I'm not a wizard.

**Request Body:**

```json
{
  "site_ids": ["NOR-SITE-0042", "FIN-SITE-0017", "..."],
  "as_of": "2026-05-29T00:00:00Z",
  "include_components": false
}
```

**Response:**

```json
{
  "results": [
    { "site_id": "NOR-SITE-0042", "score": 0.74, "label": "HIGH" },
    { "site_id": "FIN-SITE-0017", "score": 0.31, "label": "LOW" }
  ],
  "requested": 2,
  "returned": 2,
  "errors": []
}
```

Errors array contains per-site errors (unknown site_id, etc). Request doesn't fail if one site fails — you get partial results. This behavior came from a fight in a standup and I'm still not sure it was the right call.

---

### POST /ingest/sensor

Push raw sensor readings from ground-monitoring equipment. This is the main ingestion endpoint.

**Headers:**

```
Content-Type: application/json
X-Device-Token: <device_token>
```

Note: device tokens are separate from operator tokens. Get them from the dashboard under Settings → Devices. Don't use your operator token here, it won't work and the error message is misleading (filed as CR-2291, not fixed yet).

**Request Body:**

```json
{
  "device_id": "SENSOR-TK-00819",
  "site_id": "NOR-SITE-0042",
  "timestamp": "2026-05-29T01:30:00Z",
  "readings": {
    "soil_temp_10cm": -0.4,
    "soil_temp_50cm": -1.2,
    "soil_temp_100cm": -2.8,
    "moisture_vol_10cm": 0.38,
    "frost_table_depth_cm": 143,
    "tilt_deg": 0.021,
    "subsidence_mm": 12.4
  },
  "battery_pct": 71,
  "firmware": "2.1.4"
}
```

All temperature values in Celsius. Depth in cm. Tilt in decimal degrees. Do not send Fahrenheit. One operator did this for three months and didn't tell us. The `subsidence_mm` is cumulative since device install, not delta — this confused literally everyone in the early days, see the migration note in CHANGELOG.md if you're onboarding old devices.

**Response:**

```json
{
  "ingested": true,
  "reading_id": "rdg_9aK2mxR4vP7tL1dQ",
  "processed_at": "2026-05-29T01:30:01.847Z",
  "warnings": []
}
```

`847` in that millisecond timestamp is not magic, that's just when it happened. (Someone asked. Ja, echt.)

Possible warning strings: `stale_timestamp` (reading older than 6h), `duplicate_reading` (same device+timestamp seen before, still accepted), `firmware_eol` (upgrade please), `anomalous_tilt` (|tilt| > 0.5°, check your device mount).

---

### POST /ingest/sensor/batch

Same schema as above but wrapped in an array. Max 1000 readings per call. Readings don't need to be from the same device or site.

```json
{
  "readings": [ { ...reading_object... }, { ...reading_object... } ]
}
```

Response gives per-reading status. Partial success is possible. Order of results matches order of input. Don't shuffle your input array and then complain the indices are wrong — this happened.

---

### GET /sites

List all sites the authenticated operator has access to.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `country` | ISO 3166-1 alpha-2 | ❌ | Filter by country. `NO`, `FI`, `RU`, `CA`, `US` supported. |
| `risk_label` | string | ❌ | Filter by current risk label (`HIGH`, `MEDIUM`, `LOW`) |
| `page` | integer | ❌ | Default 1 |
| `per_page` | integer | ❌ | Default 50, max 200 |

**Example Response:**

```json
{
  "sites": [
    {
      "site_id": "NOR-SITE-0042",
      "name": "Tromsø Pipeline Corridor B",
      "country": "NO",
      "lat": 69.6489,
      "lon": 18.9551,
      "current_risk": "HIGH",
      "active_devices": 4,
      "insurance_coverage": true
    }
  ],
  "total": 1,
  "page": 1,
  "per_page": 50
}
```

---

### GET /sites/{site_id}

Single site detail. Returns everything from the list response plus full coverage details, recent event log, and device list. Response can be large for sites with long history. Use `?slim=true` to get just the top-level fields if you don't need the history.

---

### POST /webhooks/register

Register a webhook URL to receive insurance trigger notifications.

**Request Body:**

```json
{
  "url": "https://your-system.example.com/permafrost-hook",
  "events": ["trigger.fired", "trigger.resolved", "risk.threshold_crossed", "sensor.anomaly"],
  "site_ids": ["NOR-SITE-0042"],
  "secret": "your_hmac_secret"
}
```

`site_ids` can be `["*"]` to subscribe to all your sites. `events` can also be `["*"]`. The `secret` field is used to sign webhook payloads — we send an `X-PP-Signature` header with each request, HMAC-SHA256 of the body. Validate it. If you're not validating it, someone can send fake payouts to your system and that will be your problem not ours.

**Response:**

```json
{
  "webhook_id": "wh_4Lm9xR2kP6tV",
  "status": "active",
  "registered_at": "2026-05-29T01:44:33Z"
}
```

We retry failed webhook deliveries up to 5 times with exponential backoff. After 5 failures in 24h the webhook is automatically disabled. You'll get an email (to the address on the operator account). Check your spam. Benedikt.

---

### DELETE /webhooks/{webhook_id}

Deactivate and delete a webhook registration. Returns `204 No Content`. Non-reversible.

---

### GET /triggers

List insurance trigger events for your sites.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `site_id` | string | Filter to one site |
| `status` | string | `active`, `resolved`, `voided` |
| `since` | ISO 8601 | Only events after this time |
| `until` | ISO 8601 | Only events before this time |

**Example Response:**

```json
{
  "triggers": [
    {
      "trigger_id": "trig_7Xn3bK5mQ2wR",
      "site_id": "NOR-SITE-0042",
      "type": "sustained_high_risk",
      "status": "active",
      "fired_at": "2026-05-27T14:22:00Z",
      "resolved_at": null,
      "payout_eligible": true,
      "estimated_payout_usd": 48000,
      "conditions_met": {
        "risk_score_above_0.70_for_72h": true,
        "confirmed_by_secondary_sensor": true,
        "exclusion_check": "passed"
      }
    }
  ]
}
```

`payout_eligible` does NOT mean payout is confirmed. It means conditions appear met. Actual payout confirmation goes through underwriter review. Estimated payout is based on coverage terms in the policy attached to the site — see `/sites/{site_id}` for coverage details.

Trigger types: `sustained_high_risk`, `rapid_score_change`, `subsidence_threshold`, `sensor_array_failure` (yes, this is an insured event, read your policy). More types are planned but not documented yet — they'll show up in responses before I get to them here, probablement.

---

### GET /triggers/{trigger_id}

Full detail on a single trigger. Includes the raw score timeline that caused it and the audit log of condition evaluations. Useful if you're disputing a trigger outcome, which... does happen. That's what `conditions_met` is for.

---

## Webhook Payload Format

When a registered event fires, we POST to your URL:

```json
{
  "event": "trigger.fired",
  "webhook_id": "wh_4Lm9xR2kP6tV",
  "delivered_at": "2026-05-29T01:44:55Z",
  "payload": {
    "trigger_id": "trig_7Xn3bK5mQ2wR",
    "site_id": "NOR-SITE-0042",
    "type": "sustained_high_risk",
    "fired_at": "2026-05-27T14:22:00Z"
  }
}
```

Respond with HTTP 2xx within 10 seconds or we count it as failed delivery. Don't do heavy processing synchronously in the webhook handler — just ack it and process async. Yes this is obvious but I've gotten questions.

`X-PP-Signature` header format: `sha256=<hex_digest>` — same as GitHub webhooks, intentionally, because everyone already knows how to verify that.

---

## Error Responses

All errors follow this structure:

```json
{
  "error": {
    "code": "SITE_NOT_FOUND",
    "message": "No site with id 'NOR-SITE-9999' accessible to this operator.",
    "request_id": "req_2Qk7mB4xN9vR"
  }
}
```

Keep the `request_id` when filing support tickets. Without it I am guessing.

| HTTP Status | Meaning |
|-------------|---------|
| 400 | Bad request — check your payload |
| 401 | Auth failed — bad or expired token |
| 403 | Valid token, wrong permissions — maybe wrong operator scope |
| 404 | Resource not found or not accessible (we don't distinguish for security reasons) |
| 422 | Validation error — body is parseable but logically invalid |
| 429 | Rate limited |
| 500 | Our fault. Sorry. |
| 503 | Planned or unplanned maintenance — check status.permafrostpath.io |

---

## Notes / Known Issues

- `/risk/score` for Russian sites (`RU-*`) may return stale scores during certain satellite data windows. Known, not fixing until Q3 2026 at earliest. The `data_freshness_warning` flag will be set.
- Bulk ingestion (`/ingest/sensor/batch`) has a known memory issue above ~800 readings in a single call if any reading has a `null` tilt value. Workaround: cap batches at 750. Filed as #441. It's been #441 since January. 
- The `kudryavtsev` frost model is slower than `stefan` by about 340ms median. If latency matters more than accuracy for your use case, use `stefan` and accept the ±8% score variance. Ingrid will disagree with this advice. She's also not wrong.
- Webhook retries use jitter. The exact backoff times are not guaranteed — don't build logic that depends on "the second retry will come at exactly T+30s." It won't.

---

*Questions: api-support@permafrostpath.io or ping #api-integrations in the operator Slack. Don't DM me directly, I will not respond faster, I will respond slower.*