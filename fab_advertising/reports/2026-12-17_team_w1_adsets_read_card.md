# Read card: team "W1_AS1–AS7" ad sets in BC (built 12/16, all PAUSED)
_Written 2026-12-17 07:01 WIB cloud heartbeat, before launch. Propose-only: Fuku reads, Alvian/Markus apply._
_Naming: the team's "W1" = their wave 1 of ad sets. It is **not** Fuku's "W1+W2" site fix (ask #1)._

## What shipped (activity log + entity pull, account data)
- Built 12/16 13:53–22:16 WIB by actor **61594758338050** ("Rudi MCP" app = Markus's launches since 11/05).
- **7 ad sets inside BC CBO** `120236222888610572` (Rp 5M/day, unchanged), **16 single-image ads** (W1-01 … W1-16), all `PAUSED` at ad-set level, **0 spend** on 12/16.
- Each: bid cap **113,000** (same as the 16 Fab Real sets), optimization Conversions (pixel lead), Jakarta 18+, Advantage+ audience on, all placements, link `/sewa-gudang-self-storage-jakarta`, CTA Learn More, IG `17841466480733343` ✓.
- Start dates: AS1 12/16 13:53 · AS2–AS3 12/17 00:00 · AS4–AS7 12/18 00:00. Paused, so nothing runs until someone activates them.

| Ad set | ID | Ads |
|---|---|---|
| AS1 BabyKidsGear | 120255042148620572 | W1-01, 02, 03 |
| AS2 ApartmentCBD | 120255042729930572 | W1-04, 05 |
| AS3 RenovasiMoving | 120255044620630572 | W1-06, 07 |
| AS4 OfficeArchives | 120255045639420572 | W1-08, 09 |
| AS5 GarasiHobby | 120255050830690572 | W1-10, 11 |
| AS6 RealP6 PickupMuat | 120255050887350572 | W1-12, 13, 14 |
| AS7 RealP6 LokasiWeekend | 120255050895150572 | W1-15, 16 |

## Copy + page check (all 16 creatives read: 6 at 07:01, 10 at 08:01 on 12/17; page curl 12/17 07:0x, HTTP 200)
Fix **before activating** (cheap now, a re-learn later):
1. ⚠️ **W1-12** (gratis_pickup): "Lokasi Baru: **— Parkir Mobil Atas P6**": the place name is missing before the dash.
2. ⚠️ **W1-15** (lokasi_strategis): "ada langsung di dalam **— Parkir Mobil Atas P6**": same blank.
3. ⚠️ **W1-08** (kantor_sudirman_arsip): "ke Gudang Self-storage Fab **& Landmark Tower Sudirman**": "Mall ITC Kuningan" seems dropped.
3b. ⚠️ **W1-14** (unit_pribadi_aman), found 08:01: "kondisi asli Gudang Self-storage Fab di **lokasi ke-2:!** ✨": the place name is missing after "lokasi ke-2:" → "di lokasi ke-2: Mall ITC Kuningan (Parkir Mobil Atas P6)! ✨".
   (W1-03 has the full line "Mall ITC Kuningan Parkir Mobil Atas P6", so 1–3 look like a find/replace slip. INFERRED.)
4. Ad ↔ page mismatches (all 16 send clicks to this page): ads say Jakarta Selatan & Sudirman, Rp750rb, "Lokasi ke-2 / BUKA Sabtu & Minggu"; the page still says **"Jakarta Pusat" ×9**, **"Rp 800.000"** in the FAQ, and FAQ **"akan launching di ITC Kuningan"**. This is ask #1 (W1+W2) plus the parked Kuningan line, now on 16 more ads.
- 08:01 read of the other 10 (W1-01/02/04/06/07/09/10/11/13/14): only W1-14 is broken (3b). The other 9 are clean: 750rb, Jakarta Selatan & Sudirman, Gratis Pick-up 1x, 2 m units, Sabtu & Minggu buka. Nits, no fix needed: W1-01/02 say "Gratis Pick-up" twice; W1-09 says "Parkir Mobil Atas P6" without the mall name. W1-10's image mapping checked: 9x16 = 1080×1920 on Stories/Reels, 4x5 = 1080×1350 on Feed ✓.
- Status 12/17 08:01: all 7 ad sets still PAUSED, no ad edited since 12/16 22:20 WIB → fixes 1–3b are still cheap.

## Read rules (fixed before launch; applied at 07:00 readouts on full days)
Day 1 = first full PST day with W1 spend > 0 (activity log gives the activation time; split that day if it starts mid-day).
1. **Stage 0 (launch day):** activity log for who activated what; note whether fixes 1–3b were made (all 16 bodies already read).
2. **Delivery (day 1–3):** W1 pooled spend ÷ BC spend. Expect slow: Fab Real's 113k sets took 3 days to spend (12/01 → 12/04). < 5% by day 3 = cap-throttled (volume only, no CPL read).
3. **Per-ad-set kill (any readout):** spend ≥ Rp 190k with 0 leads, or ≥ Rp 285k with ≤ 1 lead → propose a pause of that ad set.
4. **Comparative (pooled, 7 full days):** W1 pooled CPL vs the rest of BC on the same days. **Keeper:** ≤ 95k AND ≤ rest-of-BC × 1.2. **Fail:** > 113k on ≥ Rp 600k. **Middle zone:** keep running, re-read at 14 days (no change list).
5. **Per-angle (per ad set):** not before 14 days or ≥ Rp 285k per ad set; pool before that.
6. **Criterion-1 locks:** W1 lives inside BC, so the BC campaign row already counts it. If BC daily spend jumps > 30% on activation day, split the CPL read at that day (playbook B).

## Effect on M-001 *(calc, INFERRED)*
- Criterion 1 (7d ≤ 95k) is ❌ today (7d 12/10–12/16 **131.7k**). W1 at a 113k cap can't be a CPL guard (a cap above target, D4); it helps c1 only if it converts better than BC's 12/10–12/16 run.
- Criterion 2 (Rp 1M/day): this is the first new spend lever since Static Test 01. If W1 takes ≥ Rp 300k/day at ≤ 95k for 7 days, re-date c2 from it (D-retro8b: check headroom first, flat spend ≥ 3 days = saturated).

## Stage 0: launch (read 2026-12-23 07:01 WIB, cloud; activity log + entity + creative pulls, read-only)
- **Activated 12/22 23:44 WIB** by actor **1684366339** (Markus, Power Editor): all 7 W1 ad sets Inactive → Active. Ads updated 22:57–23:45 (creatives re-saved with names dated 2026-12-22); Meta review → Active 23:45–23:47; first deliveries 23:52 onward. Bid cap 113,000 on all 7 (unchanged). BC budget 5M unchanged.
- **Fixes 1–3b: 1 of 4 made.** ✅ W1-08 now reads "…di ITC Ambasador & Landmark Tower Sudirman" (location named; fine). ⚠️ Still live and broken: **W1-12** "Lokasi Baru: — Parkir Mobil Atas P6", **W1-14** "di lokasi ke-2:! ✨", **W1-15** "ada langsung di dalam — Parkir Mobil Atas P6". Other 12 re-read: clean (nit: W1-02 "Gratis Pick-up 1via"; W1-03 no longer names the mall, no blank).
- **Paste-ready WA for Markus (ask #1, D-retro10a; draft only, Alvian forwards; texts as read 12/26 07:01, 0 edits since 12/22 23:45):**
  > Mas Markus, 3 teks iklan W1 masih ada nama lokasi yang kosong. Mohon edit primary text-nya (cukup teks, gambar & ad set tidak usah diubah): **W1-12** (AS6 PickupMuat) "Lokasi Baru: — Parkir Mobil Atas P6" → "Lokasi Baru: Mall ITC Kuningan — Parkir Mobil Atas P6"; **W1-14** (AS6) "di lokasi ke-2:!" → "di lokasi ke-2: Mall ITC Kuningan (Parkir Mobil Atas P6)!"; **W1-15** (AS7 LokasiWeekend) "di dalam — Parkir Mobil Atas P6" → "di dalam Mall ITC Kuningan — Parkir Mobil Atas P6". Terima kasih!
  - Trade-off (INFERRED): editing text re-enters review/learning for those 3 ads; W1 ×7 has spent only 109,524 in 3 days *(calc)*, so the cost is small vs 4 more days of the 12/30 read showing a blank place name.
- **Not on this card, launched the same night in BC (all cap 113k):** FAB-W52-Explore-Bid113 `120255146036030572` (AptMath, Reno) and FAB-W52-Proven-Bid113 `120255146035370572` (SizeGuide, Garage, Parents), built 12/22 15:39–17:08, active 23:44; Fab Real Adset101 `120255021237390572` (22:55), Adset102 – Copy `120255021341420572`, Adset103 – Copy 3 `120255022061370572`, OldAkira005 ExpOnStatOff `120254775269490572` (23:43). **13 new sets in total.** Their copy is not yet checked (next run).
- 12/23 to 07:0x WIB (today, partial): W1 pooled Rp 8,123 *(calc)*, W52 4,879, 101–103 9,932, OldAkira 2,565; 013 7,812. 0 leads anywhere so far.
- **Read plan from here:** day 1 = 12/23 (activation 23:44 on 12/22 → 12/22 is not split; 16 min). 12/23 = **re-base day** (playbook §D): void the §G last-day projection once spend moves; polls 13:00/19:00 on 12/23–12/25 for the day-3 delivery share; kill rule 3 applies per set (W1 and the 6 extra sets alike). Comparative read (rule 4) pools W1 only; the 6 extra sets get the same kill rule but no keeper verdict from this card.

## Stage 1: day-1 lock table (12/23, read 2026-12-24 07:01 WIB; ad set pull, read-only)
BC 12/23 **Rp 337,068 / 2 leads / 119 LPV** (locked 336,720, rev. 12/25) vs 12/22 195,158 → **+73%** → rule 6 split at 12/23 *(calc)*. Fill one row per readout through 12/29; pooled read on 12/30 07:00.

| Day | W1 ×7 spend / leads / LPV | W1 ÷ BC | 6 extra sets spend / leads / LPV | Rest of BC spend / leads | Max set (kill: 190k/0) |
|---|---|---|---|---|---|
| 12/23 | 52,384 / 0 / 8 | 15.6% | 87,962 / 0 / 18 | 196,374 / 2 (013 1, batch095 1) | OldAkira005 22,864 |
| 12/24 | 28,113 / 0 / 5 | 7.8% | 118,142 / 5 / 38 (W52 Proven 77,535 / 4; OldAkira005 13,207 / 1) | 214,474 / 5 (013 93,921 / 2, batch201 2, BC3-21 1) | 013 93,921 · new: W52 Proven 77,535 (4 leads) |
| 12/25 | 29,027 / 1 / 9 (AS6 PickupMuat 5,996 / 1) | 7.2% (day 3 ≥ 5% → not throttled) | 184,355 / 2 / 88 (W52 Proven 142,973 / 1; Fab Real 101 9,298 / 1) | 188,042 / 0 / 88 (013 74,831 / 0) | W52 Proven 142,973 (3-day 232,058 / 5 → no kill) |
| 12/26 | 15,446 / 0 / 8 | 3.4% (day 4 < 5%: delivery fading, volume-limited) | 253,617 / 4 / 90 (W52 Proven 187,997 / 3; OldAkira005 36,353 / 1) | 187,803 / 1 / 61 (013 75,149 / 1) | W52 Proven 187,997 (4-day 420,055 / 8 → no kill) |
| 12/27–12/29 | ☐ | ☐ | ☐ | ☐ | ☐ |

W1 per set 12/23: AS6 12,324 · AS3 10,876 · AS1 10,398 · AS5 7,567 · AS2 5,655 · AS7 3,417 · AS4 2,147. Extra: OldAkira005 22,864 · 102 21,209 · 103 18,380 · W52 Proven 11,550 · 101 10,447 · W52 Explore 3,512. All *(calc)* sums from the ad set rows.
W1 per set 12/24: AS3 7,974 · AS6 7,950 · AS5 3,799 · AS2 3,109 · AS1 2,606 · AS7 1,821 · AS4 854 (2-day W1 pooled 80,497 / 0). Extra 12/24: W52 Proven 77,535 / 4 · OldAkira005 13,207 / 1 · 103 11,127 · 101 7,612 · 102 5,254 · W52 Explore 3,407. BC 12/24 = 361,131 / 10 / 153 LPV (locked 360,729 on 12/25, rev. 12/26).
W1 per set 12/25: AS3 10,540 · AS1 7,209 · AS6 5,996 / 1 · AS2 2,015 · AS5 1,340 · AS7 1,206 · AS4 721 (3-day W1 pooled 109,524 / 1 *(calc)*). Extra 12/25: W52 Proven 142,973 / 1 · OldAkira005 18,826 · 101 9,298 / 1 · 103 6,082 · 102 3,996 · W52 Explore 3,180. BC 12/25 = 401,849 / 3 / 185 LPV (read 12/26 07:01 at 401,424, rev. 12/27).
W1 per set 12/26: AS6 4,766 · AS3 3,951 · AS7 2,083 · AS1 2,031 · AS5 1,411 · AS2 955 · AS4 249 (4-day W1 pooled 124,970 / 1 → the 12/30 read cannot reach the 600k fail bar; read = volume-limited). Extra 12/26: W52 Proven 187,997 / 3 · OldAkira005 36,353 / 1 · 101 14,732 · 103 8,305 · 102 3,938 · W52 Explore 2,292. BC 12/26 = 456,866 / 5 / 159 LPV (read 12/27 07:01). All *(calc)*.

## Stage 0b: copy check of the 6 extra sets (2026-12-23 09:01 WIB, cloud; `ads_get_creatives` ×9 + 1 page curl, read-only)
Page: https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/ (scripts/styles stripped; counts = STATED site). 9 ads: W52 ×5 (Explore: AptMath, Reno · Proven: SizeGuide, Garage, Parents), Fab Real Ad101/102/103, OldAkira005 (existing post). **No blanks or broken find/replace anywhere** (unlike W1-12/14/15).

| Claim (where) | Page count | Verdict |
|---|---|---|
| "dari Rp750rb/bulan" (all 9) | 750 ×9 ("Harga Promo Launching") | ✔ |
| "hanya dari 800rb … Promo Diskon Rp750.000" (101–103) | 800 ×1 (FAQ), Promo ×12 | ✔ matches the page's own 800 → 750 framing |
| Sudirman / Jakarta Selatan (all) | Sudirman ×9, Jakarta Selatan ×2 (page also says Jakarta Pusat ×9) | ✔ ad side; page conflict = ask #2 |
| Medium "dari Rp1,3jt", Large "dari Rp2,5jt" (SizeGuide) | 0× (page lists Small/Medium sizes, only one price) | ⚠️ team pricing, not on page → visitor can't confirm on click |
| Size "±1.87×1×2m" (SizeGuide, AptMath) | page "1,9m x 1m x 2m" | ⚠️ nit, same unit rounded differently |
| "Gratis Pickup 1x hingga 150rb via GoBox/Lalamove … reimburse" (W52 ×5) | Gratis Pickup ×7; 150 / GoBox / Lalamove / reimburse 0× | ⚠️ cap + method only in the ad (stricter than the page's plain "Gratis Pickup", so no overclaim vs page) |
| "mobil box parkir depan pintu gudang (tanpa lift) + troli" (W52 ×5) | depan pintu / lift / troli 0× | ⚠️ INFERRED physical fact (W1 copy says "Parkir Mobil Atas P6"); not on page |
| "survey setiap hari 09.00–19.00 (termasuk Sabtu & Minggu)" (W52 ×4) | survey ×1 (step 2 of "Cara Sewa"), hours 0×; page still says "akan launching" ×1 | ⚠️ status-word risk (playbook step 5): the page tells the visitor it isn't open yet |
| "bersih, terang, bebas banjir, security 1×24 jam" | bersih ×6, banjir ×3, 1x24 ×7, terang 0× | ✔ (terang = INFERRED) |
| "kode FAB750 saat chat WhatsApp" (OldAkira005) | FAB750 0× | ⚠️ vocabulary mismatch (same as the 11/12 finding); existing post, low spend |
| "Jakarta Selatan (Kuningan and Sudirman)" (OldAkira005) | Kuningan ×1 ("ITC Kuningan Ambasador Sudirman") | ⚠️ count-word nit: reads as 2 sites |

**Verdict:** nothing broken, nothing that contradicts the page → **no fix ask** (ask #1 stays the only ad-copy ask; stalled-asks rule). The gaps run the other way: the W52 ads promise more than the page shows (Medium/Large prices, pickup terms, loading, survey hours), and the page still says "akan launching" + Jakarta Pusat ×9. That makes the site ask (#2) more valuable, not a new ad ask. If W52 shows LPV but a low Lead÷LPV vs the rest of BC by 12/29, this table is the first suspect (message match), read before any creative call.
