> **12/05 07:01: USED.** Verdict branch B: criterion 1 MET 65.2k, criterion 2 18%. The "≈ Rp 15k/day" fact was stale on 12/05 (113k sets Rp 101.7k on 12/04) and was hand-edited in OUTBOX. File is closed; don't reuse its fact lines.

# M-001 criterion 1 (7d CPL ≤ Rp 95k) by the 12/05 deadline: what still gets there

> **11/27 16:02: sections below 11/27 are superseded (old levers, old LWD 11/29). Use "12/05 close-out" at the bottom + `fuku/bin/c1_closeout.py`.**
_2026-11-14 11:02 WIB, Fuku cloud heartbeat (groundwork). Read-only, nothing changed in the ad account. Propose-only._
_Script: `fuku/bin/criterion1_model_1205.py` (re-run with fresh base numbers at each readout). Sister files: `2026-11-20_gate_brief.md`, `2026-11-20_gate_miss_note.md`, `2026-11-20_criterion2_replan.md`._

## Why this exists
The 11/20 gate is likely ❌ (gate brief, 11/14 08:01). That gate is about **criterion 2** (the scale ladder to Rp 1M/day). **Criterion 1 is judged separately, on 12/05, on the 7d window 11/28–12/04.** That window has not started, so any lever live by **11/27 evening** counts for all 7 days. A 11/20 miss does not mean criterion 1 is lost.

## Base and method
- Base = 7d 11/07–11/13 (tracker 11/14 row): PEIKIRA Rp 2,016,453 / 14 = **144.0k**, BC Rp 313,500 / 6 = 52.3k → **116.5k** *(calc)*. [account data]
- Spend held flat (PEIKIRA CBO Rp 300k/day, BC at its 7d rate). "Ad015 paused" = the freed spend runs at PEIKIRA2's 115.6k (optimistic) or 130k. Site lift = LP→Lead 3.9% → 4.4% (+0.5pt) / 4.9% (+1pt), on PEIKIRA + BC. Same method as the gate model. [INFERRED assumptions]
- All numbers below *(calc)*.

## Full window (lever live by 11/27 eve)
| # | Scenario | 7d CPL 11/28–12/04 | Criterion 1 |
|---|---|---|---|
| A | Nothing changes | 116.5k | ❌ |
| F | Ad015 paused (freed at 115.6k / 130k) | 99.4k / 108.3k | ❌ |
| C | Site W1+W2, +0.5pt / +1pt | 103.3k / 92.7k | ❌ / ✅ |
| **F+C** | **Ad015 paused + site +0.5pt** (freed at 115.6k / 130k) | **88.1k** / 96.0k | **✅** / ❌ just |
| E | ADSET-3 wins: 1/3 share at 70k, Ad015 still on | 93.4k | ✅ |
| F+E | Ad015 paused + ADSET-3 1/3 at 70k / 95k | 85.6k / 94.3k | ✅ / ✅ just |
| F+C+E | All three (+0.5pt), ADSET-3 1/3 at 95k / 130k | 83.6k / 90.6k | ✅ / ✅ |

**Break-even PEIKIRA CPL** (BC flat): no site fix ≤ **108.8k**; with site +0.5pt ≤ 128.1k; +1pt ≤ 149.1k. PEIKIRA runs 144.0k today, PEIKIRA2 115.6k.

## Deadline for the two open asks (OUTBOX #2 Ad015 + ADSET-3 min, #3 site W1+W2; numbered as of 11/15)
| Both live by | Days in window | F+C (+0.5pt) | F alone | C (+0.5pt) alone |
|---|---|---|---|---|
| 11/27 eve | 7 | **88.1k ✅** | 99.4k | 103.3k |
| 11/29 eve | 5 | 94.7k ✅ just | 103.7k | 106.7k |
| 12/01 eve | 3 | 102.4k ❌ | 108.5k | 110.4k |
| 12/03 eve | 1 | 111.4k ❌ | 113.7k | 114.4k |

## What this means (INFERRED from the table)
1. **Criterion 1 is still reachable for 12/05, with ~7k of margin, if asks #2 + #3 are both live by 11/27.** The last workable date is **11/29 evening**; after that no combination of today's levers gets there.
2. **Neither lever is enough alone** at +0.5pt. The site fix alone works only in the +1pt case; the Ad015 pause alone only if PEIKIRA's rest drops below ~108.8k.
3. **ADSET-3 is the independent path:** if it gets a 1/3 share and runs ≤ ~95k (with Ad015 paused) it carries criterion 1 even without the site fix. It is untested (Rp 0 for its first day); verdict 11/27.
4. Noise: ~20–25 leads/week, so ±2 leads ≈ ±10% *(calc)*. 88.1k only just survives a bad week (≈ 95.3k at −2 leads *(calc)*); 94.7k does not. So 11/27 is the real deadline, 11/29 is a coin flip.

