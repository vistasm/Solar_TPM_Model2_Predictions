# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-12 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (72.2%) is 15.1% HIGHER than DEGRADED (57.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (5.3%) is 2.9× the overall rate (1.8%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (9.5%) is 2.6× the overall rate (3.6%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 20.0% | 0.507 | 0.3 |       94 | 72.2% |  34.2% | 1.8× | 8.9% |   0.4043 |
|       OK |   52 |   36.1 | 9.6% | 0.425 | 0.1 |       51 | 40.0% |  28.6% | 2.9× | 6.8% |   0.1373 |
| DEGRADED |  131 |  117.1 | 5.3% | 0.370 | 0.1 |      129 | 57.1% |  16.0% | 3.0× | 2.9% |   0.1938 |
|      ALL |  278 |   66.2 | 11.2% | 0.427 | 0.1 |      274 | 63.3% |  27.1% | 2.5× | 5.4% |   0.2555 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 5.3% | 0.491 | 0.1 |       94 | 60.0% |  23.1% | 4.3× | 2.5% |   0.1383 |
|       OK |   52 |   36.1 | 0.0% | 0.377 | 0.0 |       51 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  131 |  117.1 | 0.0% | 0.326 | 0.0 |      129 |    - |   0.0% |    - | 0.0% |   0.0388 |
|      ALL |  278 |   66.2 | 1.8% | 0.392 | 0.0 |      274 | 60.0% |  16.7% | 9.1× | 0.8% |   0.0657 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.6 | 9.5% | 0.587 | 0.1 |       94 | 11.1% |  20.0% | 2.1× | 9.0% |   0.0532 |
|       OK |   52 |   36.1 | 1.9% | 0.531 | 0.0 |       51 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  131 |  117.1 | 0.0% | 0.512 | 0.0 |      129 |    - |   0.0% |    - | 0.0% |   0.0078 |
|      ALL |  278 |   66.2 | 3.6% | 0.541 | 0.0 |      274 | 10.0% |  16.7% | 4.6× | 3.4% |   0.0219 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.2 | 9.1% | 0.455 | 0.1 |       10 |    - |   0.0% |    - | 0.0% |   0.1000 |
|       OK |    8 |   31.2 | 0.0% | 0.348 | 0.0 |        7 |    - |   0.0% |    - | 0.0% |   0.1429 |
| DEGRADED |   12 |   88.0 | 0.0% | 0.190 | 0.0 |       10 |    - |   0.0% |    - | 0.0% |   0.1000 |
|      ALL |   31 |   46.1 | 3.2% | 0.325 | 0.0 |       27 |    - |   0.0% |    - | 0.0% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.2 | 0.0% | 0.403 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   31.2 | 0.0% | 0.344 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   88.0 | 0.0% | 0.146 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   46.1 | 0.0% | 0.288 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.2 | 0.0% | 0.509 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   31.2 | 0.0% | 0.489 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   88.0 | 0.0% | 0.456 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   46.1 | 0.0% | 0.483 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available