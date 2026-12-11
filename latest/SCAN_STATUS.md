# Physical AI Serving Radar — Scan Status

Checkpoint: PHYSICAL_AI_SERVING_20261211_0829_TURN11_e7f75701_S20261211T002942Z
Generated: 2026-12-11 08:53 CST
Public heartbeat: 0404
Status: PARTIAL / COVERAGE OPEN / PUBLIC_SYNC_VERIFIED

## Source census

| Window | OAI-PMH | Atom | Result |
|---|---:|---:|---|
| Rolling 24h | 0 exact / 0 unique | 0 unique | NOT_COVERED; official /new and id_list fallback also 0 exact-window |
| Rolling 168h | 6,814 exact / 2,733 unique | 2,733 unique | Exact ID sets match; source census only |

All five source categories (cs.DC, cs.AR, cs.PF, cs.RO, cs.LG) completed direct/fallback census. cs.LG/SYS reconciliation: 1,914 cs.LG IDs, 973 SYS-union IDs, 154 cross-listed, 1,760 cs.LG-only. SYS-first triage: 2,733 IDs, 422 high-signal, 420 unclassified.

## Discovery and evidence

- Official arXiv /new: 5/5 category routes passed; 372 unique listed IDs.
- Official Atom id_list: 384/384 requested IDs returned; exact 24h count remains zero.
- Main-trunk 22-query replay: 16/22 passed; 6 failed; 187 in-window IDs and 52 outside the direct OAI+Atom union among successful queries.
- Reverse-neighborhood: 16/22 passed; 6 HTTP 429; complete reverse ID union withheld.
- Main-trunk 46-query frontier: 6/46 complete; 40 remain.
- Candidate first-party evidence: 14/14 /abs, 12/14 /html, 6 PDF hashes matched. Four priority candidates passed all three checks but remain watch-only; no promotion.
- GitHub repository API metadata: 3/3 passed. Raw README: 2/3 HTTP 200; one raw fetch timed out and remains pending.
- Robion arXiv:2609.12075 regression seed: PASS.
- Route8 arXiv:2610.05062: PDF hash and fulltext evidence PASS; manifest linkage remains pending.
- Two PDF retries remain scheduled for 2026-12-13 20:40:38 and 20:40:45 CST; no early retry.

## Coverage and publication

- Rolling 24h semantic coverage: NOT_COVERED.
- Rolling 168h semantic coverage: IN_PROGRESS; source census does not grant coverage credit.
- Formal promotions: 0; coverage credit: 0.
- Paper Manifest: 419 entries. PDF Manifest: 954 entries. Neither was modified.
- Public sync: heartbeat commit a0c669424dad583d690f8fe9fd7193572b60fdc4 independently verified over HTTPS and SSH; status-seal commit is being published. Final master SHA is recorded in the private canonical checkpoint.
