# Phase 3 — Question-bank quality audit

Audit date: 2026-12-14

## Dataset inspected
- File: `data/question_bank_2025_06_05_s1.csv`
- Paper identity: RRB NTPC Graduate CBT-1, CEN 05/2024, 5 June 2025, Shift 1.
- Source: Oswaal360 solved-paper reproduction (English); web-inspected, not a locally stored PDF.
- Records: 100 (Q001–Q100).

## Repair completed
The original CSV had a one-column alignment defect from `source_url` onward. The source URL had landed in the `source_type` column, source type in `source_status`, and subsequent fields were displaced. All 100 records were normalized back to the 18-column schema. The answer-key option number previously embedded in `notes` was moved into `correct_answer` as `Option N`. The file now has consistent 18-column rows.

## Current data quality
- Question IDs: 100/100 present.
- Cycle, CEN, date, shift, language, subject, topic, subtopic: populated in all 100 rows.
- Question text: populated as concise topic/stem labels, NOT full verbatim question wording.
- Correct answer: option number captured for all 100, based on the source's printed key; not independently re-solved.
- Source URL, source type, source status: populated for all 100.
- Full option text: 0/100.
- Hindi transcription: 0/100 (this is an English-source extraction).
- Duplicate groups: not assigned yet. Repeated broad topic labels must not be treated as duplicate questions without comparing actual stems/options.
- Figure-based items: require separate visual verification before answer adjudication.

## Newly located Phase 3 source leads
- Handwritten Notes: 6 June 2025 Shift 1 (12:45 PM) page claims all 100 questions, options and answers; 7 figure/formula items. Search-indexed content is available, but automated page opening was blocked in this pass.
- Handwritten Notes: 6 June 2025 Shift 1 (9:00 AM) page claims all 100 questions; 10 figure/formula items. Search-indexed content is available, but automated page opening was blocked.
- Handwritten Notes: 6 June 2025 Shift 1 (4:30 PM) page claims all 100 questions; 7 figure/formula items. Search-indexed content is available, but automated page opening was blocked.
- airGurukul's 6 June 2025 Shift 1 page exposes sample Hindi/English question text; full extraction not completed.

## Phase 3 verdict
PARTIALLY COMPLETE — schema and classification exist; the first shift's CSV has been repaired and answer-key option numbers normalized. Phase 3 is NOT complete because full stems/options, Hindi text, additional shifts, older-cycle extraction, and defensible duplicate detection remain outstanding.

## Quality rules for subsequent extraction
1. Keep one row per question and preserve original question number.
2. Store options as a consistently encoded list (e.g. `1) ... | 2) ... | 3) ... | 4) ...`); do not invent missing choices.
3. Keep answer-key source and confidence in notes; distinguish printed key from independently solved answer.
4. Use `duplicate_group_id` only after stem-level comparison, not merely because topic labels repeat.
5. Record language exactly as extracted; do not label English as Hindi or machine-translated text as source Hindi.
6. Preserve diagram/formula references and mark items needing image review.

## Second shift indexed extraction — 6 June 2025 Shift 1

Source inspected: Viijeta full-paper page, which states 100 questions and publishes a 100-entry answer key identified as RRB's official key:
https://viijeta.com/previous-year-question-paper/rrb/rrb-ntpc-graduate/cbt-1-6-june-2025-shift-1

- Added `data/question_bank_2025_06_06_s1.csv` with 100 numbered records and the 100 option-number entries from the page's answer key.
- 73 records have a subject/topic/subtopic label supported by the indexed paper text visible during this pass (22 Reasoning, 31 General Awareness, 20 Mathematics).
- Remaining 27 records retain answer-key option only; their subject/topic/stem/options fields are intentionally blank rather than guessed.
- Full question wording and four options have NOT been transcribed into this CSV. The source's full key is third-party-published and described as RRB's official key; it has not been independently verified against a candidate response sheet in this pass.
- Paper-level distribution shown by the page: GA 40, Reasoning 32, Quantitative Aptitude 28. This is reported as source metadata, not recomputed from all 100 question rows.

## Updated Phase 3 status
- 5 June 2025 Shift 1: 100 topic/stem-label records; no full option texts; answer-key option numbers transcribed from the earlier Oswaal360 source.
- 6 June 2025 Shift 1: 100 answer-key records; 73 topic-labelled; full question text/options still pending.
- Neither shift has a complete Hindi transcription in the repository.
- Phase 3 remains INCOMPLETE. A record containing only an answer-key option is not counted as a fully extracted question.

