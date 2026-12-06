# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-06 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (72.2%) is 15.1% HIGHER than DEGRADED (57.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (5.4%) is 2.9× the overall rate (1.8%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (9.7%) is 2.6× the overall rate (3.7%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   93 |   12.7 | 19.4% | 0.507 | 0.3 |       91 | 72.2% |  34.2% | 1.7× | 9.4% |   0.4176 |
|       OK |   50 |   36.3 | 10.0% | 0.432 | 0.1 |       49 | 40.0% |  28.6% | 2.8× | 7.1% |   0.1429 |
| DEGRADED |  129 |  117.8 | 5.4% | 0.372 | 0.1 |      128 | 57.1% |  16.0% | 2.9× | 2.9% |   0.1953 |
|      ALL |  272 |   66.9 | 11.0% | 0.429 | 0.1 |      268 | 63.3% |  27.1% | 2.4× | 5.6% |   0.2612 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   93 |   12.7 | 5.4% | 0.491 | 0.1 |       91 | 60.0% |  23.1% | 4.2× | 2.6% |   0.1429 |
|       OK |   50 |   36.3 | 0.0% | 0.383 | 0.0 |       49 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  129 |  117.8 | 0.0% | 0.328 | 0.0 |      128 |    - |   0.0% |    - | 0.0% |   0.0391 |
|      ALL |  272 |   66.9 | 1.8% | 0.394 | 0.0 |      268 | 60.0% |  16.7% | 8.9× | 0.8% |   0.0672 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   93 |   12.7 | 9.7% | 0.588 | 0.1 |       91 | 11.1% |  20.0% | 2.0× | 9.3% |   0.0549 |
|       OK |   50 |   36.3 | 2.0% | 0.537 | 0.0 |       49 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  129 |  117.8 | 0.0% | 0.514 | 0.0 |      128 |    - |   0.0% |    - | 0.0% |   0.0078 |
|      ALL |  272 |   66.9 | 3.7% | 0.544 | 0.0 |      268 | 10.0% |  16.7% | 4.5× | 3.4% |   0.0224 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   11.6 | 25.0% | 0.548 | 0.2 |       10 | 33.3% |  50.0% | 1.7× | 25.0% |   0.2000 |
|       OK |    8 |   32.4 | 25.0% | 0.502 | 0.2 |        7 | 50.0% |  50.0% | 1.8× | 20.0% |   0.2857 |
| DEGRADED |   11 |   88.3 | 9.1% | 0.240 | 0.1 |       10 | 100.0% |  50.0% | 5.0× | 0.0% |   0.2000 |
|      ALL |   31 |   44.2 | 19.4% | 0.427 | 0.2 |       27 | 50.0% |  50.0% | 2.2× | 14.3% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   11.6 | 0.0% | 0.518 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.4 | 0.0% | 0.515 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   11 |   88.3 | 0.0% | 0.201 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   44.2 | 0.0% | 0.405 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   11.6 | 0.0% | 0.529 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.4 | 0.0% | 0.544 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   11 |   88.3 | 0.0% | 0.486 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   44.2 | 0.0% | 0.518 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available