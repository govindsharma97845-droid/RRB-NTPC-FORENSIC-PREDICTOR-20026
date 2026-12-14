# Project Progress Tracker — 2026-12-14

| Workstream | Target | Current evidence-based status | Decision |
|---|---|---|---|
| 2016 CEN 03/2015 CBT-1 | 71 shifts | 49+ distinct archive leads; 1 PDF opened/inspected; actual retrieved coverage not established | Continue briefly; do not block analysis |
| CEN 01/2019 CBT-1 (2020–21) | 133 shifts | QMaths claims Hindi set for 133; two legacy bulk Drive links identified; no PDF bytes retrieved | Keep bulk links as leads; proceed with available sources |
| CEN 05/2024 CBT-1 (June 2025) | Full shift universe to be normalized | Multiple Hindi-first archives identified; 5 Jun Shift 1 has 100 topic rows; 6 Jun Shift 1 identified and sampled; 47-paper archive index claim; no local PDF binaries | Continue shift extraction and build shift-level comparisons |
| Question extraction | Question-level database | 5 Jun 2025 S1: 100 topic-label rows, CSV repaired, key option numbers captured. 6 Jun 2025 S1: 100 answer-key rows; 94 complete stems + four options; 80 topic labels; Q24/Q63 figure images and Q53–Q56 stems/options pending | 30 stems/options, Hindi transcription, older cycles and duplicate audit remain pending |
| Topic taxonomy | Maths / Reasoning / GA | Initial normalized taxonomy committed; all 100 questions have subject/topic/subtopic labels | Review fine-grained subtopics as more shifts are added |
| Frequency analysis | Cycle/shift-normalized | One-shift descriptive counts computed; topic repetitions identified as same-topic candidates only, not duplicates | Aggregate after more shifts and exact-stem comparison |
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

## Phase 3 audit update (2026-12-14)
- Fixed a one-column CSV alignment defect in `data/question_bank_2025_06_05_s1.csv`; restored source URL/type/status to their correct schema columns across all 100 rows.
- Moved printed answer-key option numbers from notes into `correct_answer` for all 100 rows. These are source-key entries, not independently re-solved answers.
- Added `research/phase3_question_bank_quality_audit.md` with data-quality findings and extraction rules.
- Still missing: full question wording, all four option texts, Hindi transcription, additional complete shifts, 2016/2020–21 question extraction, and stem-level duplicate adjudication.
- Phase 3 remains PARTIALLY COMPLETE; do not mark complete based on topic labels alone.

## Phase 3 update — 6 June Shift 1 extraction
- 100/100 answer-key entries and subject labels recorded; subject counts reconcile to GA 40 / Reasoning 32 / Maths 28.
- 94/100 full text-based stems and all four options transcribed from indexed Viijeta page content.
- 80/100 topic/subtopic labels populated.
- Q24 and Q63 are image-only figure items in the indexed extract; Q53–Q56 have answer keys but unrecovered stems/options.
- Hindi transcription and extraction of 2016 / 2020–21 papers remain pending. Phase 3 is not complete overall.
