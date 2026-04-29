# Changelog

All notable changes to SludgeSovereign are noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-03-14

- Hotfix for the permit expiration alert that was firing 30 days late on leap year boundary — caught this because a plant in Ohio almost missed their Class A biosolids renewal (#1337)
- Fixed edge case in the 503 pathogen reduction calculator when log reduction values came in as strings from certain SCADA vendors
- Minor fixes

---

## [2.4.0] - 2026-01-28

- Rewrote the exceedance event flagging pipeline to batch telemetry ingestion instead of processing row-by-row — load on the DMR generation side dropped significantly on larger plants (#892)
- Added support for vector sum metal concentration thresholds alongside the cumulative pollutant loading limits, which several users had been asking about for a while
- Land application site map now pulls permit boundary coordinates directly from the state database sync instead of requiring manual shapefile uploads
- Discharge Monitoring Report templates updated to reflect the revised Part 503 ceiling concentrations — this was overdue honestly (#441)

---

## [2.3.2] - 2025-11-06

- Patched a crash that happened when SCADA telemetry came in with out-of-order timestamps during a DST rollover. Classic. (#901)
- Performance improvements
- The Class B vector attraction reduction checklist was showing the wrong options when anaerobic digestion retention time fell below 15 days — fixed

---

## [2.3.0] - 2025-08-19

- Initial cut at the audit trail module — every permit status change and exceedance acknowledgment is now logged with a timestamp and user ID, which is what everyone kept asking for before renewals
- SCADA connector now handles dropped packets from Allen-Bradley PLCs without stalling the whole ingestion queue (#778)
- Overhauled the dashboard summary cards to surface the metrics that actually matter during an inspection instead of just everything at once
- Performance improvements and a few small UI fixes I noticed while demoing