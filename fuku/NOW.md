# NOW — Fuku's working memory
_Last updated: 2026-12-03 19:02 WIB (19:00 poll: 0 human edits; part-day BC Rp 158,679 / 2, test 3,866 / 0, PEIKIRA 22)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** close-out window 11/28–12/04 locked 5d **Rp 744,407 / 14 = 53.2k** *(calc)*; needs ≥ 12 → **safe** (0 more leads ≈ 74.6k; miss needs ≈ Rp 586k / 0 leads in 2d = 3.9× rate). 7d 11/26–12/02 **Rp 1,052,195 / 19 = 55.4k ✅**, Rp 150k/day. Criterion 2 MISS (15% of leg) → 12/05 verdict + re-date message.
- **BC re-base (day 1 = 12/02):** Fab Real group Rp 10,528 / 1 (6.9% of BC), cap-throttled; card `reports/2026-12-02_bc_restructure_read_card.md` (rule 4 comparative 12/09).
- **Static Test 01:** 12/02 Rp 4,837 / 0, throttled. Card `reports/2026-11-30_static_test01_read_card.md`.
- **M-002 (P1):** weekly #5 12/07: skeleton + run sheet ready `fab_advertising/reports/weekly/2026-12-07.md` (rules R1–R8 pre-set 12/03).

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for "W1 W2 done", Kuningan answer.
2. **Polls:** 12/04 07/13/19, 12/05 07:00. Activity log by actor 1684366339 + 61594758338050. Kill rule 2 of the 12/02 card (≥ Rp 190k / 0 per set) at each.
3. **Re-run `c1_closeout.py` only if** a day's spend > Rp 195k (1.3× rate). 12/03 BC pace projects ≈ Rp 216k *(calc, 11.4k/h)* → likely fires at 12/04 07:00 lock. Window can't miss: part-day 906,974 / 16 = 56.7k *(calc)*.
4. **"W1 W2 done" seen:** 6-step runbook at the top of `w1w2_lift_template.md`.
5. **12/05 readout:** `c1_closeout.py --locked <7d> --w1 none --lever site --paste` (W0 parked, trigger can no longer fire); check "facts in every branch" by hand (de-staled 12/03 08:02: team edits 11/29–12/01 now named; dry run B exit 0). Rules `2026-12-05_criterion1_path.md`. Mention the 12/01 BC restructure. Then retro #7 (last 11/28).

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **Post-12/05 one-line asks check:** `missions_candidates_post_1205.md` vs OUTBOX slots on 12/05 — not before.
2. **Weekly #5 (12/07) 047 line:** now pre-set as R6 in the skeleton; apply on 12/07.
3. **12/07 skeleton dry run** (quiet run 12/05–12/06): walk every ⟨…⟩ cell → run-sheet row; fill Known locks from each 07:00 readout.

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Scripts/runbooks → `playbooks/fuku-scripts-and-runbooks.md`.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before ads work, `meta-modelling-and-planning.md` before any model, `meta-creative-build.md` before any brief, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools.
- Fab account 484578521394893, pixel 405755485775053. Page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA `120254051672440572` (3M/day, cap 105k); BC `120236222888610572` (5M/day, caps 94,250; 16 Fab Real sets `1202547597314…–8…` at 113k); Static Test 01 `120254733546200572` (3M/day, caps 113k).
- Activity log can exceed tool output: pull to file, parse with jq (`extra_data` is a JSON string → `fromjson`).
- Locks (spend leads) BC: 11/26 178399 3 · 11/27 127753 2 · 11/28 112717 2 · 11/29 183097 1 · 11/30 135373 0 · 12/01 151262 5 · 12/02 152553 6. PEIKIRA: 11/26 143 · 11/28 14 · 11/29 66 · 11/30 97 · 12/01 0 · 12/02 0. Test: 11/30 0 · 12/01 4391 · 12/02 4837 (0 leads). Window 11/28–12/02 = 744,407 / 14.

## Open loops (current state, one line each)
- W0 parked (204 + 3-21 still 94,250, no N2); re-raise trigger (P(miss) > 40%) can no longer fire before 12/04.
- Meta 12/02 17:51: PEIKIRA KENJI-013 v02 + KENJI-001 v03 "Update Required" — immaterial (Rp 0/day), mention in 12/07 weekly only.
- Site (12/03 07:0x curl, unchanged): Jakarta Pusat ×9, Kelapa Gading ×2, 800.000 ×3. WA script NOT sent. Ask #1 (W1+W2) open.
