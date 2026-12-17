# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-17 UTC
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
| DEGRADED |  135 |  116.3 | 5.2% | 0.367 | 0.1 |      131 | 57.1% |  16.0% | 3.0× | 2.8% |   0.1908 |
|      ALL |  283 |   66.4 | 10.9% | 0.425 | 0.1 |      279 | 61.3% |  27.1% | 2.4× | 5.7% |   0.2509 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 5.3% | 0.491 | 0.1 |       95 | 60.0% |  23.1% | 4.4× | 2.4% |   0.1368 |
|       OK |   53 |   35.9 | 0.0% | 0.374 | 0.0 |       53 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  135 |  116.3 | 0.0% | 0.321 | 0.0 |      131 |    - |   0.0% |    - | 0.0% |   0.0382 |
|      ALL |  283 |   66.4 | 1.8% | 0.388 | 0.0 |      279 | 60.0% |  16.7% | 9.3× | 0.8% |   0.0645 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 9.5% | 0.587 | 0.1 |       95 | 11.1% |  20.0% | 2.1× | 8.9% |   0.0526 |
|       OK |   53 |   35.9 | 1.9% | 0.530 | 0.0 |       53 | 0.0% |      - |    - | 1.9% |   0.0000 |
| DEGRADED |  135 |  116.3 | 0.0% | 0.507 | 0.0 |      131 |    - |   0.0% |    - | 0.0% |   0.0076 |
|      ALL |  283 |   66.4 | 3.5% | 0.538 | 0.0 |      279 | 10.0% |  16.7% | 4.7× | 3.3% |   0.0215 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.8 | 11.1% | 0.424 | 0.1 |        9 | 0.0% |   0.0% |    - | 12.5% |   0.1111 |
|       OK |    7 |   30.6 | 0.0% | 0.332 | 0.0 |        7 |    - |   0.0% |    - | 0.0% |   0.1429 |
| DEGRADED |   15 |   90.4 | 0.0% | 0.205 | 0.0 |       11 |    - |   0.0% |    - | 0.0% |   0.0909 |
|      ALL |   31 |   54.1 | 3.2% | 0.297 | 0.0 |       27 | 0.0% |   0.0% |    - | 4.2% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.8 | 0.0% | 0.354 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   30.6 | 0.0% | 0.296 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   15 |   90.4 | 0.0% | 0.148 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   54.1 | 0.0% | 0.241 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.8 | 0.0% | 0.491 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   30.6 | 0.0% | 0.468 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   15 |   90.4 | 0.0% | 0.423 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   54.1 | 0.0% | 0.453 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available