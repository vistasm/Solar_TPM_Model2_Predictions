# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-27 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (68.4%) is 11.3% HIGHER than DEGRADED (57.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (5.3%) is 3.1× the overall rate (1.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (9.5%) is 2.7× the overall rate (3.5%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 20.0% | 0.507 | 0.3 |       95 | 68.4% |  34.2% | 1.7× | 10.5% |   0.4000 |
|       OK |   53 |   35.9 | 9.4% | 0.424 | 0.1 |       53 | 40.0% |  28.6% | 3.0× | 6.5% |   0.1321 |
| DEGRADED |  142 |  123.3 | 4.9% | 0.362 | 0.1 |      139 | 57.1% |  16.0% | 3.2× | 2.6% |   0.1799 |
|      ALL |  290 |   71.1 | 10.7% | 0.421 | 0.1 |      287 | 61.3% |  27.1% | 2.5× | 5.5% |   0.2439 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 5.3% | 0.491 | 0.1 |       95 | 60.0% |  23.1% | 4.4× | 2.4% |   0.1368 |
|       OK |   53 |   35.9 | 0.0% | 0.374 | 0.0 |       53 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  142 |  123.3 | 0.0% | 0.313 | 0.0 |      139 |    - |   0.0% |    - | 0.0% |   0.0360 |
|      ALL |  290 |   71.1 | 1.7% | 0.383 | 0.0 |      287 | 60.0% |  16.7% | 9.6× | 0.7% |   0.0627 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 9.5% | 0.587 | 0.1 |       95 | 11.1% |  20.0% | 2.1× | 8.9% |   0.0526 |
|       OK |   53 |   35.9 | 1.9% | 0.530 | 0.0 |       53 | 0.0% |      - |    - | 1.9% |   0.0000 |
| DEGRADED |  142 |  123.3 | 0.0% | 0.499 | 0.0 |      139 |    - |   0.0% |    - | 0.0% |   0.0072 |
|      ALL |  290 |   71.1 | 3.5% | 0.534 | 0.0 |      287 | 10.0% |  16.7% | 4.8× | 3.2% |   0.0209 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   11.5 | 16.7% | 0.364 | 0.2 |        6 | 0.0% |      - |    - | 16.7% |   0.0000 |
|       OK |    5 |   29.8 | 0.0% | 0.338 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |  153.5 | 0.0% | 0.252 | 0.0 |       14 |    - |   0.0% |    - | 0.0% |   0.0714 |
|      ALL |   28 |  101.0 | 3.6% | 0.291 | 0.0 |       25 | 0.0% |   0.0% |    - | 4.2% |   0.0400 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   11.5 | 0.0% | 0.310 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    5 |   29.8 | 0.0% | 0.310 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |  153.5 | 0.0% | 0.172 | 0.0 |       14 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  101.0 | 0.0% | 0.226 | 0.0 |       25 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   11.5 | 0.0% | 0.475 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    5 |   29.8 | 0.0% | 0.444 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |  153.5 | 0.0% | 0.370 | 0.0 |       14 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  101.0 | 0.0% | 0.406 | 0.0 |       25 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available