# Scoring and deduplication design

## Deduplication rule and how it was tested
85% started as a default. Testing it against the sample generator's ground truth (exactly 20 planted duplicates among 170 distinct people) showed that a composite-string score alone is **name-blind**. Different colleagues at the same company (e.g. *Katherine Thomas* and *Katherine Wilson* at OmniChannel Media) score about 85%, so they were merged. The name guards (same last name, similar first name, same company or email domain; see [API and pipeline stages](api.md)) fix this:

| Rule | Threshold | Correct merges | Wrong merges | Missed |
|---|---:|---:|---:|---:|
| Composite score only (old) | 85% | 20 | 20 | 0 |
| Composite score only (old) | 90% | 20 | 1 | 0 |
| Guarded rule (current) | 80–95% | 20 | 0 | 0 |

Reproduce with `cd backend && python evaluate_dedup.py` (full table in [`docs/dedup_evaluation.md`](dedup_evaluation.md)). Limitation: every planted duplicate in the sample still shares an email or phone with its original, so the fuzzy path is covered by unit tests (`backend/tests/test_dedup_rules.py`) rather than by this dataset.

The merge log (`merged_leads_log`) stores the kept record (`winner_raw_lead_id`) and the archived record (`archived_raw_lead_id`) in the same ID space, named by `id_type` (`raw_lead_id` for `/api/leads/clean`, `csv_row` for the smart pipeline). The surviving record is chosen by completeness and engagement (winner-take-all). Fields from merged records are not copied over.

## Rule-Based Scoring Weight Allocation
| Signal Category | Signal Name | Weight | Rationale |
| :--- | :--- | :--- | :--- |
| **Firmographic** | Company Size | **15%** | Enterprise accounts (>1,000 employees) yield higher ACV. |
| **Firmographic** | Target Industry | **15%** | Matches ICP high-value industries (SaaS, Fintech, Cybersecurity). |
| **Firmographic** | Job Seniority | **10%** | Decision-maker titles (C-Level, VP, Director) convert faster. |
| **Behavioral** | Engagement Score | **35%** | Direct marketing engagement (opens, clicks, site visits). |
| **Behavioral** | Recency Decay | **25%** | Applies exponential decay $S = 100 \cdot e^{-0.02 \cdot \text{days}}$ to prioritize recent activity. |

The weights are a judgement call favouring recent behaviour (60% behavioural, 40% firmographic). They have not been fitted to or validated against real conversion outcomes.
