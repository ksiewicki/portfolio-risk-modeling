# Portfolio Risk Modeling and Factor Attribution

A scenario-based portfolio risk analysis of a static five-stock U.S. technology portfolio using Python.

The project starts from 1,000 joint one-week payoff scenarios for MSFT, AAPL, NVDA, AMZN, and GOOGL. It aggregates security-level scenarios into portfolio returns, evaluates the resulting loss distribution, constructs a sparse explanatory factor representation with L1-regularized regression, and attributes portfolio risk back to the underlying return factors.

## Project Overview

The analysis follows an ARPM-inspired portfolio-risk workflow:

1. **Value aggregation** — calculate the current portfolio value and capital weights from share holdings and current market values.
2. **Performance aggregation** — convert simulated security payoffs into returns and aggregate them into portfolio-return scenarios.
3. **Ex-ante evaluation** — analyze the portfolio loss distribution using expected loss, variance, volatility, Value-at-Risk (VaR), Expected Shortfall (ES), and scenario loss probabilities.
4. **Performance attribution** — estimate a sparse linear factor representation of portfolio returns using probability-weighted L1-regularized regression.
5. **Risk attribution** — decompose portfolio ES, variance, and volatility into Euler risk contributions under both a sparse-factor representation and an all-stock representation.

## Portfolio and Data

- **Current date in the analysis:** February 1, 2023
- **Investment horizon:** One business week
- **Assets:** MSFT, AAPL, NVDA, AMZN, GOOGL
- **Scenarios:** 1,000 joint payoff scenarios with equal probabilities
- **Portfolio:** Static buy-and-hold portfolio
- **Holdings:** 1,000 MSFT, 2,000 AAPL, 10,000 NVDA, 2,000 AMZN, and 2,000 GOOGL shares

The payoff scenarios and probabilities are treated as inputs to this project. Their generation and forecast validation are outside the scope of the notebook, so the reported risk measures characterize the supplied scenario distribution rather than independently verified forecasts.

## Selected Results

Under the supplied scenario distribution:

- Current portfolio value is approximately **$1.123 million**.
- Expected one-week portfolio return is approximately **0.367%**.
- Portfolio volatility is approximately **4.80%**.
- Smoothed 95% VaR (loss quantile) is approximately **7.22%**.
- 95% Expected Shortfall is approximately **9.76%**.
- Approximately **46.8%** of supplied scenarios produce a negative portfolio return.
- NVDA represents approximately **17.38% of portfolio capital**, but contributes approximately **25.99% of 95% ES** and **29.44% of portfolio variance**, illustrating the difference between capital concentration and risk concentration.

## Methodology

### Scenario-Based Portfolio Returns

For stock $n$ and scenario $j$, the projected return is,

$$
R_n^{(j)} = \frac{\Pi_n^{(j)} - v_n}{v_n},
$$

where $\Pi_n^{(j)}$ is the projected payoff and $v_n$ is the current market value.

Portfolio returns are aggregated using current capital weights:

$$
R_p^{(j)} = \mathbf{w}^{\top}\mathbf{R}^{(j)}.
$$

Portfolio loss is defined as,

$$
L = -R_p.
$$

The portfolio loss distribution is evaluated using expected loss, variance, volatility, a smoothed 95% loss quantile (VaR), Expected Shortfall (ES), and scenario loss probabilities.

### Sparse Factor Representation

The notebook uses L1-regularized regression to estimate,

$$
R_p = \alpha + \boldsymbol{\beta}^{\top}\mathbf{Z} + U,
$$

where the five stock returns are candidate explanatory factors. The intercept and residual are retained as an additional component so that the sparse representation reconstructs the portfolio-return scenarios exactly.

### Euler Risk Attribution

For a linear loss representation,

$$
L = \boldsymbol{\gamma}^{\top}\mathbf{Z},
$$

the variance contribution of factor $k$ is,

$$
RC_k^{\mathrm{Var}} = \gamma_k(\Sigma_Z\boldsymbol{\gamma})_k.
$$

Volatility contributions are obtained by scaling variance contributions by total portfolio volatility. Expected Shortfall contributions are obtained from each factor's loss exposure and its average realization under the portfolio's worst-tail scenario weights.

The notebook compares these risk contributions with capital weights to identify positions whose contribution to portfolio risk is disproportionate to their invested capital.

## Repository Structure

```text
portfolio-risk-modeling/
├── Portfolio_Risk_Modeling_and_Factor_Attribution.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    ├── db_PP_market_payoffs.csv
    └── db_PP_market_values.csv
```

## Getting Started

### 1. Create and activate a virtual environment

On Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

On macOS/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch JupyterLab

```bash
jupyter lab
```

Open `Portfolio_Risk_Modeling_and_Factor_Attribution.ipynb` and run the notebook from top to bottom.

The notebook expects the two CSV files to remain inside the `data/` directory.

## Technology

- Python
- NumPy
- pandas
- SciPy
- scikit-learn
- Matplotlib
- seaborn
- JupyterLab

## Reproducibility

The notebook was verified to execute from top to bottom with the repository structure shown above and the included CSV inputs.

Because the analysis is scenario-based, results depend on the supplied payoff scenarios, their probabilities, the selected portfolio holdings, and the Lasso regularization choice.

## Limitations

- The project does not generate or independently validate the input payoff scenarios.
- Scenario results should not be interpreted as guaranteed future outcomes.
- The sparse Lasso representation is an explanatory attribution/compression model, not a predictive return model.
- Euler attribution depends on the chosen factor representation and the joint dependence structure of the factors.
- The largest supplied scenario loss is not a theoretical maximum possible loss.

## Acknowledgment

The project structure and quantitative risk-management workflow are informed by concepts from the Advanced Risk and Portfolio Management (ARPM) framework. This repository is an independent educational implementation and is not affiliated with ARPM.

