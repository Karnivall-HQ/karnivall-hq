# NOW — Fuku's working memory
_Last updated: 2026-11-30 19:01 WIB (19:00 poll: **structural change**: Markus' Static Test 01 starts 12/01 00:00; next = 12/01 07:00 readout; retro ≈ 12/05)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** 7d 11/23–11/29 **Rp 1,101,040 / 15 = 73.4k ✅** *(calc)*, Rp 157k/day, BC 99.9%. Close-out window 11/28–12/04: 2d locked Rp 295,894 / 3; needs 9 in 5d, expected 10.7, **P(miss) 26%** *(calc)* (was 5%). Model 73.3k OK, LWD 12/03. Criterion 2 projected MISS (15% of leg).
- **NEW 11/30: "FAB | Bid Cap | Static Test 01"** `120254733546200572` (team-built, Rp 3M/day CBO, 20 ad sets × 1 ad, caps 113k, pixel LEAD, start 12/01 00:00). Inside the c1 window: P(miss) 26% → 33% at Rp 100k/day / 113k CPL, 53% at 300k/day *(calc)*. Read card + guard: `reports/2026-11-30_static_test01_read_card.md`. OUTBOX [RISK], no ask.
- **Volume lever asked:** OUTBOX #1 = BC W0 (204 + 3-21 → 105k + N2), dated line 11/30. Week: 204 Rp 16,373 / 0, 3-21 Rp 41,586 / 1, 201 Rp 426,446 / 7 (38.8% of BC). 8-wk CPL ÷ cap 0.58 / 0.63 / 0.59 *(calc)*.
- **M-002 (P1):** weekly #4 shipped 07:02. Incess 33.8k → R2 + R7 CLOSED; watch 047 38.6k (09:02: pre-click CTR softening, post-click up, CPL −3.6% WoW, not page/fatigue), 030 47.0k (9 leads). Next weekly 12/07 (skeleton not built: build only on a quiet run after 12/05).

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for "W0 done", "W1 W2 done", Kuningan answer.
2. **Polls:** 12/01–12/05 07:00 readouts (+13:00/19:00 polls). **Re-base day 12/01** (playbook §D): locks = BC + PEIKIRA + Static Test 01 from 12/01; 12/02 07:00 = read card rule 1 (delivery: spend ÷ 3M, ad-set share) + rule 3 guard.
3. **"W1 W2 done" seen:** 6-step runbook at the top of `w1w2_lift_template.md`.
4. **"W0 done" seen in the log:** 6-step runbook at the top of `2026-11-20_bc_cap_ladder_card.md` (201 = control).
5. **12/01–12/05 07:00 readouts:** lock the day (account total incl. the test), then `fuku/bin/c1_closeout.py --locked <window spend> <leads> <days> --rate <latest 7d spend/day> --cpl <latest 7d CPL>` (12/05: add `--w1 <date|none> --lever <W0|W1|site> --paste`; re-check the "facts in every branch" list by hand). Rules in `2026-12-05_criterion1_path.md`.
6. **If P(miss) > 40% at any readout before 12/03:** if the test caused it (read card rule 3) → one-line ask "test CBO → Rp 100k/day until 12/05"; else one-line W0 re-ask with the P(miss) number. One ask, not both.

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **Post-12/05 one-line asks check:** re-read `missions_candidates_post_1205.md` proposal line vs OUTBOX slots on 12/05 (3 asks max) — no other work on it before 12/05.
2. **Weekly #5 (12/07) 047 line:** link CTR < 1.5% **and** CPL > 40k → refresh brief (propose-only, `meta-creative-build.md`); else close. Source `reports/2026-11-30_incess_047_postclick_check.md`.
3. **WA script (M-001 site copy):** re-run the send-ready check only after any site change (page unchanged 11/30 07:02).

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Scripts/runbooks → `playbooks/fuku-scripts-and-runbooks.md`.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before any ads work, `meta-modelling-and-planning.md` before any model/plan, `meta-creative-build.md` before any brief/build row, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools, even when visible.
- Fab account 484578521394893, pixel 405755485775053. Site page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA campaign `120254051672440572` (Rp 3M/day, bid cap 105k); control `120254051672430572`; PEIKIRA2 `120254276298070572`; ADSET-3 `120254400251570572`; Ad015 `120254063163810572`; BC campaign `120236222888610572` (Rp 5M/day, caps 94,250).
- Markus (team) edits the Fab account as actor 61594758338050 (Rudi MCP app) **and 1684366339** (ads MCP server + Power Editor, 11/30). Group by both IDs.
- Locks PEIKIRA: 11/22 208 0 · 11/23 650 0 · 11/24 242 0 · 11/25 28 0 · 11/26 143 0 · 11/27 0 0 · 11/28 14 0 · 11/29 66 0. BC: 11/22 96167 3 · 11/23 166269 1 · 11/24 145539 4 · 11/25 186123 2 · 11/26 178399 3 (relocked +193) · 11/27 127753 2 (relocked +211) · 11/28 112717 2 (relocked +4) · 11/29 183097 1. Model: `--peik 1143 0 --peik-cpl 190609 --bc 1099897 15 --p2 924806 8 --budget 66 --cap-throttled`.

## Open loops (current state, one line each)
- Activity log (11/30 19:01): Markus built Static Test 01, 16:58–18:57 WIB (465 entries); old campaigns untouched. W0 NOT applied. BC caps 94,250, PEIKIRA 105k, test 113k; all ACTIVE. Today by 19:00: BC Rp 114,609 / 0, PEIKIRA Rp 2.
- BC daily 11/26–11/29: 178.4k → 127.8k → 112.7k → 183.1k: slide reversed on spend, but 1 lead on 11/29. CPL drift 59.7k → 73.4k in one day of window roll *(calc)*.
- Site (11/30 snapshot `--no-save`, unchanged, gate NOT MET): Jakarta Pusat ×9, Kelapa Gading ×2, 800.000 ×1 visible / ×3 raw, akan launching ×1 / ×3. WA script NOT sent.
- Pixel Form÷VC drop 11/23–11/29 = noise + lighter traffic, NOT a page leak (forms 28 → 24, VC web +17%, z 1.15) *(calc)*: `reports/2026-11-30_pixel_form_vc_split.md`.
