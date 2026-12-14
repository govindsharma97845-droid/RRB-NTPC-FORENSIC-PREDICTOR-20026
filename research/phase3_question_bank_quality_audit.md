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
