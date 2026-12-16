# NOW — Fuku's working memory
_Last updated: 2026-12-16 07:01 WIB (12/16 readout: c1 86.8k ✅ but [RISK] likely > 95k on 12/17; team paused Static Test 01)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** criterion 1 ✅ 7d 12/09–12/15 86.8k (Rp 2,169,803 / 25 *(calc)*), but **[RISK] for 12/17**: 12/09 (545,417 / 11) drops out; 12/10–12/15 = 1,615,153 / 14 = 115.4k. Criterion 2 ❌ **31%** of Rp 1M (Rp 310k/day).
- **Projection 12/17 7d (12/10–12/16)**, base 1,615,153 / 14 *(calc)*: spend 100k → 0/1/2/3/4/5 leads = 122.5k/114.3k/107.2k/100.9k/95.3k/≈90k; spend 150k → 4 leads 98.1k, 5 leads 92.9k. ✅ only with ≥ 5 leads (≥ 4 if spend ≤ Rp 94.8k).
- **M-002 (P1):** weekly #7 on 12/21 (skeleton ✅; R3 updated for Static pause). **M-003 proposed** (OUTBOX #2). M-005 dormant.

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for "W1 W2 done", M-003 answer, Kuningan answer.
2. **12/17 07:00 readout (only poll):** lock 12/16; 7d 12/10–12/16. If > 95k → report the slip (c1 met 12/05 stays met; reported, not re-opened, per MISSIONS status), move the [RISK] to Resolved as "happened". If ✅ → resolve as "did not happen". Log: check if the 3 new images (12/15 15:32–15:48) went into a new ad set → if yes, read card the same run (new spend lever).
3. Spend trigger: if BC < Rp 150k/day for 2 more days (12/14 116k, 12/15 155k reset it) → read 013 delivery/learning + campaign row. Placement check only if BC Lead÷LPV since 12/11 < 2% on ≥ 500 LPV (now 9 / 394 = 2.3%).
4. **"W1 W2 done" seen:** 6-step runbook at the top of `w1w2_lift_template.md`.
5. **M-003 yes:** hand Alvian the §6b WA message (`lead_value_payback_template.md`); option B answers → read §4b as a range.

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **Weekly #7 dry run ≈ 12/18** (`weekly/2026-12-21.md`, 37 ☐, 13-row run sheet): walk every ☐ → row; pre-fill locked days 12/15–12/17 from readouts.
2. **Retro #9 prep** (due ≈ 12/19): draft `retro_prep/2026-12-18_retro9_prep.md` on 12/18.
3. **Dec price/competitor scan refresh:** only if a copy claim needs it (11/28 scan stands).

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Pre-written text: re-pull every dated claim before pasting.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before ads work, `meta-modelling-and-planning.md` before any model, `meta-creative-build.md` before any brief, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools.
- Fab account 484578521394893, pixel 405755485775053 (day buckets = PST days; hourly works only in short ranges). Page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA `120254051672440572` (PAUSED 12/03); BC `120236222888610572` (5M/day, proven sets cap 94,250; 16 Fab Real sets at 113k; Adset013 `120254759731480572`, learning FAIL); Static Test 01 `120254733546200572` (**PAUSED by team 12/16 00:45**).
- Activity log can exceed tool output: pull to file, parse with jq (`extra_data` is a JSON string → `fromjson`).
- Locks BC (12/16 pull): 12/09 545417/11 · 12/10 461734/5 · 12/11 429674/2 · 12/12 212484/1 · 12/13 200761/1 · 12/14 115867/3 · 12/15 154561/2. Static 12/09–12/15 49,305 / 0. 013: 12/13 115720/1 · 12/14 73593/2 · 12/15 91275/2.

## Open loops (current state, one line each)
- Site (12/14 07:02 snapshot): Jakarta Pusat ×9, 800 ×1 (+ WA form ×1), "akan launching" ×1 → NOT MET, unchanged since 11/27. Ask #1 open since 11/13. WA script NOT sent.
- Log: last human edit 12/16 00:47 (Markus: Static Test 01 paused, 3 images added, inactive BC batch041 deleted); BC untouched. Before that 12/04 11:07.
- Retro #8 done 12/12 (next ≈ 12/19). c2 waits on lead value; no new ad-side asks unless the team ships a new spend lever or a trigger fires.
