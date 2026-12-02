# NOW — Fuku's working memory
_Last updated: 2026-12-02 13:01 WIB (13:00 poll: 0 human edits since 07:00; BC Rp 83,511 / 3 part-day; Fab Real group Rp 6,306 = cap-throttled; next = 19:00 poll)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** 7d 11/25–12/01 **Rp 1,079,615 / 15 = 72.0k ✅** *(calc)*, Rp 154k/day. Close-out window 11/28–12/04: 4d locked Rp 587,017 / 8; needs 4 in 3d, expected 6.4, **P(miss) 12%** *(calc)* (45% yesterday). Criterion 2 projected MISS (15% of leg).
- **BC re-base day 1 (12/02):** Markus 12/01 20:55–21:14 deleted 35 tail sets (Rp 27,399 / 0 in 7d, 2.5%) + added 16 "Fab Real" sets at cap 113k inside BC. Card: `reports/2026-12-02_bc_restructure_read_card.md`.
- **Static Test 01** day 1 Rp 4,391 / 0 (0.15% of 3M) = cap-throttled. Card `reports/2026-11-30_static_test01_read_card.md`.
- **M-002 (P1):** next weekly 12/07 (skeleton only on a quiet run after 12/05).

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for "W1 W2 done", Kuningan answer, any reply on W0.
2. **Polls:** 19:00 today; 12/03–12/05 07:00 readouts (+13:00/19:00). Group activity log by actor 1684366339 + 61594758338050.
3. **12/03 07:00:** lock 12/02 = BC + PEIKIRA + test. Fab Real group (16 sets) read rules 1–3 of the 12/02 card + test card rules 2–3. `c1_closeout.py --locked <4d+12/02> <leads> 5 --rate <latest 7d/day> --cpl <latest 7d>`. P(miss) > 40% → re-raise W0 as one line (parked in OUTBOX), unless the Fab Real guard fired (then the bigger lever only, one ask).
4. **"W1 W2 done" seen:** 6-step runbook at the top of `w1w2_lift_template.md`.
5. **12/05 readout:** `c1_closeout.py ... --w1 <date|none> --lever <W0|W1|site> --paste` (W0 is parked, still the open lever name); re-check "facts in every branch" by hand. Rules in `2026-12-05_criterion1_path.md`. Mention the 12/01 BC restructure in the verdict.

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **Post-12/05 one-line asks check:** re-read `missions_candidates_post_1205.md` vs OUTBOX slots on 12/05 — no work on it before 12/05.
2. **Weekly #5 (12/07) 047 line:** link CTR < 1.5% **and** CPL > 40k → refresh brief (propose-only); else close. Source `reports/2026-11-30_incess_047_postclick_check.md`.
3. **WA script:** re-run the send-ready check only after any site change (page unchanged 12/02 07:0x curl).

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Scripts/runbooks → `playbooks/fuku-scripts-and-runbooks.md`.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before ads work, `meta-modelling-and-planning.md` before any model, `meta-creative-build.md` before any brief, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools.
- Fab account 484578521394893, pixel 405755485775053. Page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA `120254051672440572` (3M/day, cap 105k); BC `120236222888610572` (5M/day, caps 94,250; 16 Fab Real sets `1202547597314…–8…` at 113k); Static Test 01 `120254733546200572` (3M/day, caps 113k).
- Activity log 12/01 19:00→07:00 is > 100k chars: pull to file, parse with jq (`extra_data` is a JSON string → `fromjson`).
- Locks (spend leads) BC: 11/25 186123 2 · 11/26 178399 3 · 11/27 127753 2 · 11/28 112717 2 · 11/29 183097 1 · 11/30 135373 0 · 12/01 151262 5 (7d row 1,074,876 = locks +152 drift). PEIKIRA: 11/25 28 · 11/26 143 · 11/28 14 · 11/29 66 · 11/30 97 · 12/01 0 (all 0 leads). Test: 11/30 0 · 12/01 4391 0.

## Open loops (current state, one line each)
- W0 parked 12/02 (trigger gone). 204 + 3-21 still at 94,250, no N2. 082 cap 72,500 → 94,250 (12/01, Markus).
- Today by 13:00 (part-day): BC Rp 83,511 / **3** (Fab Real group Rp 6,306 / 0, 7.6% of BC *(calc)*, max set Rp 1,254); test Rp 2,289 / 0; PEIKIRA 0. If 12/02 locks ≥ 3, close-out needs ≤ 1 in 12/03–12/04.
- Site (12/02 07:0x curl, unchanged): Jakarta Pusat ×9, Kelapa Gading ×2, 800.000 ×3 raw. WA script NOT sent. Ask #1 (W1+W2) open.
