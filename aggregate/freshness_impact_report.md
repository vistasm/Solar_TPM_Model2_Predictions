# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-03 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (72.2%) is 15.1% HIGHER than DEGRADED (57.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (5.4%) is 2.9× the overall rate (1.9%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (9.8%) is 2.6× the overall rate (3.7%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.8 | 19.6% | 0.509 | 0.3 |       91 | 72.2% |  34.2% | 1.7× | 9.4% |   0.4176 |
|       OK |   49 |   36.5 | 10.2% | 0.429 | 0.1 |       49 | 40.0% |  28.6% | 2.8× | 7.1% |   0.1429 |
| DEGRADED |  128 |  118.3 | 5.5% | 0.373 | 0.1 |      125 | 57.1% |  16.7% | 3.0× | 3.0% |   0.1920 |
|      ALL |  269 |   67.3 | 11.2% | 0.430 | 0.1 |      265 | 63.3% |  27.5% | 2.4× | 5.6% |   0.2604 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.8 | 5.4% | 0.494 | 0.1 |       91 | 60.0% |  23.1% | 4.2× | 2.6% |   0.1429 |
|       OK |   49 |   36.5 | 0.0% | 0.377 | 0.0 |       49 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  128 |  118.3 | 0.0% | 0.329 | 0.0 |      125 |    - |   0.0% |    - | 0.0% |   0.0400 |
|      ALL |  269 |   67.3 | 1.9% | 0.394 | 0.0 |      265 | 60.0% |  16.7% | 8.8× | 0.8% |   0.0679 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.8 | 9.8% | 0.590 | 0.1 |       91 | 11.1% |  20.0% | 2.0× | 9.3% |   0.0549 |
|       OK |   49 |   36.5 | 2.0% | 0.538 | 0.0 |       49 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  128 |  118.3 | 0.0% | 0.515 | 0.0 |      125 |    - |   0.0% |    - | 0.0% |   0.0080 |
|      ALL |  269 |   67.3 | 3.7% | 0.545 | 0.0 |      265 | 10.0% |  16.7% | 4.4× | 3.5% |   0.0226 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.0 | 27.3% | 0.570 | 0.3 |       10 | 33.3% |  50.0% | 1.7× | 25.0% |   0.2000 |
|       OK |    7 |   33.6 | 28.6% | 0.489 | 0.3 |        7 | 50.0% |  50.0% | 1.8× | 20.0% |   0.2857 |
| DEGRADED |   13 |  117.8 | 7.7% | 0.282 | 0.1 |       10 | 100.0% |  50.0% | 5.0× | 0.0% |   0.2000 |
|      ALL |   31 |   61.3 | 19.4% | 0.431 | 0.2 |       27 | 50.0% |  50.0% | 2.2× | 14.3% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.0 | 0.0% | 0.545 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   33.6 | 0.0% | 0.491 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |  117.8 | 0.0% | 0.238 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   61.3 | 0.0% | 0.404 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.0 | 0.0% | 0.540 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   33.6 | 0.0% | 0.556 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |  117.8 | 0.0% | 0.501 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   61.3 | 0.0% | 0.527 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available