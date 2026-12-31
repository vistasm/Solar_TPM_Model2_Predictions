# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-31 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (68.4%) is 11.3% HIGHER than DEGRADED (57.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (5.2%) is 3.1× the overall rate (1.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (9.4%) is 2.8× the overall rate (3.4%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   96 |   12.6 | 19.8% | 0.503 | 0.3 |       95 | 68.4% |  34.2% | 1.7× | 10.5% |   0.4000 |
|       OK |   54 |   35.7 | 9.3% | 0.429 | 0.1 |       53 | 40.0% |  28.6% | 3.0× | 6.5% |   0.1321 |
| DEGRADED |  144 |  127.1 | 4.9% | 0.361 | 0.1 |      142 | 57.1% |  16.0% | 3.2× | 2.6% |   0.1761 |
|      ALL |  294 |   72.9 | 10.5% | 0.420 | 0.1 |      290 | 61.3% |  27.1% | 2.5× | 5.5% |   0.2414 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   96 |   12.6 | 5.2% | 0.487 | 0.1 |       95 | 60.0% |  23.1% | 4.4× | 2.4% |   0.1368 |
|       OK |   54 |   35.7 | 0.0% | 0.378 | 0.0 |       53 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  144 |  127.1 | 0.0% | 0.312 | 0.0 |      142 |    - |   0.0% |    - | 0.0% |   0.0352 |
|      ALL |  294 |   72.9 | 1.7% | 0.381 | 0.0 |      290 | 60.0% |  16.7% | 9.7× | 0.7% |   0.0621 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   96 |   12.6 | 9.4% | 0.585 | 0.1 |       95 | 11.1% |  20.0% | 2.1× | 8.9% |   0.0526 |
|       OK |   54 |   35.7 | 1.8% | 0.528 | 0.0 |       53 | 0.0% |      - |    - | 1.9% |   0.0000 |
| DEGRADED |  144 |  127.1 | 0.0% | 0.498 | 0.0 |      142 |    - |   0.0% |    - | 0.0% |   0.0070 |
|      ALL |  294 |   72.9 | 3.4% | 0.532 | 0.0 |      290 | 10.0% |  16.7% | 4.8× | 3.2% |   0.0207 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |    9.5 | 20.0% | 0.358 | 0.2 |        4 | 0.0% |      - |    - | 25.0% |   0.0000 |
|       OK |    5 |   27.7 | 0.0% | 0.432 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   18 |  186.3 | 0.0% | 0.255 | 0.0 |       16 |    - |   0.0% |    - | 0.0% |   0.0625 |
|      ALL |   28 |  126.4 | 3.6% | 0.305 | 0.0 |       24 | 0.0% |   0.0% |    - | 4.3% |   0.0417 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |    9.5 | 0.0% | 0.305 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    5 |   27.7 | 0.0% | 0.394 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   18 |  186.3 | 0.0% | 0.171 | 0.0 |       16 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  126.4 | 0.0% | 0.234 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |    9.5 | 0.0% | 0.437 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    5 |   27.7 | 0.0% | 0.432 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   18 |  186.3 | 0.0% | 0.367 | 0.0 |       16 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  126.4 | 0.0% | 0.391 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available