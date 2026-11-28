# Scan Status

- Checkpoint: **2026-11-29 06:00 CST**
- Latest substantive update: **2026-11-29 06:52 CST**
- Overall status: **PARTIAL_COVERAGE_IN_PROGRESS**
- Formal promotions: **0**; coverage closed: **false**.

## Coverage

- Rolling 24h: **NOT_COVERED**. OAI exact-window result was zero and the Atom page was incomplete. Official API/date-filter and first-party HTML/metadata fallback routes did not close the exact window; no coverage credit is assigned.
- Rolling 168h: **PASS_SOURCE_CENSUS_ONLY**. OAI and Atom each returned 1,825 unique IDs with matching sets. This is a source-census result, not semantic coverage closure.
- cs.LG fallback/cross-list: 1,234 unique records, 977 cross-listed, 106 direct-category matches.
- Main-trunk neighborhood: 46/46 queries passed, 268 unique results and 137 outside the direct-category census. **SEARCHED_NOT_COVERED**.

## Candidate adjudication

- 20 official abstracts fetched successfully (HTTP 200) and adjudicated: 0 CORE_SYS, 13 SYS_ALG_BOUNDARY, 3 SYSTEMS_ADJACENT, 4 REJECT.
- 283 high-signal records remain unclassified. Abstract-only adjudication is not a formal promotion; first-party full text is still required.
- Next full-text targets: PrimeSim, FRED, EKR, Graph Anchors and GOLD-SLAM.

## PDF retry

- Three due retries were attempted; **no new legal PDF was resolved**.
- Eevee (10.1145/3767295.3769389): ACM PDF/ePDF/landing endpoints returned HTTP 403; HKUST portal exposed metadata only.
- ROSGM (10.1109/RTAS58335.2023.00015): IEEE endpoints returned HTTP 202 HTML; CityUHK exposed metadata only; an arXiv result was rejected because title/author identity did not match.
- TILDE (10.1109/DS-RT58998.2023.00010): IEEE endpoints returned HTTP 202 HTML; proceedings TOC, researcher record, author homepage and lab notice exposed metadata but no DOI-matching PDF.
- PDF manifest: 868 valid, 3 pending, 0 invalid, 525 orphan-valid files and 487 trailing-list entries. Paper manifest remains 417 canonical records / 418 raw rows and was not mutated. Retry again only after the seven-day cooldown or a new legal first-party route.

## Run identity and next frontier

- Run ID: cd6d8ed9-f548-8321-9485-e198643185f3 (registry started_at changed from 2026-11-28T22:04:49.529390Z to 2026-11-28T22:32:43.942835Z; this source snapshot is diagnostic-only for the latest registry start)
- The automation registry still reports the run as in_progress, but no active local worker lock was observed. Registry summary timestamps are stale; the next expected 07:00 CST slot is not yet verified. The automation remains enabled and expected-active.
- P0: verify a fresh Run ID and stable started_at at the next trigger, then rerun the SYS-first census and official fallback routes under that verified run.
- P1: continue first-party full-text review and the remaining 283 unclassified high-signal records.
- P2: retry the three pending PDFs after cooldown or a new legal route.

See the [hourly checkpoint](hourly/2026-11-29-0600.md) and [coverage data](coverage.json).
