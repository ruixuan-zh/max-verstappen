# Max Verstappen the COE Tracker and Predictor

A web app for tracking and predicting Singapore COE (Certificate of Entitlement)
prices from historical bidding data and, later, current events.

## Status

- **Backend: working.** A FastAPI service fetches COE results from data.gov.sg,
  cleans and stores them, and serves history, latest results, baseline predictions
  and evaluation metrics.
- **Frontend: not started.**
- **Database: not started.** Data is stored in local JSON files for now.

## Features

| Feature | Status |
|---|---|
| View historical COE prices by category | API built |
| Latest bidding results | API built |
| Next-round price predictions (baselines) | API built |
| Forecast accuracy metrics | API built |
| Price trend charts | Planned (frontend) |
| Market and policy events | Planned |

## Tech stack

- Backend: Python, FastAPI, Pydantic, pytest
- Frontend: Next.js + TypeScript (planned)
- Database: PostgreSQL (planned)

## Getting started

See [`backend/README.md`](backend/README.md) for setup, the first-run data backfill,
and the list of endpoints.

## Project docs

- [`ROADMAP.md`](ROADMAP.md): what's done and what's left to do
- [`docs/design.md`](docs/design.md): design decisions, data sources and modelling approach
- [`backend/README.md`](backend/README.md): how to run and use the backend

## Repository layout

```
backend/    FastAPI app (app/) and tests (tests/)
frontend/   Next.js app (empty)
data/       raw and processed data snapshots (gitignored)
docs/       design notes
scripts/    future ingestion and training scripts (empty)
```
