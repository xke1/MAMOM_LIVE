# Multi-Asset Momentum (MAMOM)

A cross-asset strategy for **live trading**, combining momentum, trend, and risk management.  
This version is **Live-ready**: syntax adjusted to avoid common issues that only appear in live trading (e.g. `WeekDay`, `RollingWindow.Add`, parameter casting).

## Core Logic
- **Entry**  
  - EMA(12) > EMA(26)  
  - RSI(14) between 50–80  
  - MACD histogram > 0  
  - → Allocate 5% per asset  

- **Exit**  
  - Fixed ATR(14) stop-loss (entry − 2×ATR)  
  - Trailing stop-loss (price − 1.5×ATR)  
  - Max holding period = 10 days  

## Features
- Works across equities, crypto, and FX  
- Built-in stop-loss & position control  
- Clean Live-ready syntax (backtest & live results match)  

## Disclaimer
For **Record use only**. Not financial advice.
