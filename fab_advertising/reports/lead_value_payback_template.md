# Fab lead-value payback sheet (template)
_Written 2026-12-05 09:01 WIB (cloud heartbeat, groundwork). Useful whether or not M-003 is approved: it turns any close-rate guess into a max CPL. Labels: STATED (source) / INFERRED (my reasoning) / *(calc)*._

## 1. The one formula
- **Contribution per rental in the first N months** = N × monthly price − one-off costs.
- **Max CPL that pays back in N months** = close rate × contribution(N, capped at months stayed).
- **Lifetime lead value** = close rate × (months stayed × price − one-off costs).

## 2. Inputs (fill the right column; defaults are what the template uses)
| Input | Default | Basis | Real value |
|---|---|---|---|
| Monthly price (small 3.8 m³) | Rp 750,000 | STATED: page promo FAB750 (FAQ says 800k, OUTBOX #1) | ⟨ ⟩ |
| One-off cost per new rental | Rp 150,000 | INFERRED: the free-pickup cap the ads promise; no other cost known | ⟨ ⟩ |
| Variable cost of the space | Rp 0 | INFERRED: unused units have ~0 marginal cost; replace if Fab pays per unit | ⟨ ⟩ |
| Lead → rental close rate | unknown | needs the export (§5) | ⟨ ⟩ |
| Average months stayed | unknown | needs the export (§5) | ⟨ ⟩ |
| Payback window N | 2 months | M-003 draft criterion | ⟨ ⟩ |

## 3. Lookup table (price 750k, one-off 150k) *(calc)*
Cell = **max CPL at 2-month payback / lifetime lead value**.

| Close rate ↓ · months stayed → | 1 | 2 | 3 | 6 | 12 |
|---|---|---|---|---|---|
| 5% | 30k / 30k | 68k / 68k | 68k / 105k | 68k / 218k | 68k / 442k |
| 7.5% | 45k / 45k | 101k / 101k | 101k / 158k | 101k / 326k | 101k / 664k |
| 10% | 60k / 60k | 135k / 135k | 135k / 210k | 135k / 435k | 135k / 885k |
| 15% | 90k / 90k | 202k / 202k | 202k / 315k | 202k / 652k | 202k / 1,328k |
| 20% | 120k / 120k | 270k / 270k | 270k / 420k | 270k / 870k | 270k / 1,770k |
| 30% | 180k / 180k | 405k / 405k | 405k / 630k | 405k / 1,305k | 405k / 2,655k |

## 4. Break-even close rates for today's CPLs *(calc)*
| CPL | Where it comes from | Close rate needed (stay ≥ 2 mo) | Close rate needed (stay 1 mo) |
|---|---|---|---|
| Rp 65.2k | M-001 7d 11/28–12/04 (STATED, OUTBOX 12/05) | **4.8%** | 10.9% |
| Rp 95k | M-001 target | **7.0%** (6.6% at 800k) | 15.8% |
| Rp 113k | Fab Real / Static Test bid cap | **8.4%** | 18.8% |

Read: if ≥ 1 in 14 leads rents for ≥ 2 months, the 95k target already pays back in 2 months, and the cap is not the limit on profit, only on volume (INFERRED). If customers stay 1 month, 95k needs 1 in 6 leads to rent: tight.

## 5. Export spec (what to ask the Fab team for; one row per WA lead, last 60 days)
| Column | Example | Why |
|---|---|---|
| lead_id (hashed, no phone/name) | a1f3… | §4: no personal data needed |
| lead_date | 2026-11-14 | match to pixel Lead days |
| source | Meta / Google / referral / walk-in | split ad vs organic |
| visited (Y/N) | Y | where the funnel leaks |
| rented (Y/N) | Y | close rate |
| start_date / end_date (blank = still renting) | 2026-11-20 / — | months stayed |
| unit size, price paid, promo code | small, 750k, FAB750 | settles 750 vs 800 |

Minimum for a verdict: ≥ 50 leads (M-003 draft). Below that, report rented count + a range, not a rate (small-count rule).

## 6. Tagging guide for the WA team (5 questions, for every new chat from now on)
1. Dari mana tahu Fab? (Instagram/Facebook iklan · Google · teman · lainnya)
2. Sudah survei lokasi? (Y/N + tanggal)
3. Jadi sewa? (Y/N; kalau tidak: harga / lokasi / ukuran / lainnya)
4. Tanggal mulai sewa + ukuran unit + harga yang dibayar
5. Tanggal selesai sewa (diisi saat keluar)

## 7. How it is used
- With real inputs: read the 2-month column of §3 (or recompute §1) → that is the new M-001 CPL target; replace "95k" everywhere with `fuku/bin/sweep.sh "95k"`.
- Criterion 2 question: Rp 1M/day is worth buying if the marginal CPL of the extra spend stays under the §1 max CPL, not under a guessed 95k (INFERRED).
- Incess: same formula with order value × margin in place of price × months; needs its own inputs.
