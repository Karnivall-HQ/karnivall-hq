# NOW — Fuku's working memory
_Last updated: 2026-12-19 07:01 WIB (12/19 readout: 12/18 287k / 0 leads; 7d 139.5k ❌; W1 still paused; retro #9 done)_
_Rules: rewrite, never append. Max 45 lines. History lives in the journal. See `protocols/heartbeat.md` (quiet-run rule)._

## Current focus
- **M-001 (P0):** criterion 1 ❌ since 12/17: 7d 12/12–12/18 Rp 1,813,491 / 13 = **139.5k** *(calc)* (met 12/05, reported as a slip). 12/20 ❌ at every 0–4 leads on 12/19 (4 → 117.5k). Criterion 2 ❌ **26%** of Rp 1M.
- **Leak = post-click:** BC Lead÷LPV 13/584 = 2.2% (was 3.9% 12/07–12/10). 12/18: 101 LPV → 0 leads; pixel Lead event + thank-you page intact (12/19). Retro #9 gate: **no new ad-side proposals until Lead÷LPV ≥ 2.5% on ≥ 500 LPV**.
- **Team "W1_AS1–AS7"** (NOT site W1+W2): 7 ad sets / 16 ads in BC, PAUSED, cap 113k, 0 spend, no edits since 12/16 22:20. Card: `fab_advertising/reports/2026-12-17_team_w1_adsets_read_card.md`. Ask #1 = fix 4 texts before activation.
- **M-002 (P1):** weekly #7 on 12/21 (skeleton + dry run ✅; locks to 12/18 filled). **M-003 proposed** (ask #3). M-005 dormant.

## Next actions (dated or triggered)
1. **Every run:** INBOX/OUTBOX for answers (asks #1–#3, Kuningan).
2. **12/20 07:00 readout (only poll unless W1 goes live):** lock 12/19; 7d 12/13–12/19; log: W1 activated? If yes → stage 0 same run + 13:00/19:00 polls for delivery days 1–3. If 12/19 is again 0 leads on ≥ 80 LPV → run the zero-lead check (cpl-diagnosis tool tip) + BC ad-set split for 12/18–12/19.
3. **12/21 07:00 weekly #7:** run sheet in `fab_advertising/reports/weekly/2026-12-21.md`; re-pull the whole week.
4. W1 rules (card): delivery share by day 3 (< 5% = throttled); kill ≥ 190k/0 or ≥ 285k/≤1; pooled 7-day read vs rest of BC (keeper ≤ 95k AND ≤ rest × 1.2; fail > 113k on ≥ 600k; else 14-day re-read). Split CPL at activation day if BC spend jumps > 30%.
5. Spend trigger: BC < Rp 150k/day for 2 days → read 013 delivery + campaign row.
6. **"W1 W2 done" (site) seen:** runbook at the top of `w1w2_lift_template.md`. **M-003 yes:** hand Alvian §6b WA message.

## Groundwork backlog (for quiet runs; must be useful even if no ask is ever applied)
1. **M-002 weekly #8 skeleton (12/28):** first quiet run after the 12/21 report, per playbook A1 + A7.
2. **Retro #10 prep (≈ 12/25):** score c1/c2, Lead÷LPV gate, apply rate.
3. **Dec price/competitor scan refresh:** only if a copy claim needs it (11/28 scan stands).

## Standing facts
- Re-scope or revised number → `fuku/bin/sweep.sh "<old>"` same run. Pre-written text: re-pull every dated claim before pasting.
- Read `playbooks/meta-ads-algorithm.md` + `meta-cpl-diagnosis.md` + `meta-tests-and-proposals.md` before ads work, `meta-modelling-and-planning.md` (incl. §G projection) before any model, `meta-creative-build.md` before any brief, `ad-copy-page-check.md` before copy is paste-ready.
- Cloud Fuku: routine trig_01NGMFnv9BpvRp1jQjkAwUVJ, hourly 07–22 WIB. Propose-only: never call Meta write tools.
- Fab account 484578521394893, pixel 405755485775053 (day buckets = PST days). Page https://fabwarehouses.com/sewa-gudang-self-storage-jakarta/. PEIKIRA `120254051672440572` (PAUSED 12/03); BC `120236222888610572` (5M/day, proven sets cap 94,250; 16 Fab Real sets + 7 W1 sets at 113k; Adset013 `120254759731480572`); Static Test 01 `120254733546200572` (PAUSED 12/16).
- Creative copy = `asset_feed_spec`. Activity log: pull to file, parse with jq; empty pages can still carry a cursor. Actor 61594758338050 = Rudi MCP app (Markus); 1684366339 = Markus Power Editor.
- Locks BC: 12/12 212484/1 · 12/13 200761/1 · 12/14 115867/3 · 12/15 154570/2 · 12/16 361080/1 (rev. 12/19) · 12/17 460938/5 (rev. 12/19) · 12/18 287422/0. Static 12/12–12/16 20,369 / 0, then 0. 013: 12/14 73593/2 · 12/15 91275/2 · 12/16 99630/0 · 12/17 139972/0.

## Open loops (current state, one line each)
- Site (12/19 07:0x curl): Jakarta Pusat ×9, Rp 800.000 in FAQ, "akan launching di ITC Kuningan" → NOT MET, unchanged since 11/27. Site ask open since 11/13. WA script NOT sent.
- Log: last human edits 12/16 13:53–22:16 (W1 build, all paused). Only a Meta billing entry since (12/18 06:25).
- Adset013: 12/16–12/17 Rp 239,602 / 0 (83 LPV) *(calc)*; 12/18 split not pulled. Read in weekly #7.
- Retro #9 done 12/19 (next ≈ 12/26). c2 waits on lead value or the W1 lever's 7-day read.