## Use on 11/20 (gate-miss message)
- The gate-miss note keeps "criterion 1 stays the 12/05 goal" and now adds one sentence: "Criterion 1 is still reachable for 12/05: asks #2 + #3 live by 11/27 ≈ 88k; last workable date 11/29." It is a fact line, not a new ask.

## Re-plan option if nothing moves by 11/27 (for the 11/27 readout, not before)
If on 11/27 neither ask is live and ADSET-3 is not a winner, criterion 1 is out of reach for 12/05 (best case ≈ 102k+). Then the single ❓ is: **"Move criterion 1 to 12/19 (window 12/12–12/18), same Rp 95k target?"** Recommendation then: yes, on the condition that asks #2 + #3 go live that week; a deadline move without a lever just reschedules the miss. Do not send this before 11/27 (stalled-asks rule: no new decision while 3 are open).

## 12/05 close-out (written 11/27 16:02, cloud heartbeat)
Window judged: **11/28–12/04** (7 days, locked at each 07:00 readout). Base 7d 11/20–11/26: Rp 945,317 / 13 = 72.7k, Rp 135,045/day *(calc)*, BC 99.9% of spend. Model (`criterion1_model_1205.py`, 11/27 locks): nothing changes 72.8k OK; LWD for any lever 12/03 eve.

**The real risk is lead count, not CPL drift.** At Rp ~945k the window needs **≥ 10 leads** (945,315 ÷ 95,000 = 9.95 *(calc)*). Expected 13.0 at 72.7k → P(≤ 9 leads) ≈ **17%** (Poisson, INFERRED; real daily lead counts are lumpier, so treat 17% as a floor). No lever can be applied by Fuku; the only levers are the open asks (W0 raises BC volume at ≈ 60–72k, the site fix lifts LP→Lead), both of which only lower the miss chance.

**Run each 07:00 readout 11/29–12/05** (after locking yesterday):
`python3 fuku/bin/c1_closeout.py --locked <window spend so far> <window leads> <locked days>`
It prints the leads still needed, the expected leads, P(miss), and the status/verdict line to paste.

| Readout | Locked days | Paste |
|---|---|---|
| 11/29 – 12/04 | 1–6 | STATUS LINE into the M-001 progress row (no OUTBOX line unless P(miss) ≥ 50%) |
| 12/05 07:00 | 7 | VERDICT LINE → MISSIONS status, OUTBOX [REPORT] (replace M-001 latest report), journal |

**Rules (written before the window, 11/27):**
1. **Spend jump:** if spend/day in the window > 1.3× 135k (≈ Rp 176k *(calc)*), re-run with `--rate` = the 3-day average; a structural change in the log = re-base day (playbook §D–§E), split the day at the change time.
2. **P(miss) ≥ 50% on 12/02 or 12/03:** one-line ❓ re-ask of the cheapest open lever (W0 if still open, else site), with the number. No new levers, no deadline-move ask before 12/05.
3. **12/05 MISSED:** the only ❓ is then "Move criterion 1 to 12/19 (window 12/12–12/18), same 95k?" with the ≥ 1 lever that must be live that week. Not before 12/05.
4. **12/05 MET:** mark criterion 1 ✅ in MISSIONS, keep tracking the 7d (a met criterion that slips over 95k later is reported, not re-opened).
5. Criterion 2 is judged the same day, from the **same window numbers**: add `--w1 <W1 launch date | none>` to the 12/05 run; it prints a CRITERION 2 LINE (base = window spend ÷ 7, % of Rp 1M, honest date = W1 + 49 / 77 / 119 days, the 11/27 12:01 replan table). Paste it under the verdict line. _(11/27 19:01 fix: the replan file only held a 12/14 line, no 12/05 line, and its "02/16" assumed W1 on 12/01.)_
6. **12/05 deadline ask (one ❓ max that day):** if criterion 1 MISSED → rule 3's ask only. If MET → the one ❓ is "Set criterion 2's new deadline = ⟨mid date from the line⟩?" with the W1 date it depends on; if W1 is `none`, no date ask (date not set), the ask stays the open W0/W1 lever.

**Dry runs (11/27, script output):** 0 locked → needs 10, exp 13.0, P(miss) 17%. 4d 540k / 5 → 89.4k proj, 35%. 4d 540k / 9 → 0%. 5d 700k / 6 → needs 5 in 2d, 68%. 7d 945,317 / 9 → MISSED 105.0k; / 13 → MET 72.7k ✓.

