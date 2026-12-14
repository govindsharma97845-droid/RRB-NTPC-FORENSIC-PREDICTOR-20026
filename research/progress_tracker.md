# Project Progress Tracker — 2026-12-14

| Workstream | Target | Evidence-based status | Decision |
|---|---|---|---|
| 2016 CEN 03/2015 CBT-1 | 71 shifts | 49+ archive leads; 1 PDF inspected; retrieved coverage unknown | No coverage percentage claim |
| 2020–21 CEN 01/2019 CBT-1 | 133 claimed Hindi sets | Archive claim and bulk links found; no PDF bytes retrieved | Leads only |
| 2025 CEN 05/2024 CBT-1 | Shift universe | Multiple archive indexes; individual shift coverage not normalized | Work session-by-session |
| 5 Jun 2025 9:00 AM | 100 questions | 100 topic-label rows; 0 complete option sets; Q1 matches 9:00 AM index | Existing CSV provisionally maps to 9:00 AM |
| 5 Jun 2025 12:45 PM | 100 questions | Time-specific page found; indexed Q1–Q3 sample; no CSV | Extract separately |
| 5 Jun 2025 4:30 PM | 100 questions | 100 answer-key options captured in separate answer-key-only CSV; PDF text exposes many stems/options but normalization and figure review pending | Not a full extraction |
| 5 Jun identity conflict | Resolve generic Shift 1 label | Viijeta sphere Q1 conflicts with 9:00 AM Paika Q1 | Quarantined |
| 6 Jun 2025 Shift 1 | 100 questions | 100 answer keys + subject labels; GA40/R32/M28; 98 full stems/options; 80 topics; Q24/Q63 image gaps | Incomplete |
| Hindi transcription | Source Hindi text | 0 complete shift transcriptions | Pending |
| Topic frequency | Cross-shift/cycle | Narrow single-shift descriptive data only | No predictive weighting |
| Duplicate analysis | Exact/concept duplicates | No cross-cycle stem adjudication | Pending |
| Backtesting | Leakage-aware | June 2025 inspected before prediction freeze; March 2026 checkpoint now retrospective | No blind-test claim |
| Dec 2026 prediction | Evidence-weighted | Not generated; breadth insufficient | No false precision |

## Key outputs
- data/question_bank_2025_06_05_s1.csv
- data/question_bank_2025_06_06_s1.csv
- data/source_register.csv
- research/2025_cycle_collection_catalog.md
- research/phase3_question_bank_quality_audit.md
- research/analysis_methodology.md
- PROJECT_PROTOCOL.md

## Data quality gates
- 6 June CSV: 100 rows × 18 columns; no malformed row widths.
- 6 June: 100 answer options, 100 subject labels (GA40/Reasoning32/Maths28), 80 topics, 98 text stems/options.
- Q24/Q63 need source figures; do not invent visuals.
- 5 June CSV is topic-label-only. Q1 aligns with 9:00 AM; do not append 12:45 PM or 4:30 PM material.
- Viijeta generic 5 June Shift 1 sphere Q1 remains quarantined due identity conflict.

## Constraints
- GitHub text connector does not establish local PDF binaries.
- Some pages block direct opening; search-indexed excerpts are not full paper retrieval.
- Keep candidate-response keys, third-party keys and official RRB keys distinct.
- No paid APIs, subscriptions or cloud compute.

## Phase 3 decision
INCOMPLETE. Multi-cycle, multi-shift, full-text question coverage has not been achieved. Complete source collection, identity reconciliation and stem validation before prediction.
## 5 June 2025 source retrieval update
- 9:00 AM: independently matched explicit-time Edurev paper to current CSV Q1–Q5 fingerprint; current 100-row CSV remains topic labels only.
- 12:45 PM: full indexed 100-question source located; no structured extraction committed yet.
- 4:30 PM: direct candidate-response PDF opened; 17 full stems/options transcribed into the answer-key CSV; 100 third-party answer-option entries captured. Remaining stems/options and visual verification pending.
- The generic Viijeta “Shift 1” paper remains quarantined; it is not the same 9:00 AM paper.
- Phase 3 remains INCOMPLETE; source retrieval progress does not equal question-bank extraction completion.
- 5 Jun 2025 4:30 PM Shift 3: 100 answer-option records captured; 17 stems/options transcribed. The answer key is third-party candidate-response-sheet data, not independently verified official RRB key. 83 stems/options remain untranscribed; visual gaps remain.