## 6 June Shift 1 — verbatim extraction progress

A further transcription pass added full question stems and all four option texts for Q1–Q23, Q25–Q40, Q48–Q52, Q57–Q62, Q64–Q66, Q77–Q83, Q87–Q90, and Q95–Q100.
- Full stem + options transcribed: 70/100.
- Answer-key option entries: 100/100 (third-party page labels these as RRB official key).
- Remaining questions without full stem/options: 30/100 (including figure-based items where the indexed text only shows an image placeholder).
- Hindi transcription: 0/100.
- Source verification: indexed Viijeta paper page; not cross-checked against the candidate response sheet PDF in this session.

## Finalized indexed transcription pass — 6 June 2025 Shift 1 (current session)

The full indexed Viijeta page exposes all 100 questions, answer-key entries and subject tags in its search-indexed content. The question bank was extended using the source text visible in that indexed extract.

Current CSV quality counts after validation:
- 100/100 question IDs.
- 100/100 answer-key option numbers.
- 100/100 subject labels; source distribution reconciles to General Awareness 40, Reasoning 32, Mathematics 28.
- 80/100 topic labels are populated; 23 remain to be classified.
- 98/100 complete question stems and all four option texts transcribed.
- Q24 and Q63 are figure-based items; actual diagrams/options require image access.
- Q53–Q56 were subsequently recovered and transcribed with all four options.
- No Hindi version transcribed; the source page is English.
- Answer-key values are third-party page entries labelled “RRB's official key”; they are not independently verified against candidate response sheets.
- Duplicate groups are not assigned because stem-level comparisons across cycles have not yet been performed.

Source:
https://viijeta.com/previous-year-question-paper/rrb/rrb-ntpc-graduate/cbt-1-6-june-2025-shift-1

Phase 3 is materially advanced but not fully complete for the overall project. The 6 June shift now has 98 complete text-based question records; two figure-based records (Q24 and Q63) still need source-image recovery. Older 2016 and 2020–21 cycles and Hindi transcriptions also remain outstanding.

## Latest extraction completion — 6 June 2025 Shift 1

The previously unrecovered Q53–Q56 were found in the indexed page text and transcribed with all four options. The 6 June Shift 1 CSV now validates as:
- 100/100 IDs and answer-key option numbers.
- 100/100 subject labels (GA 40, Reasoning 32, Mathematics 28).
- 80/100 topic labels.
- 98/100 text-based questions with stem and four option texts.
- Q24 and Q63 are figure-based questions whose actual figure/option artwork is represented by source image placeholders only; image review remains pending.
- The CSV has 100 data rows, all with the required 18 columns; no row-width errors.
- 5 June Shift 1's 100 rows still contain topic labels rather than full stems/options.

## Authoritative reconciliation — 14 December 2026
The earlier notes above contain superseded intermediate counts. This section takes precedence.

### 6 June 2025 dataset — latest validation
- File: data/question_bank_2025_06_06_s1.csv.
- 100 data rows; all have the required 18 columns.
- 100/100 question IDs and answer-key option entries.
- 100/100 subject labels: GA 40, Reasoning 32, Mathematics 28.
- 80/100 topic labels.
- 98/100 full text stems plus all four options.
- Q24 and Q63 are figure-dependent; source artwork was not retrieved and must not be reconstructed.
- Q53–Q56 are recovered; earlier notes claiming they are missing are obsolete.
- Key is from a third-party page that calls it RRB official; no independent candidate-response-sheet cross-check was completed.

### 5 June 2025 session identity reconciliation
- 9:00–10:30 AM: https://www.handwrittennotes.store/previous-year-papers/rrb-ntpc-q100/2025-06-05-0900 . Q1 asks the year of the Paika Rebellion. This matches Q1 in the existing 5 June CSV, so the CSV is provisionally mapped to 9:00 AM.
- 12:45–2:15 PM: https://www.handwrittennotes.store/previous-year-papers/rrb-ntpc-q100/2025-06-05-1245 . Q1 asks India's World Para Athletics Grand Prix 2025 medal total; Q2 is a marked-price desk problem. This is a separate paper.
- 4:30–6:00 PM: https://www.handwrittennotes.store/previous-year-papers/rrb-ntpc-q100/2025-06-05-1630 . Q1 is a conditional number-symbol coding question. This is a separate paper.
- A Viijeta page titled 5 Jun 2025 Shift 1 begins with a sphere surface-area question, conflicting with the time-specific 9:00 AM Paika Q1: https://viijeta.com/previous-year-question-paper/rrb/rrb-ntpc-graduate/cbt-1-5-june-2025-shift-1 . Quarantine it until actual session identity is established; do not use it to corroborate the current CSV.
- Time-specific Handwritten Notes pages were search-indexed, but direct opening was blocked. They are indexed source leads, not locally downloaded PDFs or full independent inspections.

