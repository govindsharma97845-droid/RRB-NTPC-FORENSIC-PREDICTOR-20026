# Analysis and Prediction Methodology

## 1. Data unit
The primary unit is one unique question from one unique exam date + shift + language paper. Hindi and English versions of the same shift are language variants, not separate shifts. Repeated questions across shifts remain separate occurrences linked by a duplicate_group_id.

## 2. Collection states
- lead: archive index or search result mentions a paper.
- direct_pdf: direct PDF URL located.
- downloaded: file bytes stored in project storage.
- opened: PDF opened successfully.
- inspected: paper identity and usable question content reviewed.
Only downloaded/opened/inspected states count as retrieved papers. A link lead never counts as coverage.

## 3. Question record requirements
Every extracted question should retain cycle, CEN, date, shift, language, subject, topic, source URL and source type. Keep exact wording where legible. Mark OCR uncertainty; do not silently repair missing symbols, tables, diagrams or formulas. Keep answer-key status separate from question extraction.

## 4. Classification
Use data/topic_taxonomy.csv. A question can receive one primary topic and optional secondary tags. General Awareness current affairs must include the event year/date where identifiable. Do not mix a current-affairs fact with static GK without recording the distinction.

## 5. Deduplication
Use normalized text plus concept review. Exact duplicates and near-duplicates must be distinct groups. Never delete shift occurrences when deduplicating; preserve occurrence counts and dates.

## 6. Frequency metrics
Report at least:
- occurrence count (number of question appearances),
- shift prevalence (unique shifts containing the topic / inspected shifts),
- share of questions within each subject,
- cycle-wise prevalence,
- confidence interval or a clear small-sample warning when coverage is limited.
Do not compare raw counts across cycles without adjusting for inspected shifts and questions.

## 7. Trend analysis
Compare 2016, CEN 01/2019 CBT-1, and CEN 05/2024 CBT-1 (June 2025). Treat the 2026 CEN material separately. A trend is meaningful only when source coverage and classification are sufficiently comparable.

## 8. Backtesting
Use chronological splits: train on earlier cycles, test on a later cycle. Freeze topic probabilities before examining test labels where possible. Report topic-level hit rate, top-k coverage, precision/recall where suitable, and baseline comparison. If the model has already seen the paper in pretraining or prior analysis, disclose leakage risk and do not call it blind.

## 9. December 2026 prediction
Weight recent cycles more heavily, but do not let a single cycle dominate. Separate:
- high-frequency stable topics,
- rising topics,
- cycle-specific anomalies,
- current-affairs window,
- low-confidence hypotheses.
Produce a probability band, not a guaranteed question list. Keep a written cutoff date for current affairs.

## 10. Quality gates
- Exclude wrong level, wrong CBT stage, wrong CEN/year and duplicate-language variants from shift counts.
- Maintain a separate 70–80% target for actual retrieved/inspected shifts, not indexed leads.
- If acquisition stalls, proceed with the available sample and disclose its coverage.
- Do not fabricate source access, downloads, questions, answers or accuracy.
