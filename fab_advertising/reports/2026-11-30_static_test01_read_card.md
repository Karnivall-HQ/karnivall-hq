# Read card: "FAB | Bid Cap | Static Test 01" (team launch, 2026-11-30)
_Written 2026-11-30 19:01 WIB cloud heartbeat, before launch. Propose-only: Fuku reads, Alvian/Markus apply._

## What shipped (activity log, account data)
- Built 11/30 16:58–18:57 WIB by **Markus Reynaldo, actor 1684366339** (ads MCP server + Power Editor). This is a **second Markus actor ID**; the 11/29 tail pause came from 61594758338050 (Rudi app).
- Campaign `120254733546200572`, objective Leads, **CBO Rp 3,000,000/day** (created at 200k, raised 16:59), Bid cap. Rp 1.6M spend limit added and removed (17:05). **Start 12/01 00:00 WIB**, no end (end date 12/09 removed 17:24).
- **20 ad sets × 1 ad each** (`FAB-20261130-P{1-5}A{1-4}-…`: 5 groups × 4 angles), each optimizing for **pixel 405755485775053 LEAD**, **bid cap 113,000** (raised from 105,000 at 18:54–18:57). Jakarta, 21–65+, Advantage+ audience on; WhatsApp Status off; Explore home off on P2A4 + P4A1.
- Old campaigns untouched: BC caps 94,250, PEIKIRA caps 105k, all ACTIVE. **W0 not applied** (204 + 3-21 still 94,250, no N2).

## Page + copy check (`ad-copy-page-check.md`, curl 11/30 19:0x, page 200)
- All 20 land on `/sewa-gudang-self-storage-jakarta/` (the page in ask #2). Headline "Sewa Gudang Self Storage Jakarta (Promo Rp750.000)" = page title + hero ✓. The FAQ still says "mulai dari Rp 800.000" (ask #2 W2): every click from these ads can now see both prices.
- Bodies: problem line + "Titip … di Gudang Fab". No location or price claims in the bodies. **P3A4 says "minimum sewa 1 bulan"**; the page says "bisa dibayar per 1 bulan & tanpa minimal lama sewa". Close enough to read as "pay monthly", but it's the only body making a term claim. Low risk, no ask.
- Creative (P1A1 viewed full size): realistic home scene (woman, plate, storage boxes on the breakfast bench) + 2 text lines. This is the **home-clutter subject** that wins in this account (Image087), not the polished renders that cost 200–372k. Good sign (INFERRED until it spends).

## Effect on criterion 1 (window 11/28–12/04, ≤ 95k), *(calc)*
Base: 2 days locked Rp 295,894 / 3; 11/30–12/04 BC at Rp 157,291/day and 73.4k (latest 7d). The test runs 12/01–12/04 (4 days).

| Test spend/day | Test CPL | Window exp. CPL | Leads still needed | P(miss) |
|---|---|---|---|---|
| 0 (throttled like PEIKIRA) | – | 78.9k | 9 | 26% |
| 25k | 113k | 81.0k | 10 | 28% |
| 100k | 113k | 85.9k | 13 | 33% |
| 300k | 113k | 93.8k | 22 | 53% |
| 150k | 200k | 100.7k | 15 | 60% |
| 300k | 150k | 105.1k | 22 | 75% |

- Expected-CPL break-even: the window stays ≤ 95k on average while test spend × (1 − 95k ÷ test CPL) ≤ Rp 219.5k over 4 days: ≈ **Rp 345k/day at 113k**, 150k/day at 150k CPL, 104k/day at 200k *(calc)*. P(miss) crosses 40% well before that (~Rp 150–200k/day at 113k).
- Most likely case (INFERRED from account data): the 113k cap throttles delivery like PEIKIRA under 105k (Rp 5k/day, 0.2% of budget). Then criterion 1 is unchanged, and so is criterion 2.
- A cap above target (113k > 95k) is not a CPL guard (`meta-modelling-and-planning.md` D4).

## Read rules (fixed before launch; applied at 07:00 readouts on full days)
1. **Delivery (12/02 07:00):** campaign spend 12/01 ÷ Rp 3M. < 5% = cap-throttled (judge volume only, no CPL read). Record per-ad-set spend share; any ad set > 50% of the campaign on day 1 = CBO picked early (playbook A4).
2. **Per-ad-set kill (any readout):** spend ≥ Rp 190k (2× target) with 0 leads, or ≥ Rp 285k with ≤ 1 lead → propose a pause of that ad set (propose-only).
3. **Criterion-1 guard (12/02 and 12/03 readouts only):** if the test spent > Rp 150k on a full day at a cumulative CPL > 113k (or ≥ Rp 190k with 0 leads), re-run P(miss) with the test included; **> 40% → one-line OUTBOX ask: lower the test's CBO to Rp 100k/day or pause it until 12/05** (trade: test data vs criterion 1). Else no ask.
4. **Comparative (pooled, 12/08 with 7 full days):** test pooled CPL vs BC on the same days. Test ≤ BC × 1.2 and ≤ 95k → "scale candidate"; test > 113k on ≥ Rp 600k → "fail at this cap".
5. **Per-angle verdicts:** not before 14 days or ≥ Rp 285k per ad set (readability floor: 3× target). Before that, pool by group P1–P5.
6. **Locks change from 12/01:** daily locks = BC + PEIKIRA + **Static Test 01**. Pass the account total to `c1_closeout.py --locked`, and use the blended 7d for `--rate/--cpl`.

## Criterion 2 (Rp 1M/day)
This is the first lever since 11/15 that could move volume: a Rp 3M CBO on a 113k cap, +7.6% over PEIKIRA's 105k *(calc)*. If it spends ≥ Rp 500k/day at ≤ 95k, criterion 2's re-date in the 12/05 message changes. Check the 12/05 branch texts for this at the 12/05 readout, not before.

## Rule 4 verdict (2026-12-08 07:01 WIB readout, 7 full days 12/01–12/07, account data)
- Daily spend: 4,391 · 4,837 · 5,343 · 8,041 · 11,167 · 3,469 · 6,177 = **Rp 43,425 / 0 leads**, Rp 6,204/day = **0.21% of the Rp 3M CBO** *(calc)*. Rule 1 (< 5%) held every day → **cap-throttled: volume read only, no CPL read.**
- Neither rule-4 branch fires: no leads, so no "scale candidate"; spend ≪ Rp 600k, so no "fail at this cap" either. BC same days: Rp 1,927,622 / 32 = 60.2k *(calc)*.
- **Verdict: not a criterion-2 lever at a 113k cap.** Meta will not buy volume for these 20 ad sets at 113k (same pattern as PEIKIRA at 105k). Cost of leaving it on ≈ Rp 6k/day: no pause ask (rule 2 can't fire at this pace). Per-angle reads (rule 5) are unreachable at this pace (Rp 285k/set ≈ years).
- Activity log 12/07 19:00 → 12/08 07:00: 0 entries (no re-base).
