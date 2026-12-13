# Brownian_motion Plan:
## Quant Foundations
A small learning project for building intuition about probability distributions and Brownian motion through simulation. It is *not* a pricing model, a trading strategy or a forecasting tool.

## What is simulated:
notebooks/distributions_brownian_motion.ipynb
- Normal(0,1), Uniform (0,1), Exponential(rate 1): 10,000 draws each. For each one: a density-normalised histogram with theoretical pdf (written in NumPy) on top, sample vs theoretical mean and variance, and a pandas summary table.
- Standard Brownian motion on [0,1]: 5 paths with 500 steps, built from increments $sqrt(dt)*Z$ with $W(0) = 0$. A check over 10,000 paths confirms that $Var(W(t)) ≈ t$.

All randomness uses $np.random.default_rng(42)$, so results can be reproduced. Every step comes with Markdown explaining both the code and the maths.

## How to run:
pip install -r requirements.txt
jupyter notebook notebooks/distributions_brownian_motion.ipynb

Tools: Python 3, NumPy, pandas, Matplotlib

## Limitations:
- Brownian motion here is standard (no drift, unit variance rate). No asset prices, returns or option values are modelled, and nothing is calibrated to mark data.
- Simulated paths are random draws from an idealised model, not predictions. Real returns show fat tails, volatility clustering and jumps, which are not captured here.
