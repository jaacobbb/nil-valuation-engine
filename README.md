# NIL Valuation Engine

Prices college quarterbacks and wide receivers for NIL (Name, Image, and Likeness) deals by asking what the NFL free-agent market pays for the same production.

Built for Stanford Football with two teammates and the program's head of technology.

**Live demo:** https://nil-valuation-engine.vercel.app

![App screenshot](docs/screenshot.png)

## How it works

1. Enter a player's season stats and the program's total NIL budget.
2. A random forest model predicts the share of an NFL salary cap that a free agent with those stats signed for.
3. The app applies that share to the NIL budget and returns a recommended annual offer and a tier.

Example: a quarterback predicted at 5.07% of cap, on a $10M budget, gets a recommended offer of $506,715.

Contracts are modeled as a percent of the salary cap, not in dollars, so a 2012 deal and a 2025 deal are comparable.

## Data

| | Quarterbacks | Wide receivers |
|---|---|---|
| Production stats | PFF season summaries, 2010 to 2025 | PFF season summaries, 2010 to 2024 |
| Contracts | Spotrac free-agent signings, 2011 to 2025 | Spotrac free-agent signings |
| Matched signings | 113 (74 players) | 133 (104 players) |

Each signing is joined to the player's stats from the season before. Only rate stats are used, so playing time does not leak into the price. The raw data files are licensed and are not in this repo.

**QB features:** completion %, yards per attempt, average depth of target, time to throw, big-time throw rate, turnover-worthy play rate, PFF passing grade, drop rate, pressure-to-sack rate.

**WR features:** yards per route run, catch %, yards per reception, yards after catch per reception, average depth of target, route rate, drop rate, contested catch rate, targeted QB rating, PFF route grade.

## Results

All numbers are on held-out players. Splits are grouped by player, so nobody appears in both training and test data. Error is mean absolute error (MAE) in points of salary cap.

| Model | QB test MAE | WR test MAE |
|---|---|---|
| Baseline: predict the average for everyone (all rows) | 2.51 | 1.82 |
| Lasso | 2.71 | 1.46 |
| Lasso, log target | 2.20 | not run |
| **Random forest, log target (shipped)** | **1.94** | **1.49** |

On a $10M budget, that is an average miss of about $194K for quarterbacks and $149K for wide receivers.

- QB: 64.7% of test predictions land within 1 cap point, 76.5% within 2.
- WR: 47.8% within 1 cap point, 73.9% within 2.
- 5-fold grouped cross-validation R²: 0.30 (QB), 0.28 (WR).

## Limitations

- The samples are small: 17 quarterbacks and 23 receivers in the test sets.
- Stats explain under a third of the variance in contracts. Age, injuries, team need and timing are not in the model.
- The model misses most on stars. The largest WR error was 5.7 cap points.
- It assumes NFL pricing carries over to college. Treat the output as an anchor for negotiation, not a final number.

## Stack

- **Models:** Python, scikit-learn (random forest, Lasso), pandas, NumPy
- **Back end:** FastAPI, joblib
- **Front end:** React, Vite, Recharts

## Run locally

Back end:

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Front end:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000. The dev server forwards `/predict` to the back end.

## API

`POST /predict/qb`

```json
{
  "completion_percent": 66.1,
  "ypa": 7.4,
  "avg_depth_of_target": 8.9,
  "avg_time_to_throw": 2.7,
  "btt_rate": 4.5,
  "twp_rate": 2.8,
  "grades_pass": 82.0,
  "drop_rate": 5.5,
  "pressure_to_sack_rate": 17.0,
  "nil_budget": 10000000
}
```

Response fields: `cap_percent`, `recommended_nil`, `nil_budget`, `percentile_tier`.

`POST /predict/wr` takes the ten WR features plus `nil_budget`. `GET /health` returns `{"status": "ok"}`.

## Repo layout

```
backend/main.py        FastAPI service, loads the saved models
backend/models/        Trained models and scalers
frontend/              React app
qbmodel.ipynb          QB data prep, model comparison, evaluation
wrModel.ipynb          WR data prep, model comparison, evaluation
```
