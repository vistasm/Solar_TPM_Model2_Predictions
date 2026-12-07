# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-07 UTC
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
🟡 **X+**: FRESH alert rate (9.6%) is 2.6× the overall rate (3.7%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   94 |   12.7 | 19.1% | 0.504 | 0.3 |       92 | 72.2% |  34.2% | 1.8× | 9.3% |   0.4130 |
|       OK |   50 |   36.3 | 10.0% | 0.432 | 0.1 |       49 | 40.0% |  28.6% | 2.8× | 7.1% |   0.1429 |
| DEGRADED |  129 |  117.8 | 5.4% | 0.372 | 0.1 |      128 | 57.1% |  16.0% | 2.9× | 2.9% |   0.1953 |
|      ALL |  273 |   66.7 | 11.0% | 0.429 | 0.1 |      269 | 63.3% |  27.1% | 2.4× | 5.5% |   0.2602 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   94 |   12.7 | 5.3% | 0.488 | 0.1 |       92 | 60.0% |  23.1% | 4.2× | 2.5% |   0.1413 |
|       OK |   50 |   36.3 | 0.0% | 0.383 | 0.0 |       49 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  129 |  117.8 | 0.0% | 0.328 | 0.0 |      128 |    - |   0.0% |    - | 0.0% |   0.0391 |
|      ALL |  273 |   66.7 | 1.8% | 0.393 | 0.0 |      269 | 60.0% |  16.7% | 9.0× | 0.8% |   0.0669 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   94 |   12.7 | 9.6% | 0.587 | 0.1 |       92 | 11.1% |  20.0% | 2.0× | 9.2% |   0.0543 |
|       OK |   50 |   36.3 | 2.0% | 0.537 | 0.0 |       49 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  129 |  117.8 | 0.0% | 0.514 | 0.0 |      128 |    - |   0.0% |    - | 0.0% |   0.0078 |
|      ALL |  273 |   66.7 | 3.7% | 0.543 | 0.0 |      269 | 10.0% |  16.7% | 4.5× | 3.4% |   0.0223 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   11.7 | 16.7% | 0.495 | 0.2 |       10 | 50.0% |  50.0% | 2.5× | 12.5% |   0.2000 |
|       OK |    8 |   32.4 | 25.0% | 0.502 | 0.2 |        7 | 50.0% |  50.0% | 1.8× | 20.0% |   0.2857 |
| DEGRADED |   11 |   88.3 | 9.1% | 0.240 | 0.1 |       10 | 100.0% |  50.0% | 5.0× | 0.0% |   0.2000 |
|      ALL |   31 |   44.2 | 16.1% | 0.407 | 0.2 |       27 | 60.0% |  50.0% | 2.7× | 9.5% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   11.7 | 0.0% | 0.456 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.4 | 0.0% | 0.515 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   11 |   88.3 | 0.0% | 0.201 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   44.2 | 0.0% | 0.381 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   11.7 | 0.0% | 0.514 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.4 | 0.0% | 0.544 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   11 |   88.3 | 0.0% | 0.486 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   44.2 | 0.0% | 0.512 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available