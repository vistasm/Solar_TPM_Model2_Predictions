# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-11-30 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (72.2%) is 15.1% HIGHER than DEGRADED (57.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (5.5%) is 2.9× the overall rate (1.9%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (9.9%) is 2.6× the overall rate (3.8%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.8 | 19.8% | 0.511 | 0.3 |       89 | 72.2% |  34.2% | 1.7× | 9.8% |   0.4270 |
|       OK |   49 |   36.5 | 10.2% | 0.429 | 0.1 |       48 | 40.0% |  28.6% | 2.7× | 7.3% |   0.1458 |
| DEGRADED |  126 |  118.7 | 5.6% | 0.376 | 0.1 |      125 | 57.1% |  16.7% | 3.0× | 3.0% |   0.1920 |
|      ALL |  266 |   67.3 | 11.3% | 0.432 | 0.1 |      262 | 63.3% |  27.5% | 2.4× | 5.7% |   0.2634 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.8 | 5.5% | 0.497 | 0.1 |       89 | 60.0% |  23.1% | 4.1× | 2.6% |   0.1461 |
|       OK |   49 |   36.5 | 0.0% | 0.377 | 0.0 |       48 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  126 |  118.7 | 0.0% | 0.332 | 0.0 |      125 |    - |   0.0% |    - | 0.0% |   0.0400 |
|      ALL |  266 |   67.3 | 1.9% | 0.397 | 0.0 |      262 | 60.0% |  16.7% | 8.7× | 0.8% |   0.0687 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.8 | 9.9% | 0.593 | 0.1 |       89 | 11.1% |  20.0% | 2.0× | 9.5% |   0.0562 |
|       OK |   49 |   36.5 | 2.0% | 0.538 | 0.0 |       48 | 0.0% |      - |    - | 2.1% |   0.0000 |
| DEGRADED |  126 |  118.7 | 0.0% | 0.517 | 0.0 |      125 |    - |   0.0% |    - | 0.0% |   0.0080 |
|      ALL |  266 |   67.3 | 3.8% | 0.547 | 0.0 |      262 | 10.0% |  16.7% | 4.4× | 3.5% |   0.0229 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.8 | 30.0% | 0.596 | 0.3 |        8 | 33.3% |  50.0% | 1.3× | 33.3% |   0.2500 |
|       OK |    7 |   33.6 | 28.6% | 0.489 | 0.3 |        6 | 50.0% |  50.0% | 1.5× | 25.0% |   0.3333 |
| DEGRADED |   14 |  123.9 | 7.1% | 0.267 | 0.1 |       13 | 100.0% |  50.0% | 6.5× | 0.0% |   0.1538 |
|      ALL |   31 |   67.3 | 19.4% | 0.423 | 0.2 |       27 | 50.0% |  50.0% | 2.2× | 14.3% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.8 | 0.0% | 0.575 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   33.6 | 0.0% | 0.491 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   14 |  123.9 | 0.0% | 0.214 | 0.0 |       13 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   67.3 | 0.0% | 0.393 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.8 | 0.0% | 0.556 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   33.6 | 0.0% | 0.556 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   14 |  123.9 | 0.0% | 0.514 | 0.0 |       13 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   67.3 | 0.0% | 0.537 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available