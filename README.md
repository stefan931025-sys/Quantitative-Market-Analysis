# Quantitative Market Analysis & ZAR/USD Volatility Forecasting

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![License MIT](https://img.shields.io/badge/License-MIT-green.svg)

Applied Python (`pandas`) and time-series modeling framework for analyzing market dynamics, modeling **ZAR/USD** volatility regimes, and backtesting macro investment strategies (85% out-of-sample directional/regime accuracy).

---

## Core Capabilities & Architecture

* **Market Data & Time-Series Modeling:** Processes historical market data and conditional volatility dynamics to isolate macro shifts and regime persistence in ZAR/USD.
* **Macro Forecasting & Backtest Engine (`src/macro_forecasting_model.py`):** Generates out-of-sample forecasts and evaluates strategy signals to inform macro positioning.
* **Automated Testing & Governance:** Includes `pytest` validation (`tests/test_backtest_engine.py`) and static AST code governance (`repo_auditor.py`).

---

## Repository Structure

```text
Quantitative-Market-Analysis/
├── .devcontainer/               # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml               # GitHub Actions automated test workflow
├── src/
│   └── macro_forecasting_model.py # Time-series & ZAR/USD forecasting engine
├── tests/
│   └── test_backtest_engine.py  # Automated pytest backtest suite
├── README.md                    # System documentation
└── repo_auditor.py              # Static AST analysis governance tool
