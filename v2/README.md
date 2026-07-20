# Match Momentum Oscillator — v2

Version 2 builds on the [v1 core engine](../MatchMomentumOscillator.pine) and adds
divergence detection, higher-timeframe confirmation, and a backtestable strategy.

## Files

| File | Type | Description |
|------|------|-------------|
| `MatchMomentumOscillator_v2.pine` | Indicator | v1 oscillator + divergence detector + MTF confirmation |
| `MatchMomentumStrategy_v2.pine`   | Strategy  | Backtestable long/short strategy on the same engine |

## What's new in v2

### A) Divergence detector (RSI/CVD-style)
Detects divergences between price pivots and the momentum oscillator pivots:

- **Regular Bullish** — price makes a lower low, momentum makes a higher low → possible reversal up.
- **Regular Bearish** — price makes a higher high, momentum makes a lower high → possible reversal down.
- **Hidden Bullish** — price higher low, momentum lower low → trend-continuation up.
- **Hidden Bearish** — price lower high, momentum higher high → trend-continuation down.

Divergences are drawn as lines + labels on the oscillator, with dedicated alerts.
Pivot sensitivity (`Pivot Lookback Left/Right`) and the `Max Bars Between Pivots`
window are configurable.

### B) Multi-timeframe (MTF) confirmation
The same momentum engine is evaluated on a **Higher Timeframe** via `request.security`
(`lookahead_off`, so no repainting of confirmed HTF bars):

- An **HTF bias ribbon** is drawn at the bottom of the pane (green = HTF buyers, red = HTF sellers).
- With **"Only signal when HTF agrees"** enabled, buy takeovers require HTF momentum > 0
  and sell takeovers require HTF momentum < 0 — filtering counter-trend noise.

### C) Backtestable strategy
`MatchMomentumStrategy_v2.pine` turns the signals into orders:

- **Entries:** momentum zero-cross "takeover", optionally requiring HTF agreement and
  chart-TF regime agreement; optional regular-divergence entries for reversals.
- **Exits:** ATR-based stop-loss / take-profit (configurable multiples) plus an optional
  exit on the opposite momentum flip.
- **Controls:** trade direction (long/short/both), session filter, date-range filter,
  percent-of-equity sizing, commission and slippage modeling.

## Usage

1. TradingView → **Pine Editor** → paste the desired `.pine` file → **Add to chart**.
2. For the indicator, set the **Higher Timeframe** above your chart timeframe
   (e.g. chart 5m → HTF 60).
3. For the strategy, open the **Strategy Tester** tab to review performance, then tune
   inputs and forward-test before any live use.

## Notes & disclaimers

- Uses real volume and `ta.vwap`; best on volume-reliable instruments (stocks, futures, crypto).
- `request.security` HTF values update in real time on the forming HTF bar; historical
  (closed) HTF bars do not repaint with `lookahead_off`.
- **For research and education only. Not financial advice.** Backtested results do not
  guarantee future performance.
