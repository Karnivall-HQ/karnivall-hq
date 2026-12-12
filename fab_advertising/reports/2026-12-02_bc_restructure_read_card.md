# Read card: BC restructure by Markus (2026-12-01 20:55–21:14 WIB)
_Written 2026-12-02 07:01 WIB cloud heartbeat. Propose-only: Fuku reads, Alvian/Markus apply._

## What changed (activity log, account data; actor 1684366339 Markus Reynaldo, Power Editor)
- **35 BC tail ad sets deleted** (BC3-27…3-41, BC4-01…4-24, batch045, batch047, SONY TEST). Their 7d (11/25–12/01) spend: **Rp 27,399 / 0 leads = 2.5% of BC 7d spend** *(calc)*. Effect on the baseline: ~none.
- **16 new ad sets inside BC** (`Fab Real Adset001–016 NoStatus – Copy`, 1 ad each `Fab Real Ad001–016`), **bid cap 113,000** (BC's other sets: 94,250), optimizing Conversions, Jakarta. All 16 ads approved and delivering since 00:00–06:35 12/02 (Meta "Ad delivered").
- batch044 re-activated (status only); batch082 bid type impressions → actions, cap **72,500 → 94,250**; batch045 cap 80k → 113k, then deleted.
- **Not touched:** 201, BC204, BC3-21 (W0 still not applied), PEIKIRA, Static Test 01. BC CBO still Rp 5M/day.

## Copy + page check (`ad-copy-page-check.md`)
- All land on `/sewa-gudang-self-storage-jakarta` (same page as ask #2). Headline "Promo: Rp750.000 /bulan" ✓ matches page title.
- Body (15 of 16 identical; Ad015 = asset-feed creative, no body field): "Harga Sewa hanya dari 800rb … mulai dari Rp 800rb/bulan (Promo Diskon: Rp750.000)" = the same 800/750 mix as the old BC copy (`2026-11-10_price_copy_audit.md`). Location line "Sudirman & Jakarta Selatan" ✓ vs page still "Jakarta Pusat" ×9 (ask #2 W1). No new claim. Low risk, no ask.
- Image (Ad001 viewed full size): real phone photo of office clutter (boxes, files, storage bin) + story-sticker text "Proyek sudah selesai… Kardus masih di ruang rapat? / Titip di Gudang Fab 👇". This is the **raw-phone-photo + sticker** style that wins in this account (18–68k vs 200–372k for renders). Good sign (INFERRED until it spends). Likely the ~19 library images Markus uploaded 12/01 14:09–18:57.

## Re-base (playbook `meta-modelling-and-planning.md` §D)
- 12/01 is locked whole (change at 20:55, after most of the day): BC 151,262 / 5. Part-day split for the record: to 19:00 Rp 108,074 / 3, 19:00–24:00 Rp 43,188 / 2 *(calc)*. No change-time burst (new sets spent ~Rp 0 before midnight).
- **Day 1 = 12/02.** By 07:00: BC Rp 23,280 / 0; the 16 new sets Rp 2,958 together *(calc)*, ≤ Rp 1,047 each.
- BC spends ~3% of its Rp 5M budget, so the cap binds and there is no budget to fight over: the new sets add auctions, they mostly don't take spend from 201 (INFERRED). A cap above target (113k > 95k) is **not** a CPL guard (D4).

## Read rules (fixed now, before the data)
1. **Delivery (12/03 07:00):** new-set group spend on 12/02. < Rp 10k = capped like the test, judge volume only.
2. **Per-ad-set kill (any readout):** ≥ Rp 190k with 0 leads, or ≥ Rp 285k with ≤ 1 lead → propose a pause (propose-only).
3. **Criterion-1 guard (12/03, 12/04 readouts):** if the group spent > Rp 150k on a full day at a cumulative CPL > 113k, re-run `c1_closeout.py` with that day locked; P(miss) > 40% → one-line ask to pause the group until 12/05. Else no ask.
4. **Comparative (12/09, 7 full days):** group pooled CPL vs the rest of BC on the same days. ≤ BC × 1.2 and ≤ 95k → "keeper"; > 113k on ≥ Rp 600k → "fail at this cap". Per-ad verdicts only at ≥ Rp 285k each.
5. W0 (204 + 3-21 → 105k) is **parked**, not dropped: re-raise only if a 07:00 readout before 12/04 shows P(miss) > 40%.

## Rule 4 verdict (2026-12-09 07:01 WIB, 7 full days 12/02–12/08, locked)
- Pull: BC ad sets 12/02–12/08 sum = BC campaign total Rp 2,254,200 / 31 (reconciles exactly).
- **Fab Real group: Rp 1,211,072 / 12 = 100.9k** *(calc)* = 54% of BC spend. **Rest of BC: Rp 1,043,128 / 19 = 54.9k** *(calc)*.
- Keeper needs ≤ 65.9k (1.2× rest) AND ≤ 95k → ❌. Fail needs > 113k on ≥ Rp 600k → ❌. **Verdict: neither branch: "costly but inside the cap", keep running, no change list.**
- Per-ad (≥ Rp 285k only): **Adset013 Rp 955,862 / 10 = 95.6k** ≈ at target. Other 15 sets Rp 255,210 / 2 = 127.6k, none ≥ Rp 285k → no per-ad verdict. Kill rule 2: not hit by any set.
- ⚠️ Trend: 013 is getting dearer as it scales: 12/02–12/07 82.1k → **12/08 Rp 298,714 / 2 = 149.4k**; group 12/08 Rp 344,639 / 3 = 114.9k *(calc, one day, late leads possible)*. Meta trend tool: 013 CPR trend BAD (+277%), CTR 1.79% vs peer median 3.46%.
- Criterion 2 math *(calc, INFERRED)*: if the rest of BC stays ≈ Rp 150k/day at 54.9k and the extra spend keeps the group's 100.9k, Rp 1M/day blends to ≈ 89.7k (≤ 95k). This holds only while the marginal CPL stays ≈ 100k; at 013's 12/08 rate it does not.
- ✅ Read 12/12 07:01: 878,795 / 10 = 87.9k → ≤ 95k branch; no honest date (013 spend saturated) → report only. Follow-up read (fixed now): **12/12 07:00** 013 3-day 12/09–12/11. > 113k on ≥ Rp 600k → propose cap 113k → 95k on 013 only (propose-only, one line). ≤ 95k → propose a criterion-2 date from it. Between → report only.
