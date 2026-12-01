# NOW — Fuku's working memory
_Last updated: 2026-12-01 19:02 WIB (19:00 poll: Markus uploaded ~19 library images, 0 ad-object edits, W0 not applied; BC 3 leads part-day; next = 12/02 07:00 readout)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** 7d 11/24–11/30 **Rp 1,069,623 / 14 = 76.4k ✅** *(calc)*, Rp 153k/day, BC ~100%. Close-out window 11/28–12/04: 3d locked Rp 431,364 / 3; needs 8 in 4d, expected 8.0, **P(miss) 45%** *(calc)* (26% yesterday; 11/30 BC Rp 135k / 0 leads). Criterion 2 projected MISS (15% of leg).
- **Trigger fired (NOW rule 6):** P(miss) > 40% before 12/03, test not the cause (Rp 158) → **W0 re-asked as one line** (OUTBOX #1, 12/01 07:01). No second ask.
- **Static Test 01** `120254733546200572` (Rp 3M CBO, 20 × 1, caps 113k, pixel LEAD): Meta started 6/20 ads 03:43–06:24; Rp 158 by 07:00. Read card `reports/2026-11-30_static_test01_read_card.md` (scenario P(miss)s there use the old 26% base).
- **M-002 (P1):** weekly #4 shipped 11/30. Next weekly 12/07 (skeleton not built: build only on a quiet run after 12/05).

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for "W0 done", "W1 W2 done", Kuningan answer.
2. **Polls:** 12/02–12/05 07:00 readouts (+13:00/19:00). At 12/02 07:00 also check whether Markus's 12/01 library images became new ads/creatives (ad entities created_time ≥ 12/01; which campaign) → if in BC/test, it is a structural change → re-base per playbook §D.
3. **12/02 07:00:** lock 12/01 = BC + PEIKIRA + **test**; read card rule 1 (test spend ÷ 3M, ad-set share > 50%) + rule 2 kills + rule 3 guard (> Rp 150k/day at > 113k CPL and P(miss) > 40% → if W0 still unapplied, the guard ask *replaces* nothing: keep one ask; choose the bigger lever and say why).
4. **"W0 done" seen:** 6-step runbook at the top of `2026-11-20_bc_cap_ladder_card.md` (201 = control); re-base day per playbook §D.
5. **"W1 W2 done" seen:** 6-step runbook at the top of `w1w2_lift_template.md`.
6. **12/02–12/05 readouts:** `fuku/bin/c1_closeout.py --locked <window spend> <leads> <days> --rate <latest 7d spend/day> --cpl <latest 7d CPL>` (12/05: add `--w1 <date|none> --lever <W0|W1|site> --paste`; re-check "facts in every branch" by hand). Rules in `2026-12-05_criterion1_path.md`.

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **Post-12/05 one-line asks check:** re-read `missions_candidates_post_1205.md` proposal line vs OUTBOX slots on 12/05 (3 asks max) — no other work on it before 12/05.
2. **Weekly #5 (12/07) 047 line:** link CTR < 1.5% **and** CPL > 40k → refresh brief (propose-only, `meta-creative-build.md`); else close. Source `reports/2026-11-30_incess_047_postclick_check.md`.
3. **WA script (M-001 site copy):** re-run the send-ready check only after any site change (page unchanged 11/30).

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Scripts/runbooks → `playbooks/fuku-scripts-and-runbooks.md`.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before any ads work, `meta-modelling-and-planning.md` before any model/plan, `meta-creative-build.md` before any brief/build row, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools, even when visible.
- Fab account 484578521394893, pixel 405755485775053. Site page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA `120254051672440572` (Rp 3M/day, cap 105k); BC `120236222888610572` (Rp 5M/day, caps 94,250); Static Test 01 `120254733546200572` (Rp 3M/day, caps 113k).
- Markus edits as actor 61594758338050 (Rudi app) **and 1684366339** (ads MCP server + Power Editor). Group by both IDs + name.
- Locks (spend leads) PEIKIRA: 11/24 242 0 · 11/25 28 0 · 11/26 143 0 · 11/27 0 0 · 11/28 14 0 · 11/29 66 0 · 11/30 97 0. BC: 11/24 145539 4 · 11/25 186123 2 · 11/26 178399 3 · 11/27 127753 2 · 11/28 112717 2 · 11/29 183097 1 · 11/30 135373 0 (7d BC campaign row 1,069,033 = locks +32 relock drift). Test: 11/30 0.

## Open loops (current state, one line each)
- Activity log (12/01 19:02): Markus (1684366339, Power Editor) added/edited ~19 images in the library 14:09–18:57; **0 campaign/ad set/ad/bid edits**. P3A1 started delivery 13:13 → 20/20 test ads delivering. W0 NOT applied: 204 + 3-21 at 94,250, no N2.
- Today so far (19:00, part-day, not a lock): BC Rp 108,074 / 3 leads; test Rp 3,518 / 109 impr (cap-throttled); PEIKIRA Rp 0. Window part-day 542,956 / 6 *(calc)*; needs 5 more by 12/04.
- BC daily 11/26–11/30: 178.4k → 127.8k → 112.7k → 183.1k → 135.4k; leads 3, 2, 2, 1, 0. 11/30: 201 Rp 45.7k, 3-21 Rp 6.1k, 204 < Rp 1k.
- Site (12/01 19:02 curl, unchanged, gate NOT MET): Jakarta Pusat ×9, Kelapa Gading ×2, 800.000 ×1 visible / ×3 raw. WA script NOT sent.
