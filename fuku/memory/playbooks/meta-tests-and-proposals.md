# Playbook: designing, reading and proposing Meta ad tests
_Created in Retro #2 (2026-11-11) from 16 lessons (11/06–11/11, M-001 + M-002). Pairs with `meta-ads-algorithm.md` (how delivery works) and `meta-cpl-diagnosis.md` (where CPL leaks)._

## When to use
Any new ad, ad set, creative wave, bid-cap or structure change that Fuku proposes, and every re-ask of a parked proposal.

## A. Before the test: write the read rules first
1. **Project spend per unit for the read window** before choosing a lead threshold. At Fab (≈ Rp 150k/day in the control ad set), 3 new ads get ≈ Rp 105k each in 7 days *(calc)*: "≥ 2 leads by day 7" can't be read. Use staged reads (delivery → early kill → verdict) and judge the pooled format before the per-ad angle. Template: `fab_advertising/reports/wave1_read_template.md`.
2. **Kill rules are spend multiples of target CPL, not bare lead counts.** E.g. pause at ≥ 2× target with 0 leads (P = 13.5% if it were on target, calc) or ≥ 3× with ≤ 1. One lead is noise and disarms a lead-count rule.
3. **Add one comparative rule** (test vs control, same window) next to the absolute ones. It survives a single good day.
4. **Shared budget (CBO):** a new ad set can take 78% of spend on day 2 (PEIKIRA2, 11/06). Check spend *share* daily; a share threshold can trip before the read date. New *ads* in an ad set with one dominant ad can starve instead (Ad007: Rp 1,487 in 7d). Check both directions.
5. **Evaluate lead thresholds on full-day data** (first readout after 07:00 WIB), never intraday.
6. **Check the detectable effect before promising a funnel read.** Compute z for the hoped-for lift at the real weekly volume. Fab pixel (~1,300 VC/wk, base 3.72%): +1pt is readable in 7 d, +0.5pt needs ~14 d (11/11). Pin one stats call (aggregation) for before and after: different aggregations give different counts.
7. Write all of it into the pre-stage doc **before** the read date, then apply it as written.
8. **Readability floor + L = 0 row.** Spend < 3 × baseline CPL → judge volume only; dry-run every lead count L, incl. 0 (11/16: one extra lead flipped "undo" to "no ask" at Rp 180k). Every comparative/guard CPL rule also gets a spend floor (the kill line, 2× target) before a 0-lead side counts: CPL = ∞ on day 1 fires falsely (`bc_ladder_read.py`, 11/20). (Retro #5)
9. **Size the probe to reach its own floor.** Projected 7d spend ≥ the kill/verdict floor; if one object can't (BC204 at Rp 2k/day), pool every object passing the same gate and read the group with one comparative rule (BC ladder: 4 ad sets, 33 leads pooled, 11/20). (Retro #5)
10. **Flag-line maxima/minima use only weeks with ≥ 10 leads**, and the line says so (047's 8-wk max was a 3-lead week that would never fire, 11/20). (Retro #5)
11. **Pixel before/after reads: baseline and test window come from the same `ads_get_dataset_stats` call;** day counts are revised up after the day ends (+8% VC / +13% Lead on 11/16–11/22 between 11/23 and 11/27). Windows < 3 days old are provisional. (Retro #6)
12. **Low lead counts → read as a lead-count line + P(miss).** When a CPL target sits on < 20 leads, convert it to "≥ N leads at projected spend" and report the Poisson miss chance next to the point forecast (11/27: 72.8k "OK" was really P(miss) 17%). Script: `fuku/bin/c1_closeout.py`. (Retro #6)

## B. Reading the account before claiming a trend
- **Split by campaign first** when 2+ campaigns spend: account totals hide mix shifts (11/06: "CPM +16%" was spend moving from cheap BC to PEIKIRA).
- **Compare a stage week-over-week**, not its absolute level, before blaming it (post-click improved 3.0 → 3.8% while CPL rose).
- **≥ 8 weekly rows** before calling a one-week CPL jump a decline. A sawtooth with flat CTR/CPM/freq is judged on 2-week blocks; the trend tool's single-period "BAD" is noise.
- **Capacity:** the highest spend an engine ever held at target CPL in its 8-week history is its ceiling on current creative; the gap above it is a creative problem, not a budget one (Fab: Rp 919k/day week cost 201k/lead).
- **CPL up with flat or rising CTR = post-click problem** (page/offer mismatch), not creative fatigue; a CTR fatigue rule never fires on it (Ad015 11/14: CPL 114.5k → 166.1k, CTR 1.4% → 2.3%). Pair the ad fix with the page fix in the ask. (Retro #3)
- **One ad > 80% of an ad set's spend = no backup.** The hedge is new creative; write CTR/CPL/freq triggers before fatigue shows.
- **A spend jump at unchanged settings is "pending", not "swing",** until the next full day confirms it (BC 11/23 → 11/24 was a 2-day rise). When a capped ad set rises on its own, add it as a caveat on any open cap-raise ask the same run. (Retro #6)
- **Spend up > 30% WoW → split CPL into "what was there before" vs "what added the spend"** before calling the week good: an improving account CPL can hide a costly new block (12/07: 67.4k = rest of BC 50.1k + Fab Real 124.8k). (Retro #8)

## C. Writing a proposal
- **A budget step is a lever only when the budget binds.** Check 3-day spend ÷ budget first; < 90% → no budget ask, name the real limiter (cap or creatives). Under a cap spend is set by the cap (PEIKIRA 11/15: 5.1% of 3M; BC 11/05: 1.4% of 5M). (Retro #4)
- **Undo lists name the exact pre-change state from the log** (`old_value`), pulled when drafting, translated into Ads Manager words ("Automatically bid for…" → "Highest volume"); flag anything INFERRED. (Retro #4)
- **Model a structural ask on each criterion separately** and state the trade in the ask (see `meta-modelling-and-planning.md` A5). (Retro #5)
- **Sort levers:** "adds volume at ~target CPL" (cap raises, budget) vs "lowers CPL on current spend" (site conversion, cheaper creative). For a CPL gate push the second kind; for a scale gate the first.
- **Bid caps:** pull ≥ 8 weekly rows + the bid-category activity log; spend can swing −30% at a fixed cap from the auction alone. Raise only ad sets with CPL ÷ cap < ~0.85, with a raised-vs-untouched comparative rule. Never write a cap or scale proposal on < 8 weekly rows; a first diagnosis version is a hypothesis until re-pulled on the full window (item 4: 30d ratio 0.889 → 8-wk 1.02, 11/12).
- **Copy consistency:** join `ads_get_ad_entities` (spend > 0, creative_id) with `ads_get_creatives` and size by spend share; an Ad Library sample undercounts (8 vs all 59).
- **Build specs:** see `meta-creative-build.md` §B for build rows. Read the reference ad's creative settings (CTA, IG account, Advantage+ text translation / cv_transformation) and state which to copy and which to turn off; they can alter sticker copy and the raw-photo look (11/12).
- **Competitors:** Ad Library tells *who* advertises and how often; their website tells the offer. Comparison copy claims only checked differences.
- **Creative briefs:** view the top winner at full size first and copy its *subject*; size the ask to what it needed (Image087 = home clutter, no warehouse).
- **Check the structure before naming the cut unit:** pull ads-per-ad-set before writing a per-ad rule (3 of 4 Incess picks run one ad → the unit is the ad set). (Retro #6)

## D. Re-asking and following up
- **Before re-raising a parked ask, re-pull the same breakdown on the latest 7d** and recompute "CPL without it". If the gain is gone, retire the ask (IG Stories, 11/11).
- **For a "pause the losers" ask, also check the losers' 7d spend share.** In CBO, Meta often starves 0-lead ads within a week; if they're < 5% of the parent's 7d spend, the pause has ~0 CPL effect, so retire it as an ask (BC tail 11/11: Rp 22.7k/day; PEIKIRA item 5 11/11: 0.9%).
- **When the team ships something on its own** (new ad set in the activity log): write its read card (kill + comparative + verdict + break-even, see `meta-modelling-and-planning.md` §B) and its page check the same run, then re-frame open asks around what shipped instead of repeating them (ADSET-3, 11/13).
- **Look before asking what an asset *is*.** `ads_get_ad_images` + download answered "are these the new photos?" in one run (11/15: facility photos, not the shoot). Ask Alvian only what can't be seen (e.g. "is the site open?"). (Retro #4)
- **When the team applies a partial version**, measure where the money went at the next readout and shrink or drop the ask instead of repeating it (ad 006 pause, 11/09–11/10).
- Stalled > 24h → one-line yes/no re-ask (CLAUDE.md Evolving rule); one push notification per re-ask per day.
- **Before re-asking a bid-cap change, check it per ad set:** each row's 7d Rp/day and CPL ÷ cap. Drop a row whose spend jumped ≥ 3× at the same cap or whose CPL ÷ cap < 0.6 while it spends: the cap no longer binds there (BC201, 11/26). A campaign-level "spends 2–4% of budget" test is not enough. (Retro #6)

- D-retro7a. Small-count close-outs (< 20 leads) swing on one window roll (59.7k → 73.4k, P(miss) 5% → 26% in a day): carry a P(miss) line, never "on track", and pre-set a re-ask trigger **plus** its park condition (trigger false again, or a structural change in the same campaign) and re-raise condition.
- D-retro7b. A team edit that isn't the ask is still news: size it from 7d rows (status-only on < 1% of spend → no re-base; caps/budgets always re-base), then tie it to the open ask the same run.

- D-retro8a. **Card branches are quoted verbatim in NOW pre-plans, incl. the no-action middle zone.** A read that lands in the middle zone gets its fixed follow-up read rule written the same run, before the next data (Fab Real 12/09: 100.9k sat between keeper 65.9k and fail 113k → 013 3-day card).
- D-retro8b. **A card's "propose X" branch is a gate, not a duty.** Before dating a volume target from a lever, check its spend headroom: flat daily spend at a cap for ≥ 3 days = saturated = no headroom → report the branch outcome without the ask (013 12/12: 87.9k ≤ 95k, but flat ≈ Rp 285–308k/day vs +554k/day needed).

- D-retro10a. **A fix tied to a team action that can happen any day ships as a paste-ready message for the editor**, not only an OUTBOX line; the moment the action happens, re-cut the ask the same run to "fix now" with the day-0 cost (12/23: W1 went live with 3 of 4 blank texts after the ask sat 6 days in OUTBOX).

## Quality bar
Every proposal names: the lever type, the read rules (absolute + comparative), the window, and labels each number account data / *(calc)* / INFERRED.

## Last validated
2026-12-26 (Retro #10: D-retro10a editor-ready time-bound asks) · 2026-12-12 (Retro #8: B spend-jump split, D-retro8a/b card branches + headroom gate) · 2026-11-28 (Retro #6: A11–A12, B pending, C cut unit, D per-ad-set cap check) · 2026-11-21 (Retro #5: A8–A10, C per-criterion) · 2026-11-16 (Retro #4 additions) · 2026-11-14 (Retro #3 additions) · 2026-11-11 · M-001 (Wave 1 template, 11/20 gate brief, IG Stories retirement) and M-002 (Incess 019 split).