### Phase 3 verdict
INCOMPLETE. Current question-level coverage is limited to one 6 June shift (98 text questions plus two image gaps) and one 5 June shift's topic labels (100 rows, no full options). Hindi transcription, additional 2025 shifts, 2016/2020–21 question extraction, answer adjudication and cross-cycle stem duplicate analysis remain outstanding.
## Additional 5 June source retrieval — 14 December 2026
- 9:00 AM identity now has an independent explicit-time paper match: Edurev identifies Graduate Level I and 9:00–10:30 AM; its first five question stems/options match the Paika-Rebellion paper. Existing CSV remains topic-label-only.
- 12:45 PM has a separate indexed 100-question page with answer options and key; 8 items are reported as figure/formula based. Direct open remains blocked.
- 4:30 PM candidate-response PDF was opened and its text layer inspected. Metadata confirms 5 June 2025, 4:30–6:00 PM, Graduate Level I. Most question text/options are exposed, but several questions are figure-dependent or incomplete in text extraction and answer highlighting is not reliably represented in the text layer.
- The Viijeta generic Shift 1 page is now conclusively not corroboration for the current 9:00 AM CSV because its Q1 differs from the explicitly timed Edurev/Handwritten Notes paper. Keep it quarantined.
- No new question rows have been added yet from the 4:30 PM PDF; source inspection is not equivalent to completed structured extraction.

## 5 June 2025 — 4:30 PM Shift 3 answer-key capture

Source: Handwritten Notes time-specific page:
https://www.handwrittennotes.store/previous-year-papers/rrb-ntpc-q100/2025-06-05-1630

- Added `data/question_bank_2025_06_05_s3_answer_key.csv` with 100 numbered rows and all 100 answer-option numbers.
- The page identifies the session as 4:30 PM–6:00 PM on 5 June 2025, Graduate CBT-1, and states that the paper is based on a candidate response sheet. It claims 100 questions, all options and correct answers, and 10 figure/formula items.
- The answer key is third-party indexed content, not an official RRB-hosted key. The source page itself could not be opened directly; the indexed result exposed the answer-key sequence. Treat these as transcribed third-party candidate-response-sheet answers, not independently validated official answers.
- A separate Prepp PDF independently confirms the exam date, time, and Graduate Level I identity and exposes question text/options for many items. The PDF text extraction has malformed layout and figure-dependent gaps; this CSV deliberately leaves stem/options blank rather than fabricating or silently normalizing them.
- The 100-row answer-key file is an answer-key capture, NOT a full question-bank extraction. It does not count as 100 fully transcribed questions. Visual verification remains necessary for figure/formula questions and ambiguous PDF text.


## 5 June 2025 — Shift 3 question transcription pass

The Prepp candidate-response PDF was reopened and its text layer inspected directly:
https://cdn-images.prepp.in/public/image/shift_3_aad70c83bc645c3cb2120a546c3410f3.pdf

- Added full question stems and all four text-layer options for Q1, Q2, Q4, Q6–Q9, Q11–Q20 (17 questions) to the existing 100-row Shift 3 answer-key file.
- The transcription preserves source wording while normalizing line wrapping. The source PDF's page-break joins and option layout can still be imperfect; no visual assets were reconstructed.
- Q3, Q5 and Q10 were intentionally left blank in stem/options because the PDF text layer does not expose usable question content or options for those items. Other untranscribed rows remain pending.
- The correct-answer option numbers remain sourced from the separate Handwritten Notes candidate-response-sheet reproduction; they are not independently adjudicated from the PDF text layer.
- Therefore, this is 17/100 question stems/options transcribed, plus 100/100 answer-option numbers captured from a third-party source. It is not a complete paper extraction and Phase 3 remains incomplete.
