# Automated Intraday Algorithmic Trading

## Overview
This project develops and deploys a fully automated intraday trading strategy for the Indian stock market. It performs data‑driven analysis, executes backtests, and places real‑time orders through Zerodha’s Kite Connect API.

## Project Objective
- Design a rule‑based intraday strategy for NIFTY 200 equities.
- Automate trade execution with minimal latency and robust risk controls.

## Key Features

### Data Analysis
- Pulled 2‑year OHLC data for all NIFTY 200 constituents with **yfinance**.
- Flagged high‑potential buy and short candidates via custom screening rules.

### Strategy Development & Backtesting
- Engineered entry, exit, stop‑loss, and take‑profit logic.
- Ran one‑year historical backtests to tune parameters and maximize risk‑adjusted returns.

### Automation
- Integrated the strategy with **Zerodha Kite Connect API** for live trading.
- Supported After Market Orders (AMO) and market orders for swift execution.

## Result
The final strategy is risk‑optimized and, in simulation, produced consistent positive returns across diverse market conditions.

## Technology Stack
| Purpose | Tool |

| Core language | Python |
| Market data | yfinance |
| Brokerage integration | Zerodha Kite Connect API |
| Analysis & backtesting | pandas, NumPy, Matplotlib |

