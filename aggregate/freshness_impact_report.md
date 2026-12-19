# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-19 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (68.4%) is 11.3% HIGHER than DEGRADED (57.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (5.3%) is 3.0× the overall rate (1.8%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (9.5%) is 2.7× the overall rate (3.5%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 20.0% | 0.507 | 0.3 |       95 | 68.4% |  34.2% | 1.7× | 10.5% |   0.4000 |
|       OK |   53 |   35.9 | 9.4% | 0.424 | 0.1 |       53 | 40.0% |  28.6% | 3.0× | 6.5% |   0.1321 |
| DEGRADED |  137 |  116.9 | 5.1% | 0.365 | 0.1 |      133 | 57.1% |  16.0% | 3.0× | 2.8% |   0.1880 |
|      ALL |  285 |   67.1 | 10.9% | 0.423 | 0.1 |      281 | 61.3% |  27.1% | 2.5× | 5.7% |   0.2491 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 5.3% | 0.491 | 0.1 |       95 | 60.0% |  23.1% | 4.4× | 2.4% |   0.1368 |
|       OK |   53 |   35.9 | 0.0% | 0.374 | 0.0 |       53 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  137 |  116.9 | 0.0% | 0.318 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0376 |
|      ALL |  285 |   67.1 | 1.8% | 0.386 | 0.0 |      281 | 60.0% |  16.7% | 9.4× | 0.8% |   0.0641 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 9.5% | 0.587 | 0.1 |       95 | 11.1% |  20.0% | 2.1× | 8.9% |   0.0526 |
|       OK |   53 |   35.9 | 1.9% | 0.530 | 0.0 |       53 | 0.0% |      - |    - | 1.9% |   0.0000 |
| DEGRADED |  137 |  116.9 | 0.0% | 0.504 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0075 |
|      ALL |  285 |   67.1 | 3.5% | 0.537 | 0.0 |      281 | 10.0% |  16.7% | 4.7× | 3.3% |   0.0214 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    7 |   12.1 | 14.3% | 0.389 | 0.1 |        7 | 0.0% |      - |    - | 14.3% |   0.0000 |
|       OK |    7 |   30.6 | 0.0% | 0.332 | 0.0 |        7 |    - |   0.0% |    - | 0.0% |   0.1429 |
| DEGRADED |   17 |   98.7 | 0.0% | 0.211 | 0.0 |       13 |    - |   0.0% |    - | 0.0% |   0.0769 |
|      ALL |   31 |   63.8 | 3.2% | 0.278 | 0.0 |       27 | 0.0% |   0.0% |    - | 4.0% |   0.0741 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    7 |   12.1 | 0.0% | 0.362 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   30.6 | 0.0% | 0.296 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |   98.7 | 0.0% | 0.145 | 0.0 |       13 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   63.8 | 0.0% | 0.228 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    7 |   12.1 | 0.0% | 0.482 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   30.6 | 0.0% | 0.468 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |   98.7 | 0.0% | 0.411 | 0.0 |       13 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   63.8 | 0.0% | 0.440 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available