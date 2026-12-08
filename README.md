# MarTech Lead Engine

**Cleans messy B2B lead lists, merges duplicates, scores every lead 0–100 with the reasons, routes it to the right sales rep, and syncs it to HubSpot.**

[![Live demo](https://img.shields.io/badge/Live%20demo-Vercel-black?logo=vercel)](https://frontend-pied-seven-l2r7e4glw8.vercel.app)
[![API health](https://img.shields.io/badge/API-Render-46E3B7?logo=render)](https://martech-lead-engine-api.onrender.com/api/health)
[![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?logo=python&logoColor=white)](backend/)
[![React](https://img.shields.io/badge/React-Vite%20%2B%20Tailwind-61DAFB?logo=react&logoColor=black)](frontend/)
[![Tests](https://img.shields.io/badge/tests-57-brightgreen)](backend/tests/)

## Try it

1. Open the **[live demo](https://frontend-pied-seven-l2r7e4glw8.vercel.app)**.
2. Sign in with the demo password: `martech2026`
3. Click **Run demo with sample data**. It processes 1,000 messy leads end to end (about 30 seconds on the free server).

## The problem

Marketing teams lose good leads to bad data. The same person arrives three times from three campaigns, phone numbers and states come in every format, nobody knows which leads to call first, and routing to the right rep is done by hand. This project automates that whole step between "a CSV landed" and "sales is working the right leads".

## Results

All numbers come from the repo's own evaluation scripts and can be reproduced.

| What | Result | Source |
|---|---|---|
| Data-quality score on the 200-row messy sample | **77.4 → 100** | [`docs/api.md`](docs/api.md) |
| Wrong merges (two different people joined) at an 80% match threshold | **33 → 0**, with 100% precision and recall on planted duplicates | [`docs/dedup_evaluation.md`](docs/dedup_evaluation.md) |
| Job-title classifier, all three labels correct on 65 unseen titles | **93.8%** | [`docs/classification_evaluation.md`](docs/classification_evaluation.md) |
| Live demo run | **1,000 rows in → 898 clean leads, 102 duplicates merged** | the live app |
| Automated tests | **57** | `backend/tests/`, `tests/` |

## How it works

```mermaid
flowchart LR
    A[Upload CSV] --> B[Map columns]
    B --> C[Clean fields]
    C --> D[Merge duplicates]
    D -->|unsure matches| R[Human review queue]
    D --> E[Score 0–100]
    E --> F[Classify job titles]
    F --> G[Route to rep]
    G --> H[Sync to HubSpot]
```

- **Map columns:** accepts any header names ("E-mail", "Mobile No.", "Org") and maps them to a standard schema.
- **Clean:** phones to E.164, US states to 2-letter codes, consistent name and company casing, junk rows flagged.
- **Merge duplicates:** exact email or phone matches merge; fuzzy matches must also share a last name and company, so two colleagues at the same firm are never merged. Borderline pairs go to a review queue instead of being merged silently.
- **Score:** 40% fit (company size, industry, seniority) and 60% behaviour (engagement, recency), with the reasons shown for every lead.
- **Classify:** persona, buying role and interest from the job title.
- **Route and sync:** assigns each lead to a rep by territory and industry, then pushes contacts and scores to HubSpot.

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, Alembic, Pandas |
| Data and ML | RapidFuzz (fuzzy matching), scikit-learn (scoring model, title classifier) |
| Database | PostgreSQL on Neon (SQLite for local development) |
| Frontend | React, Vite, Tailwind CSS |
| Hosting | Vercel (frontend), Render (API) |
| Integrations | HubSpot CRM API, optional Claude API for title classification |

## Key design decisions

- **Guarded fuzzy matching.** A plain similarity score merged different people at the same company (for example, two Katherines at one firm). Requiring a matching last name and company removed every wrong merge in testing.
- **Rules plus a model for scoring.** The rule-based score is easy to explain to a sales team; the model is a second opinion. Every score shows its reasons.
- **A review queue instead of auto-deleting.** Uncertain merges and possible junk rows wait for a human decision, so no lead is lost by mistake.

More detail: [scoring and dedup design](docs/scoring.md) · [API and pipeline stages](docs/api.md) · [deployment](docs/deployment.md) · [HubSpot setup](docs/hubspot_setup.md)

## Run locally

```bash
# Backend (uses a local SQLite file unless DATABASE_URL is set)
cd backend
python -m venv venv
venv\Scripts\activate            # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
python -m pytest -q              # tests use a temporary database

# Frontend (in a second terminal)
cd frontend
npm install
npm run dev                      # http://localhost:3000
```

Requires Python 3.13+ and Node.js 20.19+.

## Roadmap

- Event campaign follow-up: attendee and no-show segments, per-campaign lead quality reports, and HubSpot list sync.

## Other

`crm/` holds a separate, earlier Flask CRM prototype (contacts, Kanban pipeline, CSV import). It is independent of the main app.

## Author

**Shaurya Gupta** · [LinkedIn](https://linkedin.com/in/shaurya-gupta-26533b397) · [GitHub @shrayhere](https://github.com/shrayhere)
