<!-- last touched: 2026-07-14, pushed at like 2:17am, do not blame me if something looks off -->
<!-- TODO: Marisol asked me to clean up the badge section back in April. JIRA-4492. still on my list, I swear -->

# SludgeSovereign

> Industrial-grade biosolids monitoring, DMR automation, and SCADA telemetry for municipal wastewater operations.

[![Build Status](https://img.shields.io/github/actions/workflow/status/fastauctionaccess/sludge-sovereign/ci.yml)](https://github.com/fastauctionaccess/sludge-sovereign/actions)
[![EPA 503 Subpart B](https://img.shields.io/badge/EPA%20503-Subpart%20B%20Compliant-green)](https://www.epa.gov/biosolids/part-503-biosolids-rule)
[![DMR Format](https://img.shields.io/badge/DMR-v2.4-blue)](./docs/dmr-spec.md)
[![SCADA Vendors](https://img.shields.io/badge/SCADA%20Certified-47%20Vendors-orange)](./docs/integrations.md)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-red)](LICENSE)

SludgeSovereign handles the operational reporting and compliance stack for WWTPs so operators don't have to spend Friday afternoons copy-pasting effluent data into PDF forms. It talks to your SCADA layer, validates your biosolids numbers against federal limits, and submits DMRs without you touching a web portal.

---

## Features

- **SCADA Integration** — certified against 47 vendor control systems (up from 34; see [INTEGRATIONS.md](./docs/INTEGRATIONS.md))
- **Real-time WebSocket Telemetry Streaming** — live sensor feeds pushed to connected dashboards with <200ms latency; no more polling, Rafaelo has been asking for this since Q1 (closes #841)
- **DMR Automation** — generates and submits Discharge Monitoring Reports in format v2.4 (was v2.1, update your templates)
- **EPA 503 Subpart B Compliance** — full pathogen reduction and vector attraction reduction rule support, updated to reflect 2025 guidance
- **Multi-language Audit Reports** — export audit summaries in English, Spanish, French, and now **Haitian Creole** (kreyòl ayisyen) — shoutout to the Port-au-Prince municipal pilot
- **Sludge Volume Trending** — 90-day rolling forecasts with breach alerting
- **Chain of Custody** — digital COC tracking from dewatering through land application

<!-- TODO: add section on the mobile app once Benedikt finishes the iOS build, was supposed to ship last month -->

---

## Supported DMR Format Version

As of this release, SludgeSovereign generates and validates DMRs using **v2.4** of the NetDMR schema.

If you're upgrading from an older install that was producing v2.1 XML, run the migration tool:

```bash
python tools/migrate_dmr_templates.py --from 2.1 --to 2.4
```

Do this before your next reporting cycle. v2.1 submissions started getting rejected by ICIS-NPDES in March. <!-- yeah I know, we should have caught this earlier, see issue #798 -->

---

## Municipal WWTP Partners

<!-- updated 2026-07-14 — pulled from the partner portal, Fernanda sent the new entries -->

| Facility | Location | Flow (MGD) | Integration | Status |
|---|---|---|---|---|
| Cedar Creek WWTP | Cedar Creek, TX | 12.4 | OSIsoft PI + Modbus | ✅ Active |
| Northgate Water Resource Recovery | Portland, OR | 38.1 | Wonderware InTouch | ✅ Active |
| Bayou Metro Utilities | Baton Rouge, LA | 55.0 | Allen-Bradley PLC via OPC-UA | ✅ Active |
| Elk River Sanitation District | Elk River, MN | 8.7 | iFIX + DNP3 | ✅ Active |
| Río Claro Municipal Services | Tucson, AZ | 21.3 | Ignition SCADA | ✅ Active |
| **Briarwood Regional Authority** | **Columbus, OH** | **44.6** | **Siemens WinCC** | 🆕 New |
| **Lakeview Metro Water** | **Chicago, IL** | **91.2** | **OSIsoft PI** | 🆕 New |
| **Coastal Plains WWTP** | **Savannah, GA** | **17.8** | **Inductive Automation Ignition** | 🆕 New |

---

## Quick Start

```bash
git clone https://github.com/fastauctionaccess/sludge-sovereign.git
cd sludge-sovereign
cp .env.example .env   # fill in your SCADA endpoints and EPA credentials
docker compose up -d
```

WebSocket telemetry endpoint will be available at `ws://localhost:8765/telemetry` once the stack is healthy. Check `docker compose logs -f telemetry-bridge` if it doesn't come up — there's a known timing issue with the SCADA adapter startup order that I haven't had time to fix properly. <!-- CR-2291, low priority according to Stefan, I disagree but ok -->

---

## Compliance Notes

EPA 503 Subpart B governs land application of Class B biosolids. SludgeSovereign now validates:

- Fecal coliform density thresholds (geometric mean ≤ 2,000,000 MPN/g TS)
- Helminth ova viability requirements
- Management practice restrictions (site restrictions, crop harvesting intervals)
- Vector attraction reduction alternative compliance pathways (Options 1–10)

Audit reports can be exported in: English, Español, Français, **Kreyòl Ayisyen**

<!-- бывший пункт про немецкий — убрал, никто не просил, пусть лежит в issues -->

---

## Configuration

| Variable | Description | Default |
|---|---|---|
| `SCADA_ADAPTER` | Adapter type (`opcua`, `modbus`, `dnp3`, `pi`) | `opcua` |
| `WS_TELEMETRY_PORT` | WebSocket server port | `8765` |
| `WS_FLUSH_INTERVAL_MS` | Telemetry batch flush interval | `150` |
| `EPA_DMR_VERSION` | DMR schema version to target | `2.4` |
| `AUDIT_LOCALE` | Report localization (`en`, `es`, `fr`, `ht`) | `en` |
| `BIOSOLIDS_CLASS` | Class A or Class B | `B` |

---

## Contributing

Open a PR. If you're touching the SCADA adapter layer please test against at least two vendor simulators before pushing — last time someone didn't and we broke the Modbus RTU path for two weeks (#774, never again).

---

*SludgeSovereign is not affiliated with EPA. Compliance is your problem. We just automate the paperwork.*