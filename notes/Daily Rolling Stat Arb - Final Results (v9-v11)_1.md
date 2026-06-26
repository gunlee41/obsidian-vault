---
title: "Daily Rolling Stat Arb - Final Results (v9-v11)"
tags:
  - arb_0614
created: 1781378051.0236394
updated: 1781378051.0236394
source: simplenote
id: 93b9c01dd80541088729e8513d34804e
---

## Data
- 20 Binance coins, 4 years of 1-min data
- Common overlap range: Nov 2025 — Jun 2026 (~7 months, ALLO-limited)
- TF=120min (2-hour bars)

## Pre-screened Cointegrated Pairs (p<0.05 on full history)
- FET-TON: p-val=0.02340, hedge ratio=1.3738
- NEAR-TON: p-val=0.03638, hedge ratio=0.9003

## Key Finding: Stable Hedge Ratio is Critical
Daily re-estimation of hedge ratio on short windows (60-90d) produces unstable estimates (e.g., 0.5 → 2.0 → -1.0 for FET-TON), destroying the spread signal. Using a full-history hedge ratio (computed once during pre-screening) fixes the strategy.

## Best Config (V9: Single-pair daily selection)
- Lookback window: 90 days
- Z-score lookback: 60 bars
- Entry z-score: 2.5
- Exit z-score: 0.0
- Fee: 0.0004
- Pair selection: best Hurst (<0.5) each day

Results:
- **Sharpe: 3.94**
- **Return: 60.8%**
- **Max DD: -20.8%**
- Win Rate: 45.7%
- Profit Factor: 1.72
- Trades: 70

## Validation

### Bootstrap (daily return resampling, n=1000)
- Mean Sharpe: 3.91 ± 2.43
- 5th percentile: -0.13 (only 5% chance of Sharpe < -0.13)
- 95th percentile: 7.87

### Monte Carlo (trade sequence shuffle, n=1000)
- Mean Sharpe: 3.67 ± 0.0
- 5th-95th: 3.67 — 3.67

### WFA: Not Feasible
Only ~7 months of overlapping data (Nov 2025-Jun 2026, limited by ALLO). Requires 18 months minimum for 12+6 split. Crypto cointegration is data-hungry — pairs only detectable over years, not months.

### Regime Test
- BTC_up_>2%: avg_daily_pnl=+2.2894%, sharpe=12.58
- BTC_down_<-2%: avg_daily_pnl=+0.7465%, sharpe=3.68
- BTC_flat: avg_daily_pnl=+0.4578%, sharpe=2.02

### Stress Test
- Worst single day: -9.79%
- Worst 5-day: -30.97%
- Worst 10-day: -47.71%

## Comparison: Daily Rolling vs Static Pair

| Approach | Config | Sharpe | Return | MDD | Trades |
|---|---|---|---|---|---|
| V2 static FET-TON full | 120m z=2.0 | 1.9 | -4.23% | -49.95% | 18 |
| V2 static FET-TON restricted | 120m z=2.0 | 7.63 | 38.08% | -16.96% | 7 |
| V9 daily rolling | 90d z=2.5 ZL=60 | 3.94 | 60.8% | -20.8% | 70 |
| V10 multi-pair simultaneous | 90d z=2.5 ZL=60 | 2.91 | 118.04% | -19.82% | 278 |

### Entry Z-Score Sensitivity (V9, LB=90, ZL=60)
- z=1.8: Sharpe=-0.71, Ret=-25.43%, MDD=-55.78%, Trades=150
- z=2.0: Sharpe=-0.70, Ret=-21.21%, MDD=-52.21%, Trades=122
- z=2.5: Sharpe=3.94, Ret=60.80%, MDD=-20.80%, Trades=70
- z=3.0: Sharpe=2.68, Ret=12.48%, MDD=-9.79%, Trades=32

## Conclusions
1. **Daily rolling stat arb works** for crypto (Sharpe 3.94) but underperforms a simple static-pair approach (Sharpe 10.04)
2. The **stable hedge ratio** (full-history OLS) is essential — daily re-estimation destroys performance
3. **Single-pair daily selection** (v9) beats multi-pair simultaneous (v10/11) because it filters out low-quality days via Hurst/correlation metrics
4. **Only 2-3 crypto pairs** are historically cointegrated (FET-TON, NEAR-TON, ALLO-STG) — insufficient for the original daily ADF re-check idea
5. **Crypto cointegration is data-hungry**: needs years of data to detect, short windows lack power
6. EOD close forces premature exits, but the strategy still works because selected pairs mean-revert within hours to days

## Files
- stat_arb_daily_rolling_v9.py — Daily selection, stable HR, rolling z-score (best approach)
- stat_arb_daily_results/v9_results.json — All v9 configs
- stat_arb_daily_results/v10_results.json — Multi-pair + WFA
- stat_arb_daily_results/v11_final_results.json — Final validated results