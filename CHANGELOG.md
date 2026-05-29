# CHANGELOG

All notable changes to PermafrostPath are documented here.

---

## [2.4.1] - 2026-05-14

- Hotfix for borehole temperature ingestion pipeline occasionally dropping the last record in a log batch when the station ID contained a hyphen (#1337). No idea how this survived testing for so long.
- Tweaked the InSAR subsidence delta thresholds for the Siberian coastal zone presets — the old values were too aggressive and triggering false risk escalations on seasonal frost heave that was completely normal
- Minor fixes

---

## [2.4.0] - 2026-03-28

- Parametric insurance trigger logic now supports multi-condition chaining, so you can require both a ground temp breach *and* a minimum subsidence rate before the payout fires (#892). Single-condition triggers still work exactly as before, this is purely additive
- Rebuilt the climate model output adapter to handle CMIP6 ensemble members properly — previously it was just averaging everything together which was honestly a little embarrassing in retrospect
- Improved risk score recalculation latency on the pipeline asset type by about 30-40%, mostly by caching the geotechnical layer lookups that were happening on every update cycle for no good reason
- Performance improvements

---

## [2.3.2] - 2026-01-09

- Fixed a regression where the road segment risk overlay would render with a one-epoch lag after a manual threshold override (#441). The map looked fine but the underlying score being passed to downstream webhooks was stale
- Adjusted active layer depth estimates for warm permafrost zones (mean annual ground temp above -2°C) to pull from the updated IPA reference tables. Previous estimates were underestimating thaw penetration in those edge cases

---

## [2.2.0] - 2025-08-03

- First release with real-time subsidence velocity alerting — if a monitored asset's InSAR-derived displacement rate crosses a configurable mm/year threshold, operators get a push notification without having to pull the dashboard. Been on the roadmap forever, glad it's finally in
- Added building footprint asset type alongside pipelines and roads. The risk scoring model for structures leans more heavily on soil bearing capacity loss estimates than the linear infrastructure models do, so there was a fair amount of new domain logic involved
- Overhauled the tenant settings UI for threshold management; the old version was confusing and I kept getting support emails about it
- Minor fixes