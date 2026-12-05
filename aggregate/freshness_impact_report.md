# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-05 UTC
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
🟡 **X+**: FRESH alert rate (9.8%) is 2.7× the overall rate (3.7%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.8 | 19.6% | 0.509 | 0.3 |       91 | 72.2% |  34.2% | 1.7× | 9.4% |   0.4176 |
|       OK |   50 |   36.3 | 10.0% | 0.432 | 0.1 |       49 | 40.0% |  28.6% | 2.8× | 7.1% |   0.1429 |
| DEGRADED |  129 |  117.8 | 5.4% | 0.372 | 0.1 |      127 | 57.1% |  16.7% | 3.0× | 2.9% |   0.1890 |
|      ALL |  271 |   67.1 | 11.1% | 0.430 | 0.1 |      267 | 63.3% |  27.5% | 2.5× | 5.6% |   0.2584 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.8 | 5.4% | 0.494 | 0.1 |       91 | 60.0% |  23.1% | 4.2× | 2.6% |   0.1429 |
|       OK |   50 |   36.3 | 0.0% | 0.383 | 0.0 |       49 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  129 |  117.8 | 0.0% | 0.328 | 0.0 |      127 |    - |   0.0% |    - | 0.0% |   0.0394 |
|      ALL |  271 |   67.1 | 1.8% | 0.395 | 0.0 |      267 | 60.0% |  16.7% | 8.9× | 0.8% |   0.0674 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.8 | 9.8% | 0.590 | 0.1 |       91 | 11.1% |  20.0% | 2.0× | 9.3% |   0.0549 |
|       OK |   50 |   36.3 | 2.0% | 0.537 | 0.0 |       49 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  129 |  117.8 | 0.0% | 0.514 | 0.0 |      127 |    - |   0.0% |    - | 0.0% |   0.0079 |
|      ALL |  271 |   67.1 | 3.7% | 0.544 | 0.0 |      267 | 10.0% |  16.7% | 4.5× | 3.5% |   0.0225 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.0 | 27.3% | 0.570 | 0.3 |       10 | 33.3% |  50.0% | 1.7× | 25.0% |   0.2000 |
|       OK |    8 |   32.4 | 25.0% | 0.502 | 0.2 |        7 | 50.0% |  50.0% | 1.8× | 20.0% |   0.2857 |
| DEGRADED |   12 |   99.8 | 8.3% | 0.267 | 0.1 |       10 | 100.0% |  50.0% | 5.0× | 0.0% |   0.2000 |
|      ALL |   31 |   51.3 | 19.4% | 0.435 | 0.2 |       27 | 50.0% |  50.0% | 2.2× | 14.3% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.0 | 0.0% | 0.545 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.4 | 0.0% | 0.515 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   99.8 | 0.0% | 0.234 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   51.3 | 0.0% | 0.417 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.0 | 0.0% | 0.540 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.4 | 0.0% | 0.544 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   99.8 | 0.0% | 0.490 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   51.3 | 0.0% | 0.522 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available