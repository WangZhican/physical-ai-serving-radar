# Scan Status

- Research checkpoint: **2026-11-29 06:00 CST**
- Latest substantive research update: **2026-11-29T07:34:20+08:00** (manifest and named-candidate evidence recheck; no promotion)
- Latest operational observation: **2026-11-29T07:34:20+08:00**
- Overall status: **PARTIAL_COVERAGE_IN_PROGRESS**
- Formal promotions: **0**; coverage closed: **false**.

## Coverage
- Rolling 24h: **NOT_COVERED**. OAI exact-window result was zero and the Atom page was incomplete. Official API/date-filter and first-party HTML/metadata fallback routes did not close the exact window; no coverage credit is assigned.
- Rolling 168h: **PASS_SOURCE_CENSUS_ONLY**. OAI and Atom each returned 1,825 unique IDs with matching sets. This is source-census evidence, not semantic coverage closure.
- cs.LG fallback/cross-list: 1,234 unique records, 977 cross-listed, 106 direct-category matches.
- Main-trunk neighborhood: 46/46 queries passed, 268 unique results and 137 outside the direct-category census. **SEARCHED_NOT_COVERED**.

## Candidate and PDF frontier
- 20 official abstracts adjudicated: 0 CORE_SYS, 13 SYS_ALG_BOUNDARY, 3 SYSTEMS_ADJACENT, 4 REJECT; 283 high-signal records remain unclassified.
- Three PDF retries produced no new legal PDF: Eevee ACM HTTP 403 / HKUST metadata only; ROSGM IEEE HTTP 202 HTML / CityUHK metadata only / arXiv false-positive rejected on title-author mismatch; TILDE IEEE HTTP 202 HTML / proceedings and author sources metadata only.
- PDF manifest: 868 valid, 3 pending, 0 invalid, 525 orphan-valid, 487 trailing-list entries. Paper manifest remains 417 canonical / 418 raw and unchanged.
- Robion arXiv:2609.12075 regression seed: PASS. Route8 regression: PASS.

## Manifest reconciliation

- PDF_DOWNLOAD_MANIFEST: downloads_count=878, valid_pdf_count=868, pdf_manifest_valid_count=878, pending=3, invalid=0, orphan_valid_pdf_files=525. Orphan inventory and manifest summary reconciliation remain open.
- PAPER_MANIFEST: 417 canonical records / 418 raw rows; valid_pdf_count=864 versus pdf_manifest_valid_count=862, with manifest_valid_pdf_count_mismatch=true. No new paper rows and no Paper Manifest mutation this checkpoint.
- Pending frontier: 11 candidate manifest IDs, 11 PDF paths, 3 same-version duplicate-copy paths, 21 candidate evidence artifacts, 3 verified unmanifested candidate PDFs; candidate frontier trailing-list entries=487.
- The manifest audit did not mutate either manifest. Formal promotions remain 0; coverage is not closed.

## Named candidate evidence gates

- **KerColle (arXiv:2609.22335):** last-good official HTML was HTTP 200 with zero repository links; GitHub searches for the title and arXiv ID returned zero repositories. Current HTML refresh returned DisabledError; last-good retained. Author-linked code/license and reproducible GPU/robot p95/p99 plus fleet SLO remain open.
- **StreamingWAM (arXiv:2610.15585):** official project page links to [renshaojie233/StreamingWAM](https://github.com/renshaojie233/StreamingWAM), MIT licensed. README provides LIBERO-Plus evaluation and 15 Hz real-robot rolling inference; latest inspected commit 2026-11-15 has no status checks/workflow runs. Code was not independently executed; p95/p99/fleet SLO evidence was not found. The previously cited [SJTU-DENG-Lab PR #4](https://github.com/SJTU-DENG-Lab/Streaming-WAM/pull/4) is for a different README-linked paper, arXiv:2609.28927, and is not evidence for 2610.15585.
- **HarnessPAI (arXiv:2609.29166):** [Darwin-Agent/HarnessPAI](https://github.com/Darwin-Agent/HarnessPAI) declares MIT in pyproject.toml, but root LICENSE returns 404. README reports benchmark gains; independent execution and p95/p99/fleet serving SLO evidence remain absent.
- All three remain FULLTEXT_VERIFIED_UNPROMOTED; formal promotions remain 0.

## Scheduler recovery observation
- 07:00 CST trigger: fresh Run ID dbb48e9d-538c-832c-a82f-469c8ea6710b scheduled at 2026-11-28T23:00:00Z, started at 2026-11-28T23:01:03.497042Z; the same ID/start was returned by two consecutive registry peeks.
- Three consecutive registry peeks returned the same new Run ID and started_at. The registry still reports **in_progress**, with no latest_result and no chat_ref. The pre-reconciliation lock snapshot named previous PID 1448287, which is no longer alive; no active local lock for the new run was observed. This does **not** prove remote worker liveness.
- No run-owned canonical artifact progress has yet been verified. The previous same-ID started_at mutation incident remains open until the new run's artifact timestamps/frontier and public SHA show monotonic progress.
- Automation remains enabled and expected-active. Next expected slot: **08:00 CST**, not yet verified.

## Next actions

1. P0: verify the 07:00 run's live worker and run-owned monotonic updates to discovery state, hourly progress, source coverage, daily scan, resume frontier and remote master SHA; if absent, repair trigger/routing and run SYS-first under the fresh Run ID.
2. P1: advance KerColle, StreamingWAM arXiv:2610.15585 and HarnessPAI arXiv:2609.29166 evidence gates as detailed above; no promotion until implementation/license/reproduction and serving evidence are complete.
3. P1: continue adjudicating the remaining 283 high-signal records and reconcile the open manifest/orphan frontier.
4. P2: retry the three pending PDFs after the seven-day cooldown or a new legal first-party route.

See the [hourly checkpoint](hourly/2026-11-29-0600.md) and [coverage data](coverage.json).
