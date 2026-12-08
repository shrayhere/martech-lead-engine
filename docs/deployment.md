# Deployment

The live demo runs on Vercel (frontend), Render (backend) and Neon (PostgreSQL). Pushing to `main` redeploys both.

## Frontend Deployment (Vercel)
1. Push code to GitHub (`shrayhere/martech-lead-engine`).
2. Connect the repo to Vercel with **Root Directory** set to `frontend`.
3. Vercel detects the Vite settings and uses the included `frontend/vercel.json` for API rewrites.

## Backend Deployment (Render + PostgreSQL)
SQLite does **not** persist on Render: the service disk is ephemeral and wiped on every deploy or restart. To keep your leads, runs, and HubSpot rules safe, connect a managed PostgreSQL database via the `DATABASE_URL` environment variable. Also set `SECRET_KEY` to a long random value so session tokens can't be forged.

### Option A: Free Serverless PostgreSQL on Neon (Recommended - Never Expires)
1. Sign up for free at [neon.tech](https://neon.tech).
2. Create a new project: e.g. `martech-lead-engine`.
3. In the Neon Console dashboard, copy the connection string under **Connection Details** (e.g. `postgresql://neondb_owner:password@ep-xyz.us-east-2.aws.neon.tech/neondb?sslmode=require`).
4. Go to your Render Web Service dashboard (`martech-lead-engine-api`) -> **Environment**.
5. Add or update the environment variable:
   - **Key**: `DATABASE_URL`
   - **Value**: Your Neon PostgreSQL connection string.
6. Trigger a redeploy. Alembic will automatically run all database migrations on startup. Data will now safely survive every restart.

### Option B: Render PostgreSQL
1. In your Render Dashboard, click **New +** -> **PostgreSQL**.
2. Name it `martech-db`, select Region matching your web service, and choose the Free plan.
3. Once provisioned, copy the **Internal Database URL** (e.g. `postgres://martech_db_user:...@dpg-xyz/martech_db`).
4. In your Web Service (`martech-lead-engine-api`) -> **Environment**, set `DATABASE_URL` to this URL. Render's `postgres://` format is automatically translated to `postgresql+psycopg2://` by the backend.
*(Note: Render free databases expire after 30 days; Neon is recommended for long-term free hosting).*

### Local Development Fallback
If `DATABASE_URL` is not set in the environment or `.env`, the backend falls back to local SQLite (`sqlite:///./martech.db`). All Alembic migrations run seamlessly on both PostgreSQL and SQLite.

## Keeping the free API awake
Render's free plan sleeps after 15 minutes without traffic. An UptimeRobot HTTP monitor on `/api/health` every 5 minutes keeps it awake.
