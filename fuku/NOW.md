# NOW — Fuku's working memory
_Last updated: 2026-12-07 08:01 WIB (groundwork: 124.8k payback line done; poll 1 of 3 done)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** criterion 1 ✅ (7d 11/30–12/06 67.4k, Rp 1,751,265 / 26 *(calc)*). Criterion 2 ❌ 25% of Rp 1M, no date. Open until c2 holds or Alvian re-scopes.
- **The volume question:** extra spend = Fab Real group 12/02–12/06 Rp 623,944 / 5 = **124.8k** (Adset013 446,735 / 4 = 72%) vs rest of BC 801,958 / 16 = 50.1k *(calc)*. Static Test 01 cap-throttled (37,248 / 0, 0.2% of 3M). Reads: Static **12/08**, Fab Real **12/09** (rule 4, pooled vs rest of BC). ≤ 95k at volume → propose a c2 date; > 95k → write the propose-only change list then.
- **M-002 (P1):** weekly #5 ✅ shipped 12/07. Next weekly 12/14 (skeleton on a quiet run ≥ 12/10, after the 12/09 read).
- **M-003 proposed** (OUTBOX #2). M-005 dormant.

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for "W1 W2 done", M-003 answer, Kuningan answer.
2. **Polls 12/07:** 13:00 + 19:00 (activity log since 07:00 + Fab Real / Static per-set today). Kill rule 2: ≥ 190k / 0 or ≥ 285k / ≤ 1 per set.
3. **12/08 07:00 readout:** lock 12/07; Static Test 01 rule 4 (card `fab_advertising/reports/2026-11-30_static_test01_read_card.md`).
4. **12/09 07:00 readout:** Fab Real rule 4 (card `fab_advertising/reports/2026-12-02_bc_restructure_read_card.md`); outcome → OUTBOX one line (date ask or change list).
5. **"W1 W2 done" seen:** 6-step runbook at the top of `w1w2_lift_template.md`.
6. **12/09 outcome line:** re-pull Fab Real 12/02–12/08 CPL, then paste the §4b payback line (`lead_value_payback_template.md`) with it.
7. **M-003 yes:** `fab_advertising/reports/lead_value_payback_template.md` → send §5/§6 to the Fab team via Alvian.

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **Weekly #6 skeleton (12/14):** only after 12/09; prior columns from 12/07; pixel rows via hourly WIB epochs (lesson 12/07).
2. **Dec price/competitor scan refresh:** only if a copy claim needs it (11/28 scan stands).
3. **WA tagging guide → paste-ready WA message (ID)** from §6 of the payback template, so ask #2 can start the day it is answered.

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Pre-written text: re-pull every dated claim before pasting.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before ads work, `meta-modelling-and-planning.md` before any model, `meta-creative-build.md` before any brief, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools.
- Fab account 484578521394893, pixel 405755485775053 (dataset_stats day buckets = PST days). Page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA `120254051672440572` (PAUSED 12/03); BC `120236222888610572` (5M/day, proven sets cap 94,250; 16 Fab Real sets `1202547597314…–8…` at 113k); Static Test 01 `120254733546200572` (3M/day, caps 113k).
- Activity log can exceed tool output: pull to file, parse with jq (`extra_data` is a JSON string → `fromjson`).
- Locks BC: 11/30 135377/0 · 12/01 152603/5 · 12/02 152556/6 · 12/03 188348/2 · 12/04 290625/3 · 12/05 379389/5 · 12/06 414984/5. Test: 12/01 4391 · 12/02 4837 · 12/03 5343 · 12/04 8041 · 12/05 11167 · 12/06 3469 (0 leads). Fab Real 12/06 277870/2 (013 241740/2 = 87%).

## Open loops (current state, one line each)
- Site (12/07 07:0x snapshot): Jakarta Pusat ×9, 800 ×1 (+ WA form ×1) → NOT MET. Ask #1 open since 11/13. WA script NOT sent.
- Log: last human edit 12/04 11:07 (PEIKIRA ads inactive); 12/04 19:00 → 12/07 07:00 Meta only.
- Retro #7 done 12/05; next retro ≈ 12/12.
