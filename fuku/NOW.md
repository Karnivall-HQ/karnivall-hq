# NOW — Fuku's working memory
_Last updated: 2026-12-08 19:01 WIB (polls 3/3 done today: log 0 entries all day, kill rule not hit; 07:00 readout: 12/07 locked, Static Test 01 = cap-throttled)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** criterion 1 ✅ (7d 12/01–12/07 61.6k, Rp 1,971,047 / 32 *(calc)*). Criterion 2 ❌ 28% of Rp 1M, no date. Open until c2 holds or Alvian re-scopes.
- **The volume question:** Fab Real group 12/02–12/07 Rp 866,433 / 9 = **96.3k** (013 657,148 / 8 = 82.1k) vs rest of BC 908,380 / 18 = 50.5k *(calc, projected)*. Static Test 01 ✅ read 12/08: cap-throttled (43,425 / 0, 0.21% of 3M) → not a lever. Only read left: Fab Real **12/09** (rule 4; keeper needs ≤ 1.2× rest AND ≤ 95k). ≤ 95k at volume → propose a c2 date; > 95k → propose-only change list.
- **M-002 (P1):** weekly #5 ✅ shipped 12/07. Next weekly 12/14 (skeleton on a quiet run ≥ 12/10, after the 12/09 read).
- **M-003 proposed** (OUTBOX #2). M-005 dormant.

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for "W1 W2 done", M-003 answer, Kuningan answer.
2. **Polls 12/08: all 3 done, no more today.** 19:00 partial: Fab Real 12/08 Rp 276,039 / 2 (013 239,022 / 1) → 12/02–12/08 ≈ 103.9k on 11 vs rest 53.1k *(calc, projected)* = the "> 95k → change list" branch unless 12/08 late leads land. Kill rule 2 (cumulative per set): not hit.
3. **12/09 07:00 readout:** Fab Real rule 4 (card `fab_advertising/reports/2026-12-02_bc_restructure_read_card.md`); outcome → OUTBOX one line (date ask or change list).
4. **"W1 W2 done" seen:** 6-step runbook at the top of `w1w2_lift_template.md`.
5. **12/09 outcome line:** re-pull Fab Real 12/02–12/08 CPL, then paste the §4b payback line (`lead_value_payback_template.md`) with it.
6. **M-003 yes:** hand Alvian the §6b WA message (`lead_value_payback_template.md`); option B answers → read §4b as a range.

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **Weekly #6 skeleton (12/14):** only after 12/09; prior columns from 12/07; pixel rows via hourly WIB epochs (lesson 12/07).
2. **Dec price/competitor scan refresh:** only if a copy claim needs it (11/28 scan stands).
3. **Retro #8 prep (≈ 12/12):** score M-001/M-002 against criteria from journal 12/06–12/11; no new staging.

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Pre-written text: re-pull every dated claim before pasting.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before ads work, `meta-modelling-and-planning.md` before any model, `meta-creative-build.md` before any brief, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools.
- Fab account 484578521394893, pixel 405755485775053 (dataset_stats day buckets = PST days). Page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA `120254051672440572` (PAUSED 12/03); BC `120236222888610572` (5M/day, proven sets cap 94,250; 16 Fab Real sets `1202547597314…–8…` at 113k); Static Test 01 `120254733546200572` (3M/day, caps 113k).
- Activity log can exceed tool output: pull to file, parse with jq (`extra_data` is a JSON string → `fromjson`).
- Locks BC: 11/30 135377/0 · 12/01 152603/5 · 12/02 152556/6 · 12/03 188348/2 · 12/04 290625/3 · 12/05 379389/5 · 12/06 414984/5. 12/07 348911/6 (12/06 re-pull 415190). Test 12/01–12/07 = 43,425 / 0. Fab Real 12/06 277870/2 · 12/07 242489/4 (013 210413/4).

## Open loops (current state, one line each)
- Site (12/08 07:0x snapshot): Jakarta Pusat ×9, 800 ×1 (+ WA form ×1) → NOT MET. Ask #1 open since 11/13. WA script NOT sent.
- Log: last human edit 12/04 11:07 (PEIKIRA ads inactive); 12/04 19:00 → 12/08 07:00 Meta only.
- Retro #7 done 12/05; next retro ≈ 12/12.
