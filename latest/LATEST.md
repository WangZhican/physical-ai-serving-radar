# Latest Physical AI Serving Radar

Latest checkpoint: **2026-11-29 07:00 CST** (PHYSICAL_AI_SERVING_20261129_0728_CURRENT_RUNdbb48e9d_S20261128T232826Z).

- Coverage: rolling 24h **NOT_COVERED**; rolling 168h **PASS_SOURCE_CENSUS_ONLY**.
- Main-trunk neighborhood: 46/46 queries passed; searched, not coverage.
- Promotions: **0**; candidate evidence remains in progress.
- Scheduler: 07:00 attempt failed at 2026-11-28T23:53:29.643841Z after partial source census; follow-up catch-up completed; 08:00 run f63665b0-2108-8321-a1fa-e44c11d42114 started at 2026-11-28T23:59:56.169909Z (distinct new Run ID; worker liveness not yet proven); task remains enabled.
- Full heartbeat: [2026-11-29 07:00](hourly/2026-11-29-0700.md).
- Coverage details: [coverage.json](coverage.json).


## Reconciliation status — 2026-11-29T08:30:15+08:00
- The 07:00 checkpoint is sealed and its public heartbeat was independently verified before this correction. Coverage remains open: rolling-24h NOT_COVERED, rolling-168h SOURCE_CENSUS_ONLY, main trunk SEARCHED_NOT_COVERED, formal promotions 0.
- Manifest reconciliation is OPEN; stored orphan observations disagree (PAPER_MANIFEST 487, PDF_DOWNLOAD_MANIFEST 525, latest detailed 11/17 audit last observed 493). These are stale stored observations, not a fresh 11/29 inventory.
- The distinct 08:00 registry run f63665b0-2108-8321-a1fa-e44c11d42114 is in_progress and trigger-verified; worker liveness/artifact progress are not yet proven. The task remains enabled.
