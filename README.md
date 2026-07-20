# TV_momentum — Match Momentum Oscillator (MMO)

A TradingView (Pine Script v5) momentum oscillator inspired by the FIFA World Cup
**"Match Momentum"** graphic. Instead of two football teams, it tracks the market's
two teams — **BUYERS vs SELLERS** — around a zero line:

- **Above zero** → buy-side dominance (bulls attacking)
- **Below zero** → sell-side dominance (bears attacking)
- **Bar height + color gradient** → the *extent / intensity* of that dominance
- **Regime wave** → who owns the current phase of the "match"

## Momentum engine

Each bar is scored by fusing three forces, then ATR/volume-normalized so the scale is
comparable across any symbol or timeframe:

1. **Order-flow balance** — `(2·close − high − low) / range × volume`
   (who won possession of the bar, volume-weighted)
2. **Volatility expansion** — `range / ATR`
   (decisive, high-range surges count more)
3. **VWAP regime bias** — `(close − VWAP) / ATR`
   (how deep price is trading in buyer/seller territory)

```
rawMomo = (netFlow / avgVolume) × (range / ATR) + vwapWeight × (close − VWAP)/ATR
```

The raw score is split into a fast EMA (histogram oscillator) and a slow EMA (regime wave).

## Versions

- **`MatchMomentumOscillator.pine`** — v1, the core oscillator (this directory).
- **`v2/`** — enhanced build: RSI/CVD-style divergence detector, higher-timeframe
  confirmation, and a backtestable strategy version. See [`v2/README.md`](v2/README.md).

## Usage

1. Open TradingView → **Pine Editor**.
2. Paste the contents of the desired `.pine` file.
3. Click **Add to chart** (it opens in a separate pane).
4. Tune inputs (smoothing lengths, VWAP weight, thresholds) in the indicator settings.

> **Note:** The indicator uses real volume and `ta.vwap`, so it is best suited to
> instruments with reliable volume (stocks, futures, crypto).