## 12/05 message, pre-written (11/28 11:01, cloud heartbeat)
Purpose: the 12/05 text is decided now, on today's facts, so on 12/05 only the numbers change. Fill `⟨…⟩` from the 12/05 `c1_closeout.py --locked … --w1 …` output (VERDICT + CRITERION 2 lines). Nothing here is sent anywhere; it goes into OUTBOX as the M-001 latest report (replaces the old one).

**Facts that hold in every branch (re-check each on 12/05, delete any that changed):**
- Criterion 2 is MISSED on 12/05 in every case: the account runs ≈ Rp 150k/day = 15% of the Rp 1M leg (7d 11/26–12/02: Rp 1,052,195) *(calc)*. A Rp 1M/day week by 12/04 would need ~6.7× spend at ≤ 95k; the 12/01 restructure added sets but no volume (capped at 113k).
- Cause (account data, not opinion): since the 11/15 change (PEIKIRA Rp 3M CBO + 105k bid caps, by the team) PEIKIRA spends ≈ Rp 0/day; BC runs under 94,250 caps that starve 204 + 3-21. _(12/03 08:02 fix: "0 team edits since 11/15" was stale.)_ The team did act: 11/29 13 BC tail sets paused, 12/03 19:52 PEIKIRA campaign paused (Rp ~0/day, no delivery effect), 11/30 Static Test 01 (Rp 3M CBO, caps 113k), 12/01 BC restructure (35 tail sets deleted, 16 Fab Real sets at 113k). All new sets are cap-throttled: 12/02 test Rp 4,837 + Fab Real Rp 10,528 = ≈ Rp 15k/day *(calc)*. So budget was never the limit; none of Fuku's volume asks (W0, W1, site) is applied (check the log on 12/05).
- **Zero-action floor (11/28 17:01, BC campaign weekly pull 09/28–11/27):** with no team action BC does not reach the leg. With no human edit 11/15 00:42 → 11/29 13:53: 11/16–11/27 Rp 1,482,021 / 23 = **Rp 123.5k/day at 64.4k** *(calc)* (12–16% of Rp 1M). Best BC week in 9 = 09/28 Rp 303.9k/day (30% of the leg) at **101.3k ❌**; best week at ≤ 95k = 11/23–11/27 Rp 160.8k/day (16%) *(calc)*. So drift alone tops out ≈ Rp 100–160k/day at ≤ 95k; a criterion-2 date needs ≥ 1 applied lever (INFERRED from 9 weeks of account data). Use this line on 12/05 if the ❓ is challenged with "just wait".
- **Price position (11/28 21:01 scan, `2026-11-28_jaksel_storage_price_scan.md`):** Fab small 3.8 m³ at 750k = 197k/m³ *(calc)* is in line with Tiger Half Cube (3.5 m³, 700k = 200k/m³), not below it; SpaceHub Thamrin advertises from 388–400k (size unknown). So the copy angle is "all-in, no deposit, free pickup", never "termurah"; the 750 vs 800 gap (6.7%) is as big as the gap to Tiger → W2 consistency beats a price cut (INFERRED, 3 operators).
- **Dec–Jan seasonality (11/29 08:01, account monthly pull 09/2025–11/2026 + 3 web searches):** last year's Dec–Jan was neither a tailwind nor a headwind. Dec 2025 Rp 8,106,942 / 95 = **85.3k**, Jan 2026 Rp 10,677,495 / 122 = **87.5k**, vs Nov 2025 80.0k (+7% / +9%) and a 14-month median of 85.3k *(calc)*; leads per Rp 1M 12.5 → 11.7 → 11.4 (Nov → Dec → Jan) *(calc)*; Dec CPM fell (26.8k → 21.5k). No public Jakarta seasonality data found (sources only cover US/UK winter lulls and Lunar New Year in China). So the 12/05 criterion-2 re-date assumes **flat demand through Jan**, with no year-end boost to wait for and no slump to blame (INFERRED from 1 year of account data; account mix changed since then).
- Criterion 1 was met by **mix**: BC carries ≈ 100% of spend at ≈ 60–70k. That is a real 7d CPL, but on a small base; it says nothing yet about CPL at Rp 1M/day.

**Branch A · criterion 1 MET, W1 has a live date** (`--w1 <date>` prints an honest date)
> 📊 **[REPORT] 12/05 · M-001 deadline: criterion 1 ✅, criterion 2 ❌.**
> ✅ 7d 11/28–12/04 Rp ⟨spend⟩ / ⟨leads⟩ = **⟨cpl⟩** vs 95k *(calc)*. ❌ Spend ⟨Rp/day⟩ = ⟨%⟩ of Rp 1M. Reason: bid caps, not budget: PEIKIRA (105k) ≈ Rp 0/day, then paused by the team 12/03 19:52, BC's proven sets at 94,250, and the team's new 113k-capped sets (Static Test 01 + 16 Fab Real, 11/30–12/01) spent ≈ Rp 15k/day together on 12/02 *(calc)*; W0/W1/site unapplied.
> 👉 With W1 live ⟨date⟩: honest Rp 1M/day date mid **⟨mid⟩** (good ⟨good⟩, low ⟨low⟩) *(calc, INFERRED hit rates)*.
> ❓ Set criterion 2's new deadline = ⟨mid⟩ (depends on W1 staying live)? My recommendation: yes.

