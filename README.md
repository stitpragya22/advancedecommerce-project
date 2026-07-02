# Beginner Crypto SMC Pine Script

A single, beginner-friendly TradingView Pine Script for BTC/ETH crypto futures that combines market structure, FVGs, order blocks, liquidity, premium/discount zones, multi-timeframe confirmation, entries, exits, risk/reward, position sizing, win-probability scoring, and alerts.

The implementation is inspired by the public Quant Edge Indicators directory structure, especially its FVG and MSS/CHoCH/BOS examples, but this repo keeps everything in one no-import, low-clutter script for easier use.

## Files

- `pine/BeginnerCryptoSMC.pine` — all-in-one TradingView indicator.

## How to use

1. Open TradingView.
2. Go to **Pine Editor**.
3. Paste the contents of `pine/BeginnerCryptoSMC.pine`.
4. Click **Add to chart**.
5. Recommended beginner flow:
   - Set chart to **5m or 15m**.
   - Keep HTF trend at **4H**.
   - Keep structure timeframe at **15m**.
   - Trade only when the dashboard says a full long/short setup is ready.

## Signal logic

A BUY is only printed when these filters align:

1. Higher timeframe trend is bullish.
2. Structure timeframe confirms bullish BOS/MSS.
3. Price is in discount or near a bullish zone.
4. Bullish order block exists.
5. Bullish FVG exists.
6. Sell-side liquidity sweep occurs.
7. Current candle confirms bullish momentum.

SELL uses the mirrored bearish conditions. This helps avoid random buy/sell labels.

## Risk tools

The script plots:

- Stop loss
- TP1
- TP2
- TP3
- Risk/reward multiples
- Estimated position size from account equity and risk percent
- Setup probability score based on confluence

> Educational use only. This is not financial advice. Backtest and forward-test before using with real funds.
