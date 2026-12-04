# NOW — Fuku's working memory
_Last updated: 2026-12-04 19:01 WIB (19:00 poll: no edits since 13:00; BC part-day 221,787 / 3)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** criterion 1 **met**: window 11/28–12/03 Rp 937,755 / 16 = 58.6k *(calc)* (needs ≥ 12; worst case after 12/04 ≈ 70.7k). 7d 11/27–12/03 **Rp 1,067,001 / 18 = 59.3k ✅**, Rp 152k/day. Criterion 2 MISS (15% of leg) → 12/05 verdict + re-date message.
- **BC re-base (day 1 = 12/02):** Fab Real group cap-throttled; card `reports/2026-12-02_bc_restructure_read_card.md` (rule 4 comparative 12/09).
- **Static Test 01:** 12/03 Rp 5,343 / 0, throttled. Card `reports/2026-11-30_static_test01_read_card.md`.
- **PEIKIRA:** paused (campaign + 3 sets + 13 ads) by Markus 12/03 19:52. Spent Rp ~0/day before → no re-base. Watch for a reactivation only.
- **M-002 (P1):** weekly #5 12/07: skeleton + run sheet `fab_advertising/reports/weekly/2026-12-07.md` (R7 updated for the PEIKIRA pause).

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for "W1 W2 done", Kuningan answer.
2. **Polls:** 12/05 07:00 (12/04 polls done). Activity log by actor 1684366339 + 61594758338050. Kill rule 2 of the 12/02 card (≥ Rp 190k / 0 per set): skip the per-set pull while the whole BC campaign < 190k or has leads.
3. **12/05 07:00 readout:** lock 12/04 → full window 11/28–12/04. `c1_closeout.py --locked <7d> --w1 none --lever site --paste`; check "facts in every branch" by hand (PEIKIRA pause added 12/04). Rules `2026-12-05_criterion1_path.md`. Mention the 12/01 BC restructure + 12/03 PEIKIRA pause. Then retro #7 (last 11/28).
4. **"W1 W2 done" seen:** 6-step runbook at the top of `w1w2_lift_template.md`.

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **Post-12/05 one-line asks check:** `missions_candidates_post_1205.md` vs OUTBOX slots on 12/05 — not before.
2. **12/07 skeleton dry run** (quiet run 12/05–12/06): walk every ⟨…⟩ cell → run-sheet row; fill Known locks from each 07:00 readout.
3. **Weekly #5 R6 (047 line):** pre-set; apply on 12/07.

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Scripts/runbooks → `playbooks/fuku-scripts-and-runbooks.md`.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before ads work, `meta-modelling-and-planning.md` before any model, `meta-creative-build.md` before any brief, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools.
- Fab account 484578521394893, pixel 405755485775053. Page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA `120254051672440572` (PAUSED 12/03); BC `120236222888610572` (5M/day, caps 94,250; 16 Fab Real sets `1202547597314…–8…` at 113k); Static Test 01 `120254733546200572` (3M/day, caps 113k).
- Activity log can exceed tool output: pull to file, parse with jq (`extra_data` is a JSON string → `fromjson`).
- Locks (spend leads) BC: 11/27 127753 2 · 11/28 112717 2 · 11/29 183097 1 · 11/30 135373 0 · 12/01 151262 5 · 12/02 152553 6 · 12/03 187967 2. PEIKIRA: 11/28 14 · 11/29 66 · 11/30 97 · 12/01 0 · 12/02 0 · 12/03 38. Test: 11/30 0 · 12/01 4391 · 12/02 4837 · 12/03 5343 (0 leads). Window 11/28–12/03 = 937,755 / 16.

## Open loops (current state, one line each)
- 12/04 11:07 Markus (Power Editor) set 13 ads inside the 2 paused PEIKIRA sets (WAVE-PEIKIRA2, ADSET-3) to Inactive: follow-through of the 12/03 pause, Rp 0–215 7d → no re-base. 12/04 to 19:00: BC 221,787 / 3, Test 6,414 / 0, no edits 13:00→19:00. Window 11/28–12/04 projected 1,159,542 / 19 = 61.0k *(calc)*.
- W0 + both PEIKIRA asks resolved 12/04 (window over / campaign paused); none were applied.
- Site (12/03 07:0x curl, unchanged): Jakarta Pusat ×9, Kelapa Gading ×2, 800.000 ×3. WA script NOT sent. Ask #1 (W1+W2) open.
