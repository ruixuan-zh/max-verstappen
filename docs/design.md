# Design notes

The decisions and reasoning behind the project: what we're building, where the
data comes from, and how the pieces should fit together. For the task list, see
[`../ROADMAP.md`](../ROADMAP.md). For how to run the backend, see
[`../backend/README.md`](../backend/README.md).

## Scope of v1

- A personal research tool, not a public financial-advice product.
- Prediction target: the **next bidding round**.
- Categories: Cat A and Cat B first, then C, D and E. (The baselines already cover A–E.)
- Structured data is the main model input. Current events are an extra signal,
  stored as tagged metadata.

## Stack

| Part | Choice | Status |
|---|---|---|
| Backend | Python, FastAPI, Pydantic | Built |
| Storage | JSON files in `data/` | Built (temporary) |
| Database | PostgreSQL | Planned |
| Frontend | Next.js (App Router) + TypeScript | Planned |
| Modelling | Baselines, then scikit-learn / LightGBM / XGBoost | Baselines built |

## Folder layout

- `backend/`: FastAPI service
- `frontend/`: Next.js app (empty)
- `data/raw`, `data/processed`: local data snapshots (gitignored)
- `scripts/`: ingestion, backfill, training and evaluation commands (empty)
- `docs/`: these notes, and later a data dictionary and source/licensing notes

## Data sources

- **data.gov.sg COE dataset** `d_69b3380ad7e51aff3a7dcc84eba52b8a`: the main historical
  source, used now. Fields: `month`, `bidding_no`, `vehicle_class`, `quota`,
  `bids_success`, `bids_received`, `premium`.
  [Dataset page](https://data.gov.sg/datasets?groups=&organization=&q=&query=car&resultId=d_69b3380ad7e51aff3a7dcc84eba52b8a)
- **LTA DataMall:** fresher official results and supporting signals such as monthly
  deregistrations, vehicle population, new registrations and COE revalidations. Needs
  an account key. [Static datasets](https://datamall.lta.gov.sg/content/datamall/en/static-data.html)
- **LTA results PDFs and quota announcements:** official quarterly quotas.
  [COE results PDF](https://www.lta.gov.sg/content/dam/ltagov/who_we_are/statistics_and_publications/statistics/pdf/M11-COE_Results_2025_2026.pdf),
  [May–Jul 2026 quota release](https://www.lta.gov.sg/content/ltagov/en/newsroom/2026/4/news-releases/certificate-of-entitlement--coes--quota-for-may-2026-to-july-202.html)

Known data quirks:

- Bidding was suspended from April to June 2020, so 6 rounds are missing.
- Category definitions changed in May 2022. Historical comparisons across that date
  need care.

## Planned database tables

- `coe_results`: category, month, bidding number, quota, successful bids, bids received, premium
- `coe_quota_announcements`: quarter, category, announced quota, source URL, announced date
- `market_events`: date, source, title, event type, category impact, pressure score, URL
- `forecast_runs`: model version, training window, run date, metrics
- `forecasts`: target round, category, predicted premium, confidence band, explanation fields

## API

Built (details in `backend/README.md`):

- `GET /api/coe/history`
- `GET /api/coe/latest`
- `POST /api/coe/backfill`
- `GET /api/coe/model/metrics`
- `GET /api/coe/predictions/next`

Planned:

- `GET /api/events`: tagged market and policy events
- Forecast responses that include model version, target round, data timestamp and a
  confidence interval

## Modelling approach

1. **Baselines first:** last value and rolling average (built), then seasonal naive.
2. **Tabular ML:** scikit-learn gradient boosting, LightGBM or XGBoost.
3. **Candidate features:** lagged premiums, bid-to-quota ratio, successful-bid ratio,
   category, bidding number, month, quota change, latest quarterly quota,
   deregistration and new-registration trends, event tags.

Rules:

- Evaluate with walk-forward validation. Never train on rounds after the one being predicted.
- Report MAE, MAPE and direction accuracy, separately for each category.
- A model is only accepted if it beats the baselines.
- Do not use an LLM as the forecasting model. If used at all, it only tags or
  summarises events into structured labels.

## Events and news

- Official LTA policy and quota events count as high-confidence structured events.
- News can supplement the model. Store only the source URL and short metadata, never
  full article text.
- Use a fixed set of tags: `quota_change`, `policy_change`, `motor_show`,
  `dealer_promotion`, `loan_rate`, `ev_policy`, `economic_signal`.

## Frontend acceptance

- The first screen shows latest prices, a historical chart, bid pressure, an event
  timeline and the next-round prediction.
- Every forecast shows uncertainty and "not financial advice" wording, and links to
  the data sources.
