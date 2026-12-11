# Macro Market Analysis & ZAR/USD Volatility Forecasting

[![Quantitative Market Analysis CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/Quantitative-Market-Analysis/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A macro market research and time-series modeling framework in Python (`pandas`) built to study ZAR/USD volatility regimes, conditional variance dynamics, and macro positioning filters.

---

## Core Capabilities & Architecture

* **Market Data & Volatility Regime Modeling:** Evaluates historical FX series and conditional volatility persistence to identify macro shifts and regime transitions in ZAR/USD.
* **Macro Forecasting & Backtest Framework (`src/macro_forecasting_model.py`):** Generates out-of-sample volatility and regime forecasts to support risk-adjusted macro positioning and backtesting.
* **Automated Testing & Governance:** Includes `pytest` validation (`tests/test_backtest_engine.py`) under GitHub Actions and static AST code auditing (`repo_auditor.py`).

---

## Mathematical Specifications

### 1. Conditional Variance Dynamics ($\text{GARCH}(1,1)$)

$$\sigma_t^2 = \omega + \alpha \varepsilon_{t-1}^2 + \beta \sigma_{t-1}^2$$

### 2. Realized Volatility Estimator

$$\hat{\sigma}_{\text{RV}} = \sqrt{\frac{252}{N} \sum_{t=1}^{N} r_t^2}$$

Where $r_t$ denotes daily log returns and $\alpha + \beta < 1$ governs volatility persistence across macro regimes.

---

## Repository Structure

```text
Quantitative-Market-Analysis/
├── .devcontainer/                  # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml                  # GitHub Actions automated test workflow
├── src/
│   └── macro_forecasting_model.py  # Time-series & ZAR/USD forecasting model
├── tests/
│   └── test_backtest_engine.py     # Automated pytest backtest suite
├── README.md                       # System documentation
└── repo_auditor.py                 # Static AST analysis governance tool
