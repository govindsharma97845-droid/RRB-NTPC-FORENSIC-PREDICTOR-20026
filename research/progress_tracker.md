# Project Progress Tracker — 2026-12-14

| Workstream | Target | Current evidence-based status | Decision |
|---|---|---|---|
| 2016 CEN 03/2015 CBT-1 | 71 shifts | 49+ distinct archive leads; 1 PDF opened/inspected; actual retrieved coverage not established | Continue briefly; do not block analysis |
| CEN 01/2019 CBT-1 (2020–21) | 133 shifts | QMaths claims Hindi set for 133; two legacy bulk Drive links identified; no PDF bytes retrieved | Keep bulk links as leads; proceed with available sources |
| CEN 05/2024 CBT-1 (June 2025) | Full shift universe to be normalized | Multiple Hindi-first archives identified; 5 Jun Shift 1 has 100 topic rows; 6 Jun Shift 1 identified and sampled; 47-paper archive index claim; no local PDF binaries | Continue shift extraction and build shift-level comparisons |
| Question extraction | Question-level database | 100 topic-classified rows entered for 5 Jun 2025 Shift 1; 6 Jun Shift 1 sample topics identified, full extraction pending | Extend to other accessible shifts |
| Topic taxonomy | Maths / Reasoning / GA | Initial normalized taxonomy committed | Ready for extraction |
| Frequency analysis | Cycle/shift-normalized | One shift descriptive counts computed; no cross-cycle frequency claimed | Aggregate after more shifts |
| Backtesting | Chronological | Methodology committed; no valid test set yet | Execute after extraction |
| Dec 2026 prediction | Evidence-weighted report | Not yet generated | Do not create unsupported predictions |

## Repository outputs committed
- research/2025_cycle_collection_catalog.md
- research/analysis_methodology.md
- data/topic_taxonomy.csv
- data/question_bank_schema.csv
- data/source_register.csv (2025 leads appended)
- README.md (status update)

## Constraints encountered
- GitHub text connector cannot store binary PDF downloads.
- Several third-party pages block automated opening or require sign-in.
- Search-indexed paper leads are not counted as downloaded papers.
- A QMaths PDF titled “2025” was excluded from June 2025 data because its own index dates the papers 16–27 March 2026.

## Immediate next action
Continue locating accessible question text/PDF bytes from the existing archives. When one usable full shift is accessible, extract it into the question-bank schema and build a small validated sample rather than waiting for full-cycle coverage.
