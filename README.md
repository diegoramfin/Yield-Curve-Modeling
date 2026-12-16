# Yield Curve Modelling

Fit Nelson-Siegel to the latest US Treasury curve, extract level, slope and curvature with PCA, and track the 2s5s10s butterfly as a relative-value signal.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Yield-Curve-Modeling/blob/main/yield_curve_modeling.ipynb)

## Data

Treasury constant-maturity yields, 3 months to 30 years, month-end from FRED, 1993 to 2024 (no 30-year from 2002 to 2006).

## What is inside

- Historical curves at six dates
- A Nelson-Siegel fit to the latest curve
- PCA of the curve
- The 2s5s10s butterfly and its 36-month z-score

## Results from the saved run

Level, slope and curvature explain 92.3%, 7.1% and 0.5% of curve variance. The butterfly is beyond ±2σ in about 10% of months.

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (scikit-learn). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- No trade simulation for the butterfly signal; a duration-neutral backtest would be the next step.
- PCA is on yield levels, which are very persistent; yield changes are the usual choice for risk work.

## License

MIT
