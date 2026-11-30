# Production PostgreSQL is on Supabase's free plan until the beta

**Page version:** [TripMate ADR-0008 Supabase Postgres artifact](https://claude.ai/artifact/3ecyVdJSznFbogyKAGbiFe)

Until the beta, production's PostgreSQL is a Supabase project on the free plan, in the Singapore region, instead of Render Postgres. The API, the worker, and the scheduler stay on Render and reach the database through Supabase's session pooler. Why: Render's free Postgres expires 30 days after it is created and is deleted after a 14-day grace period, so it cannot hold the product owner's and the first users' data until the beta, and Render's smallest paid database (about 6 USD a month, plus storage) takes most of the 10 USD monthly limit ([mvp-roadmap.md](../../mvp-roadmap.md), section 3). Decided by the product owner during F11, on 2026-11-30.

## Considered Options

- Render Postgres on the free plan: rejected; the database is deleted about six weeks after it is created.
- Render Postgres on the paid Basic plan: rejected until the beta; it keeps everything on one platform but uses most of the monthly limit.
- Neon on the free plan: rejected; its compute stops after 5 minutes idle, which suits a sleeping instance, but 100 compute-hours a month run out around day 16 if the instance stays awake, and the database is then suspended until the next month.

## Consequences

- The free plan holds 500 MB and keeps no backup and no point-in-time recovery. Before a migration that changes data, and at least once a week, the product owner takes a `pg_dump` and keeps it outside Supabase.
- Supabase pauses a free project after about a week with no activity. The data is kept, and the product owner restores the project from the Supabase dashboard; until then the health check answers `503`.
- The direct connection is IPv6 only, so `DATABASE_URL` points at the session pooler (port 5432), which keeps each connection for one client, so asyncpg's prepared statements work. The transaction pooler (port 6543) is not used.
- `DATABASE_URL` is a secret the product owner sets on Render; `render.yaml` declares it with `sync: false` and creates no database.
- Before the beta, production moves to Render Postgres with point-in-time recovery ([architecture.md](../architecture.md), section 9.1): a `pg_dump` and restore, and a new `DATABASE_URL`. No code changes. This is the decision to revisit then.
