# GEM AI Analyst Report — 2026-12-24

**Data as of:** 2026-11-30

## 1. Current Economic Regime
- **Regime:** Inflation Shock
- **Confidence:** 56.8/100
- **Full probability distribution:** Inflation Shock 37.72%, Disinflation Normal 30.91%, Growth Risk-On 22.32%, Crisis 9.05%
- **Historical risk level of this regime:** 50.7/100 (avg volatility 8.04%/mo, 53.1% of months negative across tracked assets, sample confidence: medium)

## 2. Regime Transition Forecast (forward-looking risk)
- **1m:** Inflation Shock 92.7%, Growth Risk-On 5.5%, Crisis 1.8%, Disinflation Normal 0.0%
- **3m:** Inflation Shock 80.3%, Growth Risk-On 14.9%, Crisis 4.6%, Disinflation Normal 0.1%
- **6m:** Inflation Shock 65.9%, Growth Risk-On 26.2%, Crisis 7.3%, Disinflation Normal 0.5%
- **12m:** Inflation Shock 47.9%, Growth Risk-On 41.3%, Crisis 9.4%, Disinflation Normal 1.4%

## 3. Asset Recommendations
*(blend of current-regime history + 3m forward transition-weighted return, risk-adjusted for volatility)*

| Asset | Call | Current-regime mean/mo | Forward blend | Volatility | Score |
|---|---|---|---|---|---|
| BTC | **AVOID** | -2.14% | -0.82% | 19.99% | -4.48 |
| QQQ | **HOLD** | 0.38% | 0.88% | 6.65% | -0.37 |
| SPY | **HOLD** | 0.61% | 0.84% | 5.31% | -0.07 |
| GLD | **REDUCE** | -0.32% | 0.25% | 4.0% | -0.64 |
| TLT | **REDUCE** | -0.87% | -0.54% | 4.25% | -1.34 |

## 4. BTC Multi-Horizon Scenario Ranges
*(Monte Carlo bootstrap over historical regime-conditional returns — a scenario range, not a prediction)*

| Horizon | p5 (bad case) | p25 | p50 (median) | p75 | p95 (good case) | P(positive) |
|---|---|---|---|---|---|---|
| 1m | -35.4% | -16.2% | -6.1% | 12.2% | 39.8% | 38.2% |
| 2m | -42.1% | -22.8% | -8.0% | 12.8% | 47.7% | 39.2% |
| 3m | -49.2% | -29.2% | -10.2% | 13.6% | 58.2% | 37.9% |
| 6m | -63.3% | -40.3% | -17.2% | 16.5% | 88.0% | 35.2% |
| 12m | -77.9% | -54.2% | -23.0% | 27.8% | 164.1% | 36.3% |
| 2y | -87.5% | -64.9% | -25.4% | 58.1% | 357.6% | 39.4% |
| 3y | -91.9% | -69.2% | -21.4% | 96.8% | 682.8% | 43.2% |
| 4y | -94.0% | -70.4% | -18.0% | 147.2% | 1064.8% | 45.0% |

## 4b. Other Tracked Assets — 12-Month and 4-Year Scenario Ranges
*(Same Monte Carlo methodology as BTC above, applied per-asset — closes the "multi-horizon forecasting is BTC-only" gap using the same engine, not a new one)*

| Asset | 12m p5 | 12m p50 | 12m p95 | 4y p5 | 4y p50 | 4y p95 |
|---|---|---|---|---|---|---|
| QQQ | -25.7% | 10.1% | 69.3% | -16.6% | 86.1% | 419.4% |
| SPY | -19.0% | 9.8% | 49.3% | -10.1% | 62.3% | 214.9% |
| GLD | -21.0% | 2.4% | 45.6% | -23.9% | 62.4% | 273.2% |
| TLT | -27.2% | -5.6% | 21.3% | -43.6% | -0.1% | 66.9% |

## 5. Active Warnings
- **[HIGH]** BTC: AVOID (risk-adjusted score -4.48)
- **[MEDIUM]** GLD: REDUCE (risk-adjusted score -0.64)
- **[MEDIUM]** TLT: REDUCE (risk-adjusted score -1.34)

## 6. Indonesia Macro Layer
- Inflation: nan% YoY (contained)
- BI rate proxy: 5.2% (cutting)
- USD/IDR: 17865.0 (weakening over 3m)
- Trade balance: widening surplus
  - ⚠️ bi_rate is an interbank-rate proxy, not the official BI 7-Day Reverse Repo Rate
  - ⚠️ usdidr is quarterly data forward-filled to monthly — not a real monthly read
  - ⚠️ This is a rule-based directional read, not a validated regime classification like the global engine — a permanent design decision, not a gap (see module docstring)

---
*Generated automatically. Every number above traces back to a specific engine — see the corresponding module for methodology and caveats. This is a decision-support tool, not financial advice.*