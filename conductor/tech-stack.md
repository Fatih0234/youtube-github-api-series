# Tech Stack

## Core (MVP)
- Python 3.x
- HTTP: requests (or httpx)
- API discovery artifacts: VS Code REST Client (.http files)
- Storage: local filesystem (data/bronze, data/silver, data/gold)
- Processing: DuckDB

## Optional (later, “earned tools”)
- Airflow (only after showing why scripts/cron become painful)
- Metabase (only after gold tables exist)

## Explicitly Out of Scope (for MVP)
- No web frontend (no HTML/CSS/JavaScript UI)
- No MinIO/S3 initially