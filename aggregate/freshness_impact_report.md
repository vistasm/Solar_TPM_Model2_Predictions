# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-15 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (72.2%) is 15.1% HIGHER than DEGRADED (57.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (5.3%) is 3.0× the overall rate (1.8%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (9.5%) is 2.7× the overall rate (3.6%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 20.0% | 0.507 | 0.3 |       94 | 72.2% |  34.2% | 1.8× | 8.9% |   0.4043 |
|       OK |   53 |   35.9 | 9.4% | 0.424 | 0.1 |       52 | 40.0% |  28.6% | 3.0× | 6.7% |   0.1346 |
| DEGRADED |  133 |  116.3 | 5.3% | 0.368 | 0.1 |      131 | 57.1% |  16.0% | 3.0× | 2.8% |   0.1908 |
|      ALL |  281 |   66.1 | 11.0% | 0.426 | 0.1 |      277 | 63.3% |  27.1% | 2.5× | 5.3% |   0.2527 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 5.3% | 0.491 | 0.1 |       94 | 60.0% |  23.1% | 4.3× | 2.5% |   0.1383 |
|       OK |   53 |   35.9 | 0.0% | 0.374 | 0.0 |       52 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  133 |  116.3 | 0.0% | 0.324 | 0.0 |      131 |    - |   0.0% |    - | 0.0% |   0.0382 |
|      ALL |  281 |   66.1 | 1.8% | 0.390 | 0.0 |      277 | 60.0% |  16.7% | 9.2× | 0.8% |   0.0650 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 9.5% | 0.587 | 0.1 |       94 | 11.1% |  20.0% | 2.1× | 9.0% |   0.0532 |
|       OK |   53 |   35.9 | 1.9% | 0.530 | 0.0 |       52 | 0.0% |      - |    - | 1.9% |   0.0000 |
| DEGRADED |  133 |  116.3 | 0.0% | 0.510 | 0.0 |      131 |    - |   0.0% |    - | 0.0% |   0.0076 |
|      ALL |  281 |   66.1 | 3.6% | 0.540 | 0.0 |      277 | 10.0% |  16.7% | 4.6× | 3.3% |   0.0217 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.5 | 10.0% | 0.441 | 0.1 |        9 |    - |   0.0% |    - | 0.0% |   0.1111 |
|       OK |    8 |   30.8 | 0.0% | 0.331 | 0.0 |        7 |    - |   0.0% |    - | 0.0% |   0.1429 |
| DEGRADED |   13 |   86.9 | 0.0% | 0.195 | 0.0 |       11 |    - |   0.0% |    - | 0.0% |   0.0909 |
|      ALL |   31 |   48.1 | 3.2% | 0.309 | 0.0 |       27 |    - |   0.0% |    - | 0.0% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.5 | 0.0% | 0.374 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   30.8 | 0.0% | 0.305 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |   86.9 | 0.0% | 0.148 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   48.1 | 0.0% | 0.261 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.5 | 0.0% | 0.502 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   30.8 | 0.0% | 0.476 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |   86.9 | 0.0% | 0.442 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   48.1 | 0.0% | 0.470 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available