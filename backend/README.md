# backend

Python/FastAPI backend for the Singapore COE tracker and next-round predictor.

It fetches official COE bidding results from data.gov.sg, cleans and validates
them, stores them as local JSON files, and serves history, latest results,
baseline predictions and evaluation metrics over a REST API.

## Run locally

From the `backend` folder:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then open the interactive API docs at <http://127.0.0.1:8000/docs>.

### First run: load the data

The data files are not committed to git, so a fresh clone has no data. Run the
backfill once (from the `/docs` page, or in PowerShell):

```powershell
Invoke-RestMethod -Method Post http://127.0.0.1:8000/api/coe/backfill
```

This downloads every record from data.gov.sg and writes:

- `data/raw/coe_bidding_results_raw.json`: records exactly as the API returned them
- `data/processed/coe_bidding_results_clean.json`: cleaned and validated records

Each file has a `*_metadata.json` file next to it with the record count and timestamp.
Run the backfill again whenever you want fresher data.

## Endpoints

| Method | Path | What it does |
|---|---|---|
| GET | `/health` | Returns `{"status": "ok"}` |
| POST | `/api/coe/backfill` | Downloads all records from data.gov.sg, saves raw and clean JSON, returns counts |
| GET | `/api/coe/history` | Returns all stored clean records |
| GET | `/api/coe/latest` | Fetches the 10 most recent records live from data.gov.sg (not from storage) and cleans them |
| GET | `/api/coe/model/metrics` | Scores the baseline forecasts on past data |
| GET | `/api/coe/predictions/next` | Predicts the next bidding round for Categories A–E |

Query parameters:

- `/api/coe/model/metrics`: `test_fraction` (between 0 and 1, default `0.2`) and
  `rolling_window` (at least 1, default `3`)
- `/api/coe/predictions/next`: `rolling_window` (at least 1, default `3`)

Invalid query values return `422`.

When no clean data has been saved yet:

- `/api/coe/model/metrics` and `/api/coe/predictions/next` return `503`
- `/api/coe/history` returns `200` with `{"status": "missing_data", ...}`

## How the code is organised

```
data.gov.sg ─► data.py ─► storage.py (raw) ─► clean_data.py + schemas.py ─► storage.py (clean)
                                                                                  │
                         main.py (API) ◄── forecast.py ◄── evaluation.py ◄────────┘
```

| File | Responsibility |
|---|---|
| `app/main.py` | FastAPI app and route handlers |
| `app/data.py` | Calls the data.gov.sg `datastore_search` API, with pagination for the full download |
| `app/storage.py` | Reads and writes the JSON files under `data/` |
| `app/clean_data.py` | Turns raw strings like `"1,239"` and `"Category A"` into integers and `"A"`, then sorts |
| `app/schemas.py` | Pydantic models that validate records and define the API response shapes |
| `app/forecast.py` | Baseline forecasts: last value and rolling average |
| `app/evaluation.py` | Walk-forward evaluation of the baselines |

## Data

- Source: data.gov.sg dataset `d_69b3380ad7e51aff3a7dcc84eba52b8a` (COE bidding results)
- Coverage: January 2010 onwards, two bidding rounds a month, Categories A–E
- Bidding was suspended from April to June 2020, so those 6 rounds are missing

A clean record looks like this:

```json
{
    "month": "2026-05",
    "bidding_no": 2,
    "category": "A",
    "quota": 1239,
    "bids_success": 1227,
    "bids_received": 2283,
    "premium": 124229
}
```

## Forecasts and evaluation

There is no machine-learning model yet. The two baselines are:

- **Last value:** the next premium equals the latest premium.
- **Rolling average:** the next premium is the average of the latest `rolling_window` premiums.

The evaluation is walk-forward. For each category, the last `test_fraction` of the
rounds is the test set. Each test round is predicted using only the rounds before it,
so no future data leaks into a prediction. It reports:

- mean absolute error (in dollars)
- mean absolute percentage error
- direction accuracy: whether the predicted move (up, down or unchanged) matched the real one

Last value always predicts "unchanged", so its direction accuracy is close to 0%.
This is a known issue with the metric, not a sign the forecast is useless. See
`ROADMAP.md`, Phase 3.

## Tests

```powershell
python -m pytest
```

The tests never call the real API. They replace `requests.get` and the storage
functions with fakes using pytest's `monkeypatch`, and call the endpoints through
FastAPI's `TestClient`.

## Current limitations

- Data is stored in JSON files, not a database.
- Only the two baselines exist. There is no trained model.
- data.gov.sg is the only data source.
- Fetching has no retries, and package versions are not pinned.

What's planned next is in [`../ROADMAP.md`](../ROADMAP.md).
