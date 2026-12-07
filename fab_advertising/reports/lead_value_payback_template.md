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
| Rp 67.4k | M-001 7d 11/30–12/06, Rp 1,751,265 / 26 (weekly #5) | **5.0%** | 11.2% |
| Rp 50.1k | Rest of BC 12/02–12/06, Rp 801,958 / 16 (weekly #5) | **3.7%** | 8.4% |
| Rp 124.8k | **Fab Real group 12/02–12/06, Rp 623,944 / 5 (weekly #5): the marginal spend** | **9.2%** (8.6% at 800k) | 20.8% |

### 4b. The marginal-spend line for the 12/09 read (added 2026-12-07 08:01 WIB) *(calc)*
Criterion 2 is decided by the CPL of the *extra* spend (the 113k-capped Fab Real group), not the blended 7d CPL. Same inputs (750k, one-off 150k):

| Payback window → | 2 mo | 6 mo | lifetime 4 mo stay | lifetime 9 mo | lifetime 14 mo |
|---|---|---|---|---|---|
| Close rate needed at **124.8k** | **9.2%** | 2.9% | 4.4% | 1.9% | 1.2% |
| Close rate needed at 95k (for reference) | 7.0% | 2.2% | 3.3% | 1.4% | 0.9% |

Read (INFERRED): at 124.8k the extra spend pays back in 2 months only if **≥ 1 in 11 leads rents** (vs 1 in 14 at 95k). On a 6-month payback it needs only 1 in 35. So if the 12/09 read lands > 95k, the honest answer is not "too expensive" but "depends on Fab's close rate and the payback window Alvian accepts" → the M-003 export (ask #2) is what turns the 12/09 number into a yes/no. 5 leads is a small count: treat 124.8k as a range, not a rate. Paste this line into the 12/09 OUTBOX outcome only after re-pulling the Fab Real CPL for 12/02–12/08.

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

### 6b. Paste-ready WA message for Alvian → Fab team (ID; added 2026-12-07 09:01 WIB; DRAFT, nothing sent)
Use the day ask #2 is answered "yes". Option A is the full export (§5); option B is the 5-minute fallback if they have no sheet.

> Halo tim Fab 🙏 Mau minta bantuan data kecil untuk hitung berapa biaya iklan per lead yang masih untung.
>
> **A. Kalau ada catatan/sheet chat WA 60 hari terakhir:** tolong kirim per lead: tanggal chat, sumber (iklan IG/FB · Google · teman · lainnya), sudah survei (Y/N), jadi sewa (Y/N), tanggal mulai + selesai sewa (kosong kalau masih sewa), ukuran unit, harga dibayar, kode promo. Nama dan nomor HP **tidak perlu**, hapus saja.
>
> **B. Kalau tidak ada catatan, cukup 4 angka ini (perkiraan boleh):**
> 1. Berapa chat WA masuk dari iklan dalam 60 hari terakhir (sejak ±8 Oktober)?
> 2. Dari situ, berapa yang jadi sewa?
> 3. Rata-rata penyewa sewa berapa bulan?
> 4. Harga yang benar-benar dibayar: 750rb (FAB750) atau 800rb?
>
> **Mulai hari ini**, untuk tiap chat baru, tolong balas/catat 1 baris ini di sheet atau grup:
> `tgl | sumber | survei Y/N | sewa Y/N (alasan kalau tidak) | mulai, ukuran, harga | selesai`
> Contoh: `07/12 | IG iklan | Y 09/12 | Y | 10/12, kecil, 750rb | -`
>
> Terima kasih! 🙌

How each option is read: A → §5 rules (≥ 50 leads for a rate). B → Q2 ÷ Q1 is a close-rate *estimate*; report it as "≈ X of Y" + range, never as a rate (small-count rule), then read §4b with it. Q4 also closes the 750 vs 800 question in Parked.

## 7. How it is used
- With real inputs: read the 2-month column of §3 (or recompute §1) → that is the new M-001 CPL target; replace "95k" everywhere with `fuku/bin/sweep.sh "95k"`.
- Criterion 2 question: Rp 1M/day is worth buying if the marginal CPL of the extra spend stays under the §1 max CPL, not under a guessed 95k (INFERRED).
- Incess: same formula with order value × margin in place of price × months; needs its own inputs.

## 8. External priors until the export arrives (added 2026-12-05 12:01 WIB, desk research)
US/UK operator data only; nothing found for Indonesia. Use as a range, never as Fab's number.

| Prior | Value | Source | Fit for Fab |
|---|---|---|---|
| Avg length of stay, all tenants | 18.5–19.3 mo (2026) | Sparefoot stats 03/2026; Storable Q1 2026 Pulse (as summarised by search) | weak: US, mixed commercial |
| Residential tenants | 9–14 mo; military/students 4–6 mo | Self-Storage Almanac via Modern Storage Media | best match for Fab's small unit |
| Stay < 3 months | 12% of tenants | Neighbor 2024 | |
| Reservation lead → move-in | 42–67% | Cubby | much higher intent than a Meta form lead |
| Call → rental | ≈ 35% | Storeganise | same caveat |

### Break-even close rate on **lifetime** value (price 750k, one-off 150k) *(calc)*
| Months stayed | Lifetime value / rental | 65.2k CPL | 95k CPL | 113k CPL |
|---|---|---|---|---|
| 4 (student-type) | Rp 2.85M | 2.29% | 3.33% | 3.96% |
| 9 (residential low) | Rp 6.60M | 0.99% | **1.44%** | 1.71% |
| 14 (residential high) | Rp 10.35M | 0.63% | 0.92% | 1.09% |
| 19 (all-tenant avg) | Rp 14.10M | 0.46% | 0.67% | 0.80% |

Reads (INFERRED):
1. If Fab tenants stay anything like residential renters elsewhere (≥ 9 mo), 95k leads pay back over their life at **≥ 1 in 70 leads renting**. That bar is far below every published close rate, even discounting a Meta form lead to a tenth of a US reservation (4–7%).
2. So the binding constraint is the **2-month payback window** (§4: 7.0% at 95k), i.e. cash timing, not lead value. If Alvian accepts a 6-month payback instead, the max CPL at 5% close is 218k (§3).
3. This does not replace M-003: Fab's real close rate on WA leads could be < 1% (no visit, price shoppers). One export settles it. Until then, "95k is too expensive" has no support in any prior found.

Sources: https://sparefoot.com/blog/self-storage-industry-statistics · https://www.modernstoragemedia.com/msm-exclusives/length-of-stay · https://www.neighbor.com/storage-blog/self-storage-industry-statistics/ · https://www.cubbystorage.com/blog/self-storage-reservation-conversion · https://storeganise.com/blog/self-storage-conversion-rate
