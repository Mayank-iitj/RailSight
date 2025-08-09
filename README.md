# RailSight — Railway.com Template (Starter)

**RailSight** is a Railway-first starter template for predictive maintenance, passenger flow forecasting, and green operations dashboards.
This repo is a scaffold: services include `ingest-worker` (Node), `inference` (FastAPI), `dashboard` (Next.js stub), `cron-jobs`, and SQL schema.

## Quickstart (one-click deploy)
1. Fork this repo to your GitHub.
2. In Railway, create a new project and import from GitHub (select your fork).
3. Add Railway templates/services:
   - Postgres (Timescale recommended)
   - RabbitMQ
   - Redis (optional)
4. Set environment variables in Railway:
   - `DATABASE_URL`, `RABBITMQ_URL`, `REDIS_URL` (if used)
5. Deploy services. See each service folder for local start scripts and example envs.

## Contents
- `ingest-worker/` — Node.js worker consuming RabbitMQ and writing to Postgres.
- `inference/` — FastAPI service for anomaly scoring (loads a model artifact).
- `dashboard/` — Next.js app stub for operator dashboards.
- `cron-jobs/` — retrain and aggregation scripts (to be scheduled via Railway Cron).
- `sql/schema.sql` — Timescale hypertable schema for sensor data.
- `railway.json` — example Railway service descriptors (adapt before publishing).

## Deploy button
Add a Railway template after importing this repo into Railway; create a demo project and publish a template via Railway workspace UI.

---

This scaffold is minimal; replace placeholder models, API keys, and production-ready settings before use.


<!-- Railway Deploy Button (replace TEMPLATE_ID after publishing) -->
[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template/TEMPLATE_ID)

