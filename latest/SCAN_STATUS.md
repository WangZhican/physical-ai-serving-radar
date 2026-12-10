# Physical AI Serving Radar — Scan Status

Checkpoint: PHYSICAL_AI_SERVING_20261211_0627_TURN11_64107489_S20261210T222718Z
Generated: 2026-12-11 06:51 CST
Public heartbeat: 0403
Status: PARTIAL / COVERAGE OPEN / PUBLIC_SYNC_VERIFIED

## Source census

| Window | OAI-PMH | Atom | Result |
|---|---:|---:|---|
| Rolling 24h | 0 exact / 0 unique | 0 unique | NOT_COVERED; official fallback also 0 exact-window |
| Rolling 168h | 6,882 exact / 2,772 unique | 2,772 unique | Exact ID sets match; source census only |

All five source categories (cs.DC, cs.AR, cs.PF, cs.RO, cs.LG) completed direct/fallback census. cs.LG/SYS reconciliation: 1,947 cs.LG IDs, 981 SYS-union IDs, 156 cross-listed, 1,791 cs.LG-only. SYS-first triage: 2,772 IDs, 426 high-signal, 424 unclassified.

## Discovery and evidence

- Official arXiv /new: 5/5 category routes passed.
- Official Atom id_list: 384/384 requested IDs returned; exact 24h count remains zero.
- Main-trunk 22-query replay: 22/22 passed.
- Reverse-neighborhood: 22/22 passed; 194 in-window IDs, 54 outside direct census.
- Main-trunk 46-query frontier: 6/46 complete; 40 remain.
- Candidate first-party evidence: 14/14 /abs, 12/14 /html, 6 PDF hashes matched. Four priority candidates remain watch-only; no promotion.
- GitHub repository API metadata: 3/3 passed. README: 2/3 HTTP 200; one raw fetch timed out, and the official README API retry was rate-limited (HTTP 403).
- Robion arXiv:2609.12075 regression seed: PASS.
- Route8 arXiv:2610.05062: PDF hash and fulltext evidence PASS; manifest linkage remains pending.
- Two PDF retries remain scheduled for 2026-12-13 20:40:38 and 20:40:45 CST; no early retry.

## Coverage and publication

- Rolling 24h semantic coverage: NOT_COVERED.
- Rolling 168h semantic coverage: IN_PROGRESS; source census does not grant coverage credit.
- Formal promotions: 0; coverage credit: 0.
- Paper Manifest: 419 entries. PDF Manifest: 954 entries. Neither was modified.
- Public sync: heartbeat commit 951fbbc5d50f2825f5871876ce7198c5396255d0 and status-seal commit df9876d8ff9a3bd5e42a492186f4186746da8fe4 were independently verified over HTTPS and SSH; this status update records the verified publication state.
