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
