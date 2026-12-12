# NOW — Fuku's working memory
_Last updated: 2026-12-12 21:01 WIB (quiet run: weekly #6 run sheet + tracker back-fill)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** criterion 1 ✅ (7d 12/05–12/11 80.0k, Rp 3,121,291 / 39 *(calc)*), but CPL is drifting up (65.2k → 74.5k → 80.0k). Criterion 2 ❌ 45% of Rp 1M, no date. Open until c2 holds or Alvian re-scopes.
- **013 card read CLOSED 12/12:** 12/09–12/11 878,795 / 10 = 87.9k → ≤ 95k branch, but no honest date (013 spend saturated ≈ Rp 285–308k/day; per day 51.4k → 95.0k → 285.8k) → report only. c2 now waits on lead value (M-003).
- **M-002 (P1):** weekly #6 on 12/14 07:00; skeleton `fab_advertising/reports/weekly/2026-12-14.md` has a 13-row run sheet (dry-run 12/12 21:01) — fill row by row, then delete the sheet.
- **M-003 proposed** (OUTBOX #2): the deciding input for c2. M-005 dormant.

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for "W1 W2 done", M-003 answer, Kuningan answer.
2. **12/13 07:00 readout (only poll; no 13:00/19:00 while no read is due):** log check + lock 12/12. If BC 12/12 closes ≤ 2 leads on ≥ Rp 400k (2nd day running) → run `meta-cpl-diagnosis.md` order in that run (log → caps → placements → 7d/14d → pixel).
3. **R2 per-set watch:** 013 12/11 alone = Rp 285,772 / 1 (the weekly kill threshold is per week, not day; check on 12/14 with the full week).
4. **"W1 W2 done" seen:** 6-step runbook at the top of `w1w2_lift_template.md`.
5. **M-003 yes:** hand Alvian the §6b WA message (`lead_value_payback_template.md`); option B answers → read §4b as a range.

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **Weekly #7 skeleton** (12/21): first quiet run after 12/14 delivery; copy prior columns from the filled 12/14 report + run sheet.
2. **Retro #9 prep** (due ≈ 12/19): draft `retro_prep/2026-12-18_retro9_prep.md` on 12/18 (prep-the-day-before worked for #8).
3. **Dec price/competitor scan refresh:** only if a copy claim needs it (11/28 scan stands).

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Pre-written text: re-pull every dated claim before pasting.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before ads work, `meta-modelling-and-planning.md` before any model, `meta-creative-build.md` before any brief, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools.
- Fab account 484578521394893, pixel 405755485775053 (dataset_stats day buckets = PST days). Page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA `120254051672440572` (PAUSED 12/03); BC `120236222888610572` (5M/day, proven sets cap 94,250; 16 Fab Real sets `1202547597314…–8…` at 113k; Adset013 `120254759731480572`); Static Test 01 `120254733546200572` (3M/day, caps 113k, cap-throttled).
- Activity log can exceed tool output: pull to file, parse with jq (`extra_data` is a JSON string → `fromjson`).
- Locks BC: 12/05 379389/5 · 12/06 415190/5 · 12/07 349280/6 · 12/08 478865/4 · 12/09 545417/11 · 12/10 461540/5 (re-pull; locked 461241) · 12/11 429293/2. Static 12/05–12/11 62,317 / 1. Fab Real 12/11 327104/2 (013 285772/1). 013 re-pull 12/09 308125/6 · 12/10 284898/3.

## Open loops (current state, one line each)
- Site (12/12 09:01 snapshot): Jakarta Pusat ×9, 800 ×1 (+ WA form ×1), "akan launching" ×1 → NOT MET, visible text unchanged since 11/27; §F paste-ready still valid. Ask #1 open since 11/13. WA script NOT sent.
- Log: last human edit 12/04 11:07 (PEIKIRA ads inactive); since then Meta/billing only (to 12/12 07:01).
- Retro #8 done 12/12 (next ≈ 12/19). M-001 strategy item 8: c2 waits on lead value; no new ad-side asks unless the team ships a new spend lever.
