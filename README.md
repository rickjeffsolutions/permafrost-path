# PermafrostPath
> Infrastructure insurance for the ground that is slowly becoming a swamp

PermafrostPath ingests satellite InSAR subsidence data, borehole temperature logs, and climate model outputs to give Arctic infrastructure operators a real-time risk score for their pipelines, roads, and buildings before they tilt sideways into the tundra. It ties directly into parametric insurance triggers so your policy pays out automatically when ground temps breach threshold — no adjuster required, no arguing. If you're building anything on permafrost and you don't have this, you're playing geological roulette with nine-figure assets.

## Features
- Real-time ground deformation scoring from multi-source satellite InSAR feeds
- Parametric insurance trigger engine with sub-72-hour payout resolution across 14 configurable threshold types
- Direct integration with Arctic Climate Futures Model (ACFM) ensemble outputs for 10-year subsidence projection
- Automated borehole telemetry ingestion, normalization, and anomaly detection — zero manual entry
- Infrastructure asset registry with tilt-angle drift tracking and geofenced alert routing

## Supported Integrations
ESA Copernicus, Alaska Division of Geological & Geophysical Surveys, ArcticSense, BoreholeCloud, Munich Re Parametric API, GeoRiskBase, Sentinel Hub, PolarEdge, Lloyd's Syndicate Connect, CMIP6 Data Portal, PermaSat, IceWatch Pro

## Architecture
PermafrostPath runs as a set of loosely coupled microservices behind an internal event bus — ingest, scoring, trigger, and notification layers are fully independent and can be scaled or swapped without touching the core risk model. Subsidence time-series data is persisted in MongoDB, which handles the high write throughput from concurrent satellite pass ingestion without flinching. The parametric trigger engine keeps its evaluation state in Redis for long-term threshold history so alert context survives across restarts. Every component speaks JSON over gRPC internally, and the whole thing deploys to bare-metal or Kubernetes with a single config flag.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.