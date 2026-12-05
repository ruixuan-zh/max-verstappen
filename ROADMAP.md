# Roadmap: what's left to do

A to-do list for future me. Tick boxes (`- [x]`) as you finish things, and
update the "Where things stand" section whenever it stops being true.

Last reviewed: 2026-12-05

## Where things stand

**Done**

- FastAPI backend in `backend/app/` with 6 endpoints: `/health`, `POST /api/coe/backfill`,
  `/api/coe/history`, `/api/coe/latest`, `/api/coe/model/metrics`, `/api/coe/predictions/next`
- Fetches all COE records from data.gov.sg with pagination (`data.py`)
- Saves raw and cleaned JSON to `data/raw/` and `data/processed/` (`storage.py`)
- Cleans and validates records with strict Pydantic schemas (`clean_data.py`, `schemas.py`)
- Two baseline forecasts, last value and rolling average (`forecast.py`)
- Walk-forward evaluation: MAE, MAPE, direction accuracy (`evaluation.py`)
- 69 tests, all passing (`cd backend; .venv\Scripts\python -m pytest`)

**Not started:** frontend, database, `docs/`, `scripts/`, any second data source.

**Baseline scores on the current data** (test set = last 20% of each category, 390 predictions):

| Method | Avg error | Avg % error | Direction right |
|---|---|---|---|
| last value | $3,255 | 4.36% | 0.51% (metric bug, see Phase 3) |
| rolling average (3) | $4,059 | 5.26% | 44.62% |

Any new model has to beat **last value** on average error to be worth keeping.

---

## Phase 0: Bring the docs up to date

- [x] Rewrite `backend/README.md` to match the code. Remove the PyTorch GRU section,
      `COE_DATA_CSV` and `POST /api/coe/model/retrain`, none of which exist. Add
      `POST /api/coe/backfill` and explain that you run it first.
- [x] Replace `Plan.md`. Its to-do parts now live in this file, and its design notes
      moved to `docs/design.md`.
- [x] Update the root `README.md` with current status and links to the other docs.
- [ ] Pin versions in `backend/requirements.txt` (`pip freeze` shows what's installed).

Done when: someone could follow the README from a fresh clone and get the API running.

## Phase 1: Learn the data.gov.sg API by hand

- [ ] Call the API directly with `Invoke-RestMethod` before changing code. Try `limit`,
      `offset`, `sort`, `filters`, `q`, a wrong `resource_id`, and `limit=0`. Write down
      what each one returns.
- [ ] Read data.gov.sg's developer docs on rate limits and API keys.
- [ ] If there's a key: send it in a request header and read it from an environment
      variable (never hard-code it).
- [ ] Use a `requests.Session` for the paginated fetch in `data.py`.
- [ ] Add retries with backoff for timeouts and 429/5xx responses.
- [ ] Guard the pagination loop: stop if a page comes back empty. Right now it could
      loop forever (`data.py`, `while True`).
- [ ] Run `POST /api/coe/backfill` to refresh the data. Last fetched 2026-05-24.

Lesson: every API has its own rules. Learn them by experimenting first.

## Phase 2: Make my own API better designed

- [ ] Pick one rule for missing data and use it everywhere. Right now `/history`
      returns 200 with a message, but `/metrics` and `/predictions/next` return 503.
- [ ] Add a `response_model` to `/history`, `/latest` and `/backfill`.
- [ ] Add filters to `/history`: `?category=A&from=2024-01&to=2026-05`.
- [ ] Add `limit` and `offset` to `/history` (the same pagination I consume from data.gov.sg).
- [ ] Write the test before each change.
- [ ] Explore `http://127.0.0.1:8000/docs` and see how the schemas become the OpenAPI spec.

Lesson: status codes, consistent response shapes, the API as a contract.

## Phase 3: Make the evaluation trustworthy

- [ ] Fix the direction metric. Last value always predicts "unchanged", so it almost
      never counts as right (`evaluation.py`, around line 102). Decide how to score
      "no change predicted".
- [ ] Decide how to handle the gap where bidding was suspended (Apr–Jun 2020, 6 rounds
      missing). Right now the rounds either side are treated as consecutive.
- [ ] Handle the May 2022 change to category definitions (see `docs/design.md`, "Known data quirks").
- [ ] Remove the duplicated category helper in `forecast.py` and `evaluation.py`.
- [ ] Add a seasonal-naive baseline.
- [ ] Only after the above: try a scikit-learn model. Keep it only if it beats last value.

## Phase 4: Add a second API with authentication (LTA DataMall)

- [ ] Sign up for an LTA DataMall account key.
- [ ] Store it in `.env` and check `.env` is gitignored before committing anything.
- [ ] Send it as the `AccountKey` header.
- [ ] Fetch quota announcements and registration/deregistration statistics.
- [ ] Combine them with the COE data.

Lesson: real API keys, keeping secrets safe, joining two data sources.

## Phase 5: Frontend that calls my API

- [ ] Set up Next.js + TypeScript in `frontend/`.
- [ ] Show the latest prices (`/api/coe/latest`) and next-round predictions (`/api/coe/predictions/next`).
- [ ] Fix the CORS error that will appear, with FastAPI's `CORSMiddleware`.
- [ ] Handle loading, error and empty states.
- [ ] Optional: generate TypeScript types from the OpenAPI spec.
- [ ] Show "not financial advice" wording and link to the data sources.

## Phase 6: Later

- [ ] Replace the JSON files with PostgreSQL (SQLModel or SQLAlchemy).
- [ ] Make backfill safe to re-run without duplicate rows.
- [ ] Refresh data on a schedule.
- [ ] Add news/event tags (see `docs/design.md`, "Events and news").

---

## Habit for every task

1. Write the test, or a manual `Invoke-RestMethod` call, first.
2. Make it pass.
3. Run the whole test suite.
4. Commit, tick the box here, and update "Where things stand" if it changed.