**Branch B · criterion 1 MET, W1 not live** (`--w1 none`)
> Same first two lines as A, then:
> 👉 No honest date while nothing that adds volume is live: each week W1 waits = +7 days (from a 12/08 start: mid ⟨02/23⟩).
> ⚠️ Waiting alone won't get there: with no cap change on BC's proven sets since 11/15 (the team's 11/29–12/01 edits added new capped sets, not volume), BC tops out ≈ Rp 100–160k/day at ≤ 95k, and last Dec–Jan was flat (85.3k / 87.5k), so no seasonal lift is coming *(INFERRED, account data)*.
> ❓ = the open volume lever as one line (W0 if still open, else W1), **no date ask** (rule 6). My recommendation: yes.

**Branch C · criterion 1 MISSED** (exit verdict MISSED)
> ⚠️ **[REPORT] 12/05 · M-001 deadline: both criteria ❌.** 7d Rp ⟨spend⟩ / ⟨leads⟩ = ⟨cpl⟩ vs 95k *(calc)*; spend ⟨%⟩ of Rp 1M.
> Why: ⟨lead count vs CPL drift: lead count if spend/day stayed within ±30% of 141k ("a Rp ~140k/day base drew too few leads; re-running the same week without a lever repeats the odds"), else name the change from the log⟩.
> ❓ Move criterion 1 to 12/19 (window 12/12–12/18), same 95k, with ⟨W0 | site⟩ live that week? My recommendation: yes, only with the lever (rule 3).

**Mission status line on 12/05 (MISSIONS.md):**
- A: `criterion 1 ✅ met 12/05 (⟨cpl⟩); criterion 2 ❌ (⟨%⟩ of leg), new date ⟨mid⟩ asked`. Status stays **in progress**; the mission is not done until criterion 2 holds or Alvian re-scopes it.
- B: same, "date not set (W1 not live)".
- C: `both ❌ on 12/05; criterion 1 re-date to 12/19 asked`.

**What I will not write on 12/05:** "on track", "almost", or a criterion-2 % without the Rp/day next to it; no new lever, no second ❓ (rule 6); no claim that W0/W1 "would have" hit a number (models are INFERRED; say "modelled").

**Dry runs (11/28 11:01, `c1_closeout.py --locked 986743 <leads> 7`, today's 7d used as a stand-in window):** 15 leads `--w1 2026-12-01` → MET 65.8k + mid 02/16 (A) ✓; 15 `--w1 none` → MET + "date not set … mid 02/23" (B) ✓; 9 `--w1 none` → MISSED 109.6k (C) ✓; 9 `--w1 2026-12-08` → MISSED + mid 02/23 ✓. All exit 0.

**12/05 one-paste (11/28 16:01, cloud heartbeat):** branch text above is now printed filled by the script, so 12/05 needs no hand edit except a branch-C spend change (flagged "HAND EDIT").
`python3 fuku/bin/c1_closeout.py --locked <spend> <leads> 7 --w1 <date|none> --lever <W0|W1|site> --paste` (`--lever` = the open volume lever; not needed for branch A). It picks A/B/C from the verdict, fills the OUTBOX block + the MISSIONS line; branch C "Why" = lead count if window spend/day is within ±30% of 141k (7d 11/21–11/27), else asks for the log change. Before pasting, still re-check the "facts that hold in every branch" list by hand. Also fixed: 0 leads printed "infk" → "n/a (0 leads)". Dry runs: A (15, 12/01) → 02/16 ✓; B (15, none, W0) ✓; C (9) lead-count Why ✓; C (0 leads, site) ✓; C (1.5M spend) → 1.52x HAND EDIT ✓; B/C without --lever → exit 1 ✓; 4 locked days + --paste → exit 1 ✓.

**"Waiting helps" check (11/29 09:02, cloud heartbeat):** re-read A/B/C against the 3 new facts (zero-action floor, price position, flat Dec–Jan). No line claimed waiting helps, but two left room for it: B had no answer to "just wait" → added the ⚠️ line above (script + this file); C's "Why" read as bad luck ("simply drew too few leads") → now says the same week without a lever repeats the odds. A already ties the date to W1; price fact needs no message line (it routes to copy, not to the deadline). Script re-run: B prints the new line, C the new Why, A unchanged (0 hits) ✓.
