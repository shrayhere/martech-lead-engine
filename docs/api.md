# API and pipeline stages

Detailed reference for each stage of the pipeline. For the overview, see the [README](../README.md).

## 1. Data Ingestion Engine (`POST /api/leads/upload`)
- Ingests messy B2B CSV lead files into a `raw_leads` database table before cleaning.
- Validates schema headers (`first_name`, `last_name`, `email`, `company`, `job_title`, `phone`, `state`, `industry`, `company_size`, `engagement_score`, `last_activity_date`).
- **Built-in Sample Generator (`GET /api/leads/sample-csv`)**: Downloads 200 synthetic B2B lead records with realistic data quality issues (typos, inconsistent state spellings, mixed phone formats, placeholder junk rows).

## 2. Data Quality & RapidFuzz Deduplication Pipeline (`POST /api/leads/clean`)
- **Field Normalization**: Standardizes US state names/abbreviations (`"California"`, `"calif"` → `"CA"`), formats phone numbers to international **E.164** standard (`"+15552345678"`), and normalizes company casing.
- **Deduplication**: Merges records with the same email or phone. A fuzzy match (for typos without a shared identifier) also requires the **same last name**, a **first name ≥ 85% similar** and the **same company or email domain**, then a RapidFuzz `token_sort_ratio` of the composite `name | company | email`. Guarded pairs at **≥ 90%** merge automatically; pairs at **80–90%** go to the human review queue instead (`backend/app/services/match_rules.py`).
- **Junk Detection**: Flags rows missing both email and phone, or containing placeholder strings like `"test"`, `"n/a"`, `"asdf"`.
- **Merge & Audit Trail**: Keeps the most complete/recent lead in `clean_leads` and archives secondary duplicates in the audit log `merged_leads_log`.

## 3. Lead Scoring Engine (`POST /api/leads/score`)
- Calculates a 0–100 score for every clean lead.
- **Score Bands**:
  - 🔥 **Hot (80 – 100)**: Immediate sales routing priority (Red/Coral badge).
  - ⚡ **Warm (50 – 79)**: Nurture sequence / sales outreach (Amber badge).
  - ❄️ **Cold (0 – 49)**: Low engagement / non-target segment (Slate badge).
- **Dual Scoring Engine (Toggleable in UI)**:
  1. **Rule-Based Explainable Model**: Firmographic signals (Company size 15%, Target Industry 15%, Title Seniority 10%) + Behavioral signals (Engagement 35%, Activity Recency Exponential Decay 25%).
  2. **Scikit-Learn ML Model**: Trained Logistic Regression classifier predicting conversion probability $P(\text{converted})$.

## 4. Sales Rep Automated Assignment Engine (`POST /api/leads/assign`)
- Routes scored leads to seed sales reps according to strict rule priority:
  - **Rule 1 (Highest)**: Territory Match AND Industry Specialty Match.
  - **Rule 2**: Territory Match Only.
  - **Rule 3**: Industry Specialty Match Only.
  - **Rule 4 (Fallback)**: Round-Robin Load-Balancing (assigns to rep with lowest active lead count).
- Generates human-readable routing audit rationale (e.g. `"Assigned to Rep Sarah Jenkins: territory match (CA) + industry match (SaaS)"`).

## 5. Data-Quality Score & Dashboard (`GET /api/quality/report`, **DQ Score** page)
- Before (as uploaded) vs after (active clean leads) for: valid email, phone in E.164, 2-letter US state, job title / company / industry present, exact duplicates, junk, plus **% missing country** and **% missing owner** (reported, not scored).
- Overall score = average pass rate of the 8 scored checks; **top 5 issues** listed for both sides.
- On the 200-row sample: score **77.4 → 100**, phones in E.164 20.5% → 100%, states as codes 23.5% → 100%. The sample has no country column, so country is 100% missing on both sides.

## 6. Human Review Queue (`GET /api/review`, `POST /api/review/{id}/approve|reject`, **Review** page)
- Borderline guarded duplicate pairs (80–90%) are **not** auto-merged; junk rows (including pipeline rows dropped for having no email and no phone) are queued instead of silently discarded.
- Approve a merge → the less complete record is archived in `merged_leads_log` ("Approved by reviewer"). Reject a junk flag → the lead is restored as active.

## 7. AI Classification (`POST /api/classify/run`, **AI Classify** page)
- Labels **persona**, **buying role** and **interest** from the job title, then **business rules** combine buying role and score band into a recommended action (e.g. Decision Maker + Hot → "book a discovery call within 24 hours").
- Engines: a local scikit-learn text classifier (always on, runs automatically in Smart Upload) and an optional **Claude** engine (`claude-opus-5-5`, structured JSON output) when `ANTHROPIC_API_KEY` is set.
- Accuracy on 65 held-out, hand-labelled titles not seen in training: persona 98.5%, buying role 96.9%, interest 95.4% (all three right: 93.8%). See [`docs/classification_evaluation.md`](classification_evaluation.md). This shows the model follows the label definitions; it does not show the labels predict purchases.

## 8. HubSpot Sync (`POST /api/hubspot/sync`, **HubSpot** page)
- Upserts clean, scored, classified leads into HubSpot contacts by email (100 per call) with custom properties `mle_lead_score`, `mle_score_band`, `mle_persona`, `mle_buying_role`, `mle_interest`, `mle_recommended_action`, `mle_assigned_rep`.
- Dry run by default; a real push needs `HUBSPOT_ACCESS_TOKEN` on the server. Setup and the score-based workflow: [`docs/hubspot_setup.md`](hubspot_setup.md).

## 9. Automation Opportunity Matrix
- [`docs/automation_opportunity_matrix.md`](automation_opportunity_matrix.md): impact × effort for each lead-operations task and what this project automates.
