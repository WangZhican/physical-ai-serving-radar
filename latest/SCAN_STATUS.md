# Scan Status

Checkpoint: PHYSICAL_AI_SERVING_20261129_0728_CURRENT_RUNdbb48e9d_S20261128T232826Z

Status: **PARTIAL_COVERAGE_IN_PROGRESS**. Rolling 24h remains **NOT_COVERED**; rolling 168h is **PASS_SOURCE_CENSUS_ONLY**. Main-trunk queries are search evidence only and do not upgrade coverage.

24h anomaly handling: OAI exact=0; Atom status=INCOMPLETE; official API fallback SEARCHED_ZERO_EXACT_WINDOW_NOT_COVERED; first-party HTML/metadata FALLBACK_ATTEMPTED_NOT_COVERED.

Formal promotions: **0**. Scheduler: 07:00 attempt failed at 2026-11-28T23:53:29.643841Z; follow-up catch-up completed; 08:00 run f63665b0-2108-8321-a1fa-e44c11d42114 is in_progress with liveness unverified; task remains enabled.
Next frontier: candidate evidence classification, official first-party fallbacks, main-trunk/cs.LG work, and public sync.


## Reconciliation and scheduler observation — 2026-11-29T08:30:15+08:00
- 24h: NOT_COVERED (OAI exact-window 0; Atom incomplete; official date-filter fallback also returned 0 exact-window). 168h: PASS_SOURCE_CENSUS_ONLY. Main trunk: 46/46 queries searched, not coverage.
- Manifest reconciliation: OPEN. PAPER_MANIFEST 487 stored orphan-valid; PDF_DOWNLOAD_MANIFEST 525; latest detailed 11/17 audit last observed 493. Stale/inconsistent; not revalidated on 11/29. Legacy trailing alias 487 is not an independent measurement.
- 07:00 run dbb48e9d-538c-832c-a82f-469c8ea6710b failed after source census and was recovered; 08:00 run f63665b0-2108-8321-a1fa-e44c11d42114 is a distinct, trigger-verified in-progress run with liveness unproven. Task remains enabled; next 09:00 trigger unverified.
- Formal promotions: 0. No candidate is promoted until PDF, manifest linkage, classification, and public checkpoint gates close.
