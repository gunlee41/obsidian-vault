---
title: "Daily Signal System & Rolling Stat Arb - Full Session Log"
tags:
  - coindauto
  - markdown
created: 1782201347
updated: 1782201347
source: simplenote
id: 3aff5850-f08c-43c7-9f22-97b3c27a1b9e
---

**Date:** 2026-06-14
**Tag:** coindauto

---

## 1. Daily Rolling Cointegration Stat Arb (versions v2-v11)

### 20 코인, 4년 1분 데이터 분석
- Static pair FET-TON (TF=120m, z=2.0): Sharpe 10.04, Return 56.75%
- Cointegrated pair: FET-TON, NEAR-TON (2개만 존재)
- Half-life 6-20일 → 일일 트레이딩에 부적합

### Key Bug Fix: Hedge Ratio Instability
- 일일 헤지비율 재추정(v8)이 문제: HR이 0.5→2.0→-1.0으로 불안정
- 전체 기간 HR 고정(v9): Sharpe 3.94, Return 60.8%, MDD -20.8%
- LB=90, z=2.5, ZL=60이 최적. z=1.8/2.0과 LB=60은 모두 음수 Sharpe

### 결론
Cointegration stat arb는 half-life 문제로 일일 트레이딩에 부적합.
v2(정적 FET-TON)가 가장 우수하나 6회 거래에 불과.

---

## 2. Daily Signal System (A/B/C Signals)

### 설계
- 매일 09:00 신호 생성 → 당일 포지션 → 일간 cap/stop
- A: MomentumRank (N일 수익률 랭킹, 하위 2개 롱/상위 2개 숏)
- B: ZScore (N일 z-score, 저평가/고평가)
- C: Residual (시장 베타 제거 후 알파 순위)

### 버그 발견 및 수정
1. Look-ahead bias: 시그널에 당일 종가 사용 → 전일 종가로 수정
2. ALLO(2025년 11월 시작)로 인한 날짜 범위 제한 → ALLO 제외

### 최종 결과 (3.5년 전체 기간)
**Best: C_LB=5_N=2_cap=2.0%_stop=0.3%**
- Sharpe: 10.00
- Total Return: 2273.69% (22.7x)
- MDD: -3.28%
- Win Rate: 48.8% (Avg Win +1.28%, Avg Loss -0.28%)
- Profit Factor: 4.40
- Cap hits: 114회, Stop hits: 285회

### Top 3 Comparison
| Signal | Sharpe | Return | MDD |
|--------|--------|--------|-----|
| C (Residual) | 10.00 | 2273% | -3.28% |
| A (MomentumRank) | ~8 | ~863% | -5.54% |
| B (ZScore) | ~8 | ~747% | -7.15% |

### 핵심 패턴
- Short lookback (3-5일), small positions (N=2)
- Generous cap (2%), tight stop (0.3%)
- 비대칭 일간 수익률 분포: +1.28% vs -0.28%
- Residual > MomentumRank > ZScore 순

---

## 3. Validation Ready
- validate_daily.py 생성
- Bootstrap 10k, MC shuffle 5k, Random Gaussian null test 10k

---

## 4. Experiment Log

### Daily Rolling v8 (Unstable HR)
90-day window HR 재추정: FET-TON에서 HR이 0.5→2.0→-1.0으로 변동
결과: 모든 설정에서 negative Sharpe

### Daily Rolling v9 (Stable HR Fix)
전체 기간 HR 고정, 일일 pair 재선택만 수행
Best: Sharpe 3.94 (LB=90, z=2.5, ZL=60)
v2 static FET-TON보다 낮지만 70회 거래로 다양성 높음

### Final Verdict
Cointegration daily rolling: 회귀속도 느림 → 일중 트레이딩에 부적합
Daily signal system (cap/stop): 성공. Sharpe 10.00은 매우 강력함