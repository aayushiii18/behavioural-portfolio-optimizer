# Behavioural Portfolio Optimizer

**A full-stack behavioural finance and portfolio optimization prototype combining FastAPI, Next.js (TypeScript), rule-based and Random Forest bias detection, SciPy Mean-Variance optimization, Monte Carlo simulation, and VADER market sentiment analysis.**

> Built for **ZeTheta Algorithms**.
>
> **Research & Prototype Disclaimer:** This repository is an educational/internship engineering prototype. It is **not** personalized financial advice, and no simulated metrics, bias adjustments, or Monte Carlo projections guarantee future investment returns.

## Table of Contents

1. [Overview & Project Motivation](#1-overview--project-motivation)
2. [Problem Statement](#2-problem-statement)
3. [Verified Features & Frontend Workflows](#3-verified-features--frontend-workflows)
4. [System Architecture](#4-system-architecture)
5. [Behavioural Finance & Optimization Methodology](#5-behavioural-finance--optimization-methodology)
6. [Data Sources & Synthetic-Data Provenance](#6-data-sources--synthetic-data-provenance)
7. [Technology Stack & Dependencies](#7-technology-stack--dependencies)
8. [Installation, Configuration & Execution](#8-installation-configuration--execution)
9. [Repository Structure](#9-repository-structure)
10. [Testing & Verification Status](#10-testing--verification-status)
11. [Limitations, Security Notes & Future Scope](#11-limitations-security-notes--future-scope)

---

## 1. Overview & Project Motivation

Traditional portfolio tools treat investors as purely rational utility maximizers. In practice, retail and early-stage investors frequently exhibit cognitive and emotional biases—such as overtrading, holding losing positions too long, selling winners early, or chasing trending stocks during bull markets—that distort portfolio weights and risk exposure.

Behavioural Portfolio Optimizer explores a unified workflow that:
- Diagnoses behavioural trading patterns via both rule-based heuristics (8 biases) and a scikit-learn `RandomForestClassifier` (4 synthetic investor profiles).
- Computes Modern Portfolio Theory (MPT) allocations (`max_sharpe` and `min_volatility`) using SciPy `SLSQP` and applies post-optimization bias-mitigation adjustments.
- Runs 1,000-path Monte Carlo forward projections alongside VADER news sentiment scoring, personalized behavioural nudges, and gamification mechanics.

---

## 2. Problem Statement

Conventional portfolio optimizers ignore behavioural risk, while standalone educational dashboards rarely connect bias diagnostics directly to quantitative asset allocation or what-if scenario comparisons. This project demonstrates how behavioural profiling, intervention nudges, sentiment cues, and constrained mean-variance optimization can be surfaced together across a decoupled Python backend and TypeScript frontend.

---

## 3. Verified Features & Frontend Workflows

The table below distinguishes **implemented**, **mock/synthetic-backed**, **partially implemented**, and **planned** functionality as verified against [backend/routes.py](backend/routes.py) and `frontend/src/app/`:

| Module / Page | Implementation Status | Verified Behavior |
|---|---|---|
| **Auth (`/login`, `/register`, `/auth/*`)** | Implemented (DB-backed) | Registers/authenticates users against PostgreSQL (`user_profiles`), hashes passwords with `bcrypt`, and issues HS256 JWT bearer tokens ([backend/auth.py](backend/auth.py)). |
| **Overview Hub (`/main`)** | Mock-backed UI | Fetches bias score summary, ML prediction, and gamification stats for hardcoded `user123` from `http://localhost:8000` and links to tool pages. *(Note: `/` root [page.tsx](frontend/src/app/page.tsx) is currently an empty 0-byte file.)* |
| **Bias Dashboard (`/dashboard`, `/bias/*`, `/ml/*`)** | Rule-based + ML (on mock trades) | Displays 0–100 scores for 8 rule-based biases (`BiasDetector`) and 4-class `RandomForestClassifier` predictions (`MLBiasPredictor`) with feature extraction and nudges. |
| **Portfolio Optimizer (`/portfolio`, `/portfolio/optimize`)** | Implemented (hybrid live/fallback data) | Optimizes equity weights via SciPy `SLSQP` (`max_sharpe` or `min_volatility`), applies heuristic bias adjustments, compares `equal_weight`, `optimal`, and `bias_adjusted` metrics, and runs 1,000-path Monte Carlo projections. |
| **What-If Simulator (`/simulator`)** | Implemented (calls `/portfolio/optimize`) | Calls `/portfolio/optimize` side-by-side for a selected bias (`overconfident`, `loss_averse`, `fomo`, `herd_mentality`) vs. `rational` to compare allocations and Monte Carlo outcomes. |
| **Trade Journal (`/journal`, `/transactions/*`)** | Mock-backed | Generates 50 synthetic trades (`TransactionAnalyzer.generate_mock_transactions`) on request, filters by buy/sell/market regime, tags trades, and computes win/loss, holding period, panic-sell, and FOMO-buy counts. |
| **Sentiment Analyzer (`/sentiment`, `/sentiment/*`)** | Live `yfinance` + sample headlines | Scores per-stock `yf.Ticker(symbol).news` headlines and 10 hardcoded sample market headlines using VADER (`SentimentIntensityAnalyzer`); evaluates emotional trading against synthetic transactions. |
| **Nudges & Gamification (`/nudges`, `/nudges/*`, `/gamification/*`)** | Rule-based + mock leaderboard | Generates severity-ranked nudges, cooling-off advisories, points, 10 badge definitions, 5 investor levels, random daily challenges, and a hardcoded 5-user mock leaderboard. |
| **Database Models (`Portfolio`, `BehaviouralEvent`)** | Partially implemented | Tables are defined in [backend/database.py](backend/database.py), and `UserProfile` stores `risk_tolerance`, `loss_aversion_coefficient`, and `overconfidence_score`, but bias/trade/portfolio routes currently use query params and synthetic per-request trades rather than persisting trades or reading profile risk parameters from SQL. |

---

## 4. System Architecture

```mermaid
flowchart TD
    UI["Next.js 16 TypeScript UI (localhost:3000)"] -->|"Axios calls (hardcoded localhost:8000)"| API["FastAPI Router (backend/main.py, backend/routes.py)"]

    API -->|"SQLAlchemy + JWT Auth"| PG["PostgreSQL (UserProfile, Portfolio, BehaviouralEvent)"]
    API -->|"Rule-Based Analysis"| BD["BiasDetector (8 Biases)"]
    API -->|"12-Feature Classification"| MLP["MLBiasPredictor (RandomForestClassifier + StandardScaler)"]
    API -->|"Portfolio + Simulation"| PO["PortfolioOptimizer (SciPy SLSQP + Monte Carlo)"]
    API -->|"News NLP"| SA["SentimentAnalyzer (VADER)"]
    API -->|"Interventions & Rewards"| NG["NudgeEngine & GamificationEngine"]

    TXN["TransactionAnalyzer (Synthetic Trade Generator)"] --> BD
    TXN --> MLP
    TXN --> NG

    PKL["ml_pipeline/models/saved_models/ (bias_model.pkl, scaler.pkl)"] --> MLP
    YF["Yahoo Finance API (yfinance)"] -->|"Fallback to 504-day synthetic prices if unavailable"| PO
    YF -->|"Stock news headlines + 10 sample market headlines"| SA
```

---

## 5. Behavioural Finance & Optimization Methodology

### 5.1 Rule-Based Bias Detection (`BiasDetector`)
[backend/core/behavioural/bias_detection.py](backend/core/behavioural/bias_detection.py) scores **8 behavioural biases** on a `0–100` scale (`Minimal < 25`, `Low 25–49`, `Medium 50–74`, `High >= 75`) from transaction lists:
1. **Overconfidence:** Trading frequency (`len(txns) / 12` monthly threshold tiers) plus a `+15` penalty when mean trade value exceeds `10,000`.
2. **Loss Aversion:** Tracks sold winners with `< 10%` gain and positions sold at `> 15%` loss. *(Note: current code applies an extra `* 100` multiplier after weighting ratios by `50`, clamping non-zero scores to `100`.)*
3. **Recency Bias:** Share of trades in the past 30 days buying in `bull` or selling in `bear` conditions (`20` baseline if no recent trades).
4. **Herd Mentality:** Weighted proportion of trades in popular tickers (`TSLA`, `GME`, `AMC`, `NVDA`, `META`) and `BUY` trades during `bull` regimes.
5. **Anchoring:** Share of sells executed within `2%` of the recorded buy price.
6. **FOMO:** Scaled ratio (`* 200`, capped at `100`) of `BUY` trades with `quantity > 8` during `bull` conditions.
7. **Disposition Effect:** Share of analyzed matched sells closing at a positive gain (`pnl > 0`).
8. **Confirmation Bias:** Maximum single-ticker trade concentration relative to total trades.

`analyze_all_biases()` computes `overall_score` as the unweighted mean (`np.mean`) across all 8 bias scores (`self.bias_weights` is declared in `__init__` but not applied in the mean calculation).

### 5.2 Machine Learning Bias Classifier (`MLBiasPredictor` & `ml_pipeline`)
- **Model:** `RandomForestClassifier(n_estimators=100, max_depth=10, random_state=42)` paired with `StandardScaler` ([ml_pipeline/train_model.py](ml_pipeline/train_model.py), [backend/core/ml/bias_predictor.py](backend/core/ml/bias_predictor.py)).
- **Target Classes (4 synthetic archetypes):** `overconfident`, `loss_averse`, `fomo`, `rational`.
- **Input Features (12):** `trades_per_month`, `avg_quantity`, `avg_value`, `buy_sell_ratio`, `bull_ratio`, `bear_ratio`, `volatile_ratio`, `avg_holding_days`, `max_trade_value`, `total_trades`, `unique_stocks`, `concentration_ratio`.
- **Serialization:** Artifacts stored in `ml_pipeline/models/saved_models/` (`bias_model.pkl`, `scaler.pkl`, [metadata.json](ml_pipeline/models/saved_models/metadata.json)).

### 5.3 Portfolio Optimization & Simulation (`PortfolioOptimizer`)
[backend/core/optimization/portfolio_optimizer.py](backend/core/optimization/portfolio_optimizer.py) uses `risk_free_rate = 0.05` and `trading_days = 252`:
- **Optimization Solver:** Uses `scipy.optimize.minimize(..., method="SLSQP")` with constraints $\sum_i w_i = 1$ and long-only bounds $0 \le w_i \le 1$ (note: `pyportfolioopt` is listed in [requirements.txt](requirements.txt) but is **not** imported or invoked in `PortfolioOptimizer`).
  - `max_sharpe`: Minimizes negative annualized Sharpe ratio.
  - `min_volatility`: Minimizes annualized portfolio standard deviation.
- **Metrics Computed:** Annualized expected return, annualized volatility, Sharpe ratio, Sortino ratio (downside return deviation), and maximum drawdown across `equal_weight`, `optimal`, and `bias_adjusted` portfolios.
- **Four Heuristic Bias-Adjustment Transformations (`apply_bias_adjustments`):**
  1. **Overconfident** (or score `> 60`): Caps any single weight at `0.25` and renormalizes.
  2. **Loss Averse** (or score `> 60`): Scales weights by `0.90` and shifts `0.10` into index `0` (assumed most stable asset).
  3. **FOMO** (or score `> 60`): Multiplies the highest-weighted asset by `0.80` and renormalizes.
  4. **Herd Mentality** (or score `> 60`): Blends `0.8 * w + 0.2 * equal_weights`.
- **Monte Carlo Simulation (`run_monte_carlo`):** Generates **1,000** normal daily-return trajectories over **252 trading days** starting at **₹1,00,000** (`initial_value = 100000`) using empirical portfolio mean and standard deviation, reporting 5th/10th/25th/50th/75th/90th/95th percentiles, `var_95`, and `probability_of_profit`.
- **Efficient Frontier (`generate_efficient_frontier`):** Samples random normalized weight vectors sorted by volatility (50 portfolios in `GET /portfolio/frontier` and `optimize_portfolio()`, returning the first 20 points from `optimize_portfolio()`), rather than solving an exact convex efficient-frontier curve.
- **Backtesting Scope:** **No historical walk-forward backtesting or transaction-cost/slippage simulation is implemented.**

### 5.4 Sentiment, Nudges & Gamification
- **Sentiment (`SentimentAnalyzer`):** Uses `vaderSentiment` (`compound >= 0.05` `POSITIVE`, `<= -0.05` `NEGATIVE`) on Yahoo Finance stock headlines or 10 sample market headlines, and flags `panic_sells` / `fomo_buys` against market sentiment.
- **Nudges (`NudgeEngine`) & Gamification (`GamificationEngine`):** Delivers bias-severity messages, 24–72 hour cooling-off recommendations, points, 10 badges, 5 investor levels (`Seedling` to `Master`), daily challenges, and a mock leaderboard.

---

## 6. Data Sources & Synthetic-Data Provenance

| Data Domain | Source & Provenance | Important Qualification |
|---|---|---|
| **ML Training Dataset** | [ml_pipeline/data/raw/training_data.csv](ml_pipeline/data/raw/training_data.csv) generated by [ml_pipeline/generate_training_data.py](ml_pipeline/generate_training_data.py) | **200 synthetic rows** (50 simulated users × 4 classes), split 80/20 (`160` train / `40` test). Any **100% accuracy** figure reported for the model reflects classification accuracy on cleanly separated synthetic archetypes, **not** empirical investor data or financial return performance. |
| **User Transactions** | `TransactionAnalyzer.generate_mock_transactions()` | Randomly generated synthetic trades per API request (`AAPL`, `GOOGL`, `MSFT`, `TSLA`, `AMZN`, `META`, `NVDA` with random market conditions), not persisted trades. |
| **Historical Asset Prices** | Live `yfinance` download (`2y` default in `PortfolioOptimizer`) | Automatically falls back to `generate_mock_prices()` (**504 business days** of `np.random.seed(42)` normal returns with 10% annualized mean / 20% volatility) if `yfinance` returns empty data or errors. |
| **Market News Sentiment** | `yf.Ticker(symbol).news` (per-stock) and 10 hardcoded sample headlines (`analyze_market_sample_news`) | General market sentiment (`/sentiment/market`) and `/sentiment/emotional/{user_id}` analyze static sample headlines rather than a live news feed. |

---

## 7. Technology Stack & Dependencies

### Backend & ML ([requirements.txt](requirements.txt))
- **API & Auth:** `fastapi==0.104.1`, `uvicorn==0.24.0`, `pydantic==2.5.2`, `pydantic-settings==2.1.0`, `python-jose==3.3.0`, `passlib==1.7.4`, `python-multipart==0.0.6`, `python-dotenv==1.0.0`
- **Database:** `sqlalchemy==2.0.23`, `psycopg2-binary==2.9.9`, `alembic==1.12.1`
- **Quant, ML & Data:** `numpy==1.26.2`, `pandas==2.1.3`, `scikit-learn==1.3.2`, `scipy==1.11.4`, `yfinance==0.2.33`
- **Missing / Unused Dependency Notes:**
  - `vaderSentiment` is **imported** in [backend/core/behavioural/sentiment_analyzer.py](backend/core/behavioural/sentiment_analyzer.py) (and transitively loaded by [backend/routes.py](backend/routes.py)) but is **absent from `requirements.txt`**.
  - `pyportfolioopt==1.5.5`, `matplotlib`, `seaborn`, `plotly`, `redis`, and `celery` appear in `requirements.txt` without active usage in the backend runtime paths.

### Frontend ([frontend/package.json](frontend/package.json))
- **Framework:** `next@16.2.1`, `react@19.2.4`, `react-dom@19.2.4`, `typescript@^5`
- **Styling & HTTP:** `tailwindcss@^4`, `@tailwindcss/postcss@^4`, `axios@^1.14.0`, `lucide-react@^1.7.0`, `jwt-decode@^4.0.0`, `react-hook-form@^7.72.0` *(Note: `recharts` and `@mui/material` are declared in `package.json`, while existing pages use Tailwind CSS utility classes without importing Recharts.)*

---

## 8. Installation, Configuration & Execution

### Important Path & Packaging Caveats
- [requirements.txt](requirements.txt) resides at the **repository root**, whereas [backend/dockerfile](backend/dockerfile) (`COPY requirements.txt .`) and [.github/workflows/main.yml](.github/workflows/main.yml) (`cd backend && pip install -r requirements.txt`) expect it inside `backend/`. Until aligned in build configs, install Python dependencies from the **repository root**.
- Install `vaderSentiment` explicitly alongside `requirements.txt` so [backend/routes.py](backend/routes.py) can import `SentimentAnalyzer`.
- **No `.env.example` exists** in the repository, and the `frontend/src/app/` pages call hardcoded `http://localhost:8000/...` URLs rather than reading `NEXT_PUBLIC_API_URL`.

### Local Setup (Backend + ML Artifacts)

```bash
git clone https://github.com/aayushiii18/behavioural-portfolio-optimizer.git
cd behavioural-portfolio-optimizer

python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate

pip install -r requirements.txt
pip install vaderSentiment
```

Create a `.env` file in `backend/` (or export environment variables) with your own values:

```env
DATABASE_URL=postgresql://<db_user>:<db_password>@localhost:5432/behavioural_portfolio
SECRET_KEY=<generate-a-long-random-secret-key>
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

*(For local testing without PostgreSQL, `sqlite:///./test.db` works with SQLAlchemy `create_engine`.)*

Start the FastAPI backend from `backend/`:

```bash
cd backend
uvicorn main:app --reload
```

API docs will be available at `http://localhost:8000/docs`.

*(Optional)* Regenerate synthetic training data and retrain the saved Random Forest model from the repository root:

```bash
python ml_pipeline/generate_training_data.py
python ml_pipeline/train_model.py
```

### Local Setup (Frontend)

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000/main` (note that `http://localhost:3000/` maps to an empty `frontend/src/app/page.tsx`).

### Docker Compose Warning
A multi-container configuration exists at [docker-compose.yml](docker-compose.yml) defining `database` (`postgres:15`), `backend`, and `frontend`. Note two current caveats:
1. It contains **hardcoded development placeholder values** for `POSTGRES_PASSWORD` and `SECRET_KEY`; replace these with external environment configuration before any non-local deployment.
2. `docker compose build` currently encounters the `backend/dockerfile` path mismatch (`COPY requirements.txt .` with build context `./backend`, while `requirements.txt` sits at the repo root).

---

## 9. Repository Structure

```text
behavioural-portfolio-optimizer/
├── .github/
│   └── workflows/
│       └── main.yml                     # CI: runs 21 bias/ML tests & frontend build (continue-on-error)
├── backend/
│   ├── core/
│   │   ├── behavioural/
│   │   │   ├── bias_detection.py        # 8 rule-based bias detectors
│   │   │   ├── gamification.py          # Points, 10 badges, 5 levels, mock leaderboard
│   │   │   ├── nudge_engine.py          # Severity-ranked nudges & cooling-off logic
│   │   │   └── sentiment_analyzer.py    # VADER stock news & sample market sentiment
│   │   ├── ml/
│   │   │   └── bias_predictor.py        # Loads saved_models/*.pkl and predicts 4 classes
│   │   └── optimization/
│   │       └── portfolio_optimizer.py   # SciPy SLSQP MPT, bias adjustments, Monte Carlo
│   ├── data/
│   │   ├── collectors/market_data.py    # yfinance market data collector
│   │   └── processors/transaction_analyzer.py  # Synthetic trade generator & trade metrics
│   ├── tests/
│   │   ├── test_api.py                  # 18 API test functions (FastAPI TestClient)
│   │   ├── test_bias_detection.py       # 12 bias & transaction test functions
│   │   └── test_ml_model.py             # 9 ML & portfolio optimizer test functions
│   ├── auth.py                          # bcrypt hashing & HS256 JWT helpers
│   ├── database.py                      # SQLAlchemy models (UserProfile, Portfolio, BehaviouralEvent)
│   ├── dockerfile                       # Backend container definition
│   ├── main.py                          # FastAPI app & CORS setup
│   ├── routes.py                        # REST endpoints
│   └── schemas.py                       # Pydantic request/response schemas
├── docs/
│   ├── API_DOCUMENTATION.md
│   ├── README.md
│   └── USER_MANUAL.md
├── frontend/
│   ├── src/app/
│   │   ├── components/navbar.tsx
│   │   ├── dashboard/page.tsx           # 8-bias & ML prediction view
│   │   ├── journal/page.tsx             # Synthetic trade journal & filters
│   │   ├── login/page.tsx               # Login form
│   │   ├── main/page.tsx                # Overview hub
│   │   ├── nudges/page.tsx              # Nudges, badges, challenges, leaderboard
│   │   ├── page.tsx                     # Empty root page (0 bytes)
│   │   ├── portfolio/page.tsx           # Optimizer & Monte Carlo view
│   │   ├── register/page.tsx            # Registration form
│   │   ├── sentiment/page.tsx           # Stock & sample market sentiment UI
│   │   └── simulator/page.tsx           # Biased vs. rational comparison view
│   ├── dockerfile                       # Next.js container definition
│   └── package.json                     # Next.js 16 / React 19 / Tailwind v4 deps
├── ml_pipeline/
│   ├── data/raw/training_data.csv       # 200 synthetic training rows (header + 200 samples)
│   ├── generate_training_data.py        # Generates 4 synthetic investor archetypes
│   ├── models/saved_models/
│   │   ├── bias_model.pkl               # Pickled RandomForestClassifier (scikit-learn 1.3.2)
│   │   ├── metadata.json                # Model metadata & 12 feature names
│   │   └── scaler.pkl                   # Pickled StandardScaler (scikit-learn 1.3.2)
│   └── train_model.py                   # 80/20 split training & model serialization
├── .gitignore
├── __init__.py
├── docker-compose.yml
├── README.md
└── requirements.txt                     # Python dependencies at repo root
```

---

## 10. Testing & Verification Status

The repository contains **39 test functions** across three files inside `backend/tests/`:
- [backend/tests/test_bias_detection.py](backend/tests/test_bias_detection.py): **12** test functions
- [backend/tests/test_ml_model.py](backend/tests/test_ml_model.py): **9** test functions
- [backend/tests/test_api.py](backend/tests/test_api.py): **18** test functions

### CI Pipeline Scope ([.github/workflows/main.yml](.github/workflows/main.yml))
- The `test-backend` job sets SQLite/env vars (`DATABASE_URL=sqlite:///./test.db`) and runs **only the 21 tests** in `tests/test_bias_detection.py` and `tests/test_ml_model.py` (`test_api.py` is **not** executed by CI).
- CI invokes `cd backend && pip install -r requirements.txt` despite `requirements.txt` being at the repo root, and `test-frontend` sets `continue-on-error: true`.

### Audited Local Verification Results (Python `3.10.6`)
- **`py_compile` syntax check** across 13 Python modules in `backend/` and `ml_pipeline/`: **passed** (exit `0`).
- **`pytest tests/test_bias_detection.py tests/test_ml_model.py -v` (21 tests):** **15 passed, 1 failed, 5 errors** in this local environment:
  - **15 passed:** All 12 tests in `test_bias_detection.py`, plus `test_model_files_exist`, `test_feature_extraction`, and `test_nudge_generation` in `test_ml_model.py`.
  - **1 failed (`TestMLModel.test_model_prediction`):** Failed with `AttributeError: 'DecisionTreeClassifier' object has no attribute 'monotonic_cst'` because `bias_model.pkl` / `scaler.pkl` were pickled under `scikit-learn==1.3.2` while the local Python environment had `scikit-learn==1.7.2`.
  - **5 errors (`TestPortfolioOptimizer.*`):** Errored at setup with `ModuleNotFoundError: No module named 'yfinance'`.
- **`pytest tests/test_api.py` (18 tests):** **Errored during collection** with `sqlalchemy.exc.ArgumentError: Expected string or URL object, got None` because `DATABASE_URL` was not configured in the environment. *(Additionally, lines 29–69 of [backend/tests/test_api.py](backend/tests/test_api.py) place `try/except` blocks at class indentation rather than inside `test_register_user`, `test_login_user`, and `test_login_wrong_password`.)*

---

## 11. Limitations, Security Notes & Future Scope

### Current Limitations & Technical Debt
- **Synthetic Data Reliance:** Bias detection, ML classification, transaction journaling, nudges, and gamification endpoints operate on per-request synthetic data rather than persisted user trade histories or empirical brokerage datasets.
- **No Historical Backtesting:** The optimizer compares static metrics and forward Monte Carlo draws in-sample without walk-forward validation, rebalancing schedules, or transaction costs.
- **Dependency & Packaging Mismatches:** `requirements.txt` sits at the root while Docker/CI look in `backend/`; `vaderSentiment` is omitted from `requirements.txt`; and `bias_model.pkl` requires either `scikit-learn==1.3.2` or retraining with `ml_pipeline/train_model.py`.
- **Frontend Wiring:** Frontend pages hardcode `http://localhost:8000` and demo user `user123`, root `/` [page.tsx](frontend/src/app/page.tsx) is empty, and `frontend/src/navbar.tsx` duplicates `frontend/src/app/components/navbar.tsx`.
- **No License File:** No `LICENSE` file is currently present in the repository.

### Security Notes
- Replace placeholder secrets in [docker-compose.yml](docker-compose.yml) and never reuse development credentials (`SECRET_KEY`, database passwords) in shared or production environments.
- [backend/auth.py](backend/auth.py) expects `SECRET_KEY`, `ALGORITHM`, and `ACCESS_TOKEN_EXPIRE_MINUTES` to be defined in the environment before startup.

### Planned / Future Scope
- Persist real user portfolios, trade logs, and bias events in PostgreSQL and connect `UserProfile` risk metrics directly to `PortfolioOptimizer`.
- Replace hardcoded `localhost:8000` and `user123` frontend calls with `NEXT_PUBLIC_API_URL` and authenticated JWT user sessions.
- Align `backend/dockerfile`, CI paths, and `requirements.txt` (including `vaderSentiment`), fix `test_api.py` auth tests, and retrain/version-align serialized scikit-learn models.
- Add historical walk-forward backtesting with transaction costs and interactive Recharts visualizations.
