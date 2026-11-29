# timesfm_vol · Vol Forecast · TimesFM

**Job:** size the trade by tomorrow's expected volatility. TimesFM does not pick direction here; it only sets size.

## Setup (first run only)
Install TimesFM from [google-research/timesfm](https://github.com/google-research/timesfm) following that repo's README. Write a small script `tools/vol_forecast.py` that:

1. Loads daily closes for the symbol, at least 2 years.
2. Computes daily realized volatility (absolute log return, or a 4h-based daily estimate).
3. Feeds the last 512 days of that series to TimesFM and forecasts the next day.
4. Computes the 1-year median of realized volatility.
5. Prints: vol tomorrow, vol today, 1-year median, size multiplier.

## Size rule
```
size = min(1.00, median_1y / vol_tomorrow)
```
Example: forecast 2.48% against a 1.79% median gives x0.72.

## Hand-off (max 6 lines)
```
vol tomorrow: x.xx%   vol today: x.xx%   1y median: x.xx%
size: x0.xx · SIM
note: above | below the 1-year median
```

Before you trust it, run the script once over the last 365 days and report two numbers: how often the forecast got the direction of price right, and how much it cut the volatility error against a naive "tomorrow = today" guess. Put both in the report. If the vol error is not lower, say so and use size x1.00.
