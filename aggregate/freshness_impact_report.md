# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-09 UTC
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
🟡 **X+**: FRESH alert rate (9.6%) is 2.6× the overall rate (3.6%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   94 |   12.7 | 19.1% | 0.504 | 0.3 |       92 | 72.2% |  34.2% | 1.8× | 9.3% |   0.4130 |
|       OK |   51 |   36.3 | 9.8% | 0.429 | 0.1 |       50 | 40.0% |  28.6% | 2.9× | 7.0% |   0.1400 |
| DEGRADED |  130 |  117.3 | 5.4% | 0.371 | 0.1 |      129 | 57.1% |  16.0% | 3.0× | 2.9% |   0.1938 |
|      ALL |  275 |   66.5 | 10.9% | 0.427 | 0.1 |      271 | 63.3% |  27.1% | 2.5× | 5.5% |   0.2583 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   94 |   12.7 | 5.3% | 0.488 | 0.1 |       92 | 60.0% |  23.1% | 4.2× | 2.5% |   0.1413 |
|       OK |   51 |   36.3 | 0.0% | 0.380 | 0.0 |       50 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  130 |  117.3 | 0.0% | 0.327 | 0.0 |      129 |    - |   0.0% |    - | 0.0% |   0.0388 |
|      ALL |  275 |   66.5 | 1.8% | 0.392 | 0.0 |      271 | 60.0% |  16.7% | 9.0× | 0.8% |   0.0664 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   94 |   12.7 | 9.6% | 0.587 | 0.1 |       92 | 11.1% |  20.0% | 2.0× | 9.2% |   0.0543 |
|       OK |   51 |   36.3 | 2.0% | 0.535 | 0.0 |       50 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  130 |  117.3 | 0.0% | 0.513 | 0.0 |      129 |    - |   0.0% |    - | 0.0% |   0.0078 |
|      ALL |  275 |   66.5 | 3.6% | 0.542 | 0.0 |      271 | 10.0% |  16.7% | 4.5× | 3.4% |   0.0221 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.7 | 9.1% | 0.464 | 0.1 |        9 | 0.0% |   0.0% |    - | 12.5% |   0.1111 |
|       OK |    8 |   32.6 | 12.5% | 0.433 | 0.1 |        7 | 0.0% |   0.0% |    - | 16.7% |   0.1429 |
| DEGRADED |   12 |   85.9 | 8.3% | 0.238 | 0.1 |       11 | 100.0% |  50.0% | 5.5× | 0.0% |   0.1818 |
|      ALL |   31 |   45.8 | 9.7% | 0.369 | 0.1 |       27 | 33.3% |  25.0% | 2.2× | 8.7% |   0.1481 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.7 | 0.0% | 0.418 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.6 | 0.0% | 0.430 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   85.9 | 0.0% | 0.204 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   45.8 | 0.0% | 0.338 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.7 | 0.0% | 0.508 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.6 | 0.0% | 0.525 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   85.9 | 0.0% | 0.478 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   45.8 | 0.0% | 0.501 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available