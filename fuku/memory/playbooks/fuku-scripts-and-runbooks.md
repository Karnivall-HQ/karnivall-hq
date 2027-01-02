# Playbook: Fuku's own scripts, runbooks and pre-written text

## When to use
Any time Fuku writes or changes a script in `fuku/bin/`, a runbook step in NOW.md / a card / a run sheet, or pre-written text that a future run will paste. These files run unattended; a stale input prints clean numbers with no error.

## Steps
1. **"Latest 7d" bases are explicit args in the runbook command.** Argparse defaults are only a fallback and get bumped at each 07:00 readout. (11/28: `c1_closeout.py` kept the 11/20–11/26 base and NOW's command omitted `--rate/--cpl` → tomorrow's status line would have been one base stale.)
2. **Every input names its source cell** ("call 5 campaign total", "ad-level CTR from call 7", "one dataset_stats call, PT day rows"). A number without a named source gets mixed from different pulls.
3. **Verdict strings branch on "window closed?".** Past tense (MET / MISSED / CLOSED) only when every day is locked; otherwise "projected …". (11/28: "MISSED ❌ on 12/05" printed 5 days early.)
4. **0-lead and missing-row paths fail loudly** (explicit fallback flag or exit 1), never ZeroDivisionError or a silent zero.
5. **Any re-scope or revised number → sweep the same run:** `fuku/bin/sweep.sh "<old value>" ["<old value 2>" …]` greps NOW, OUTBOX Open, `fab_advertising/` reports + creatives, and `fuku/bin/`. Fix every live hit or mark it dated-history. (11/27: the weekly skeleton still scoped W0 as 201/204/3-21 four days after the shrink; the ladder script still hard-coded 201 + 208.)
6. **"Paste the pre-written line from X" → open X and confirm the line exists for that date.** A line that depends on an assumption (launch date) lives in a script with the assumption as an input, not in prose. (11/27: rule 5 pointed at a 12/05 line that didn't exist.)
7. **Before sizing or re-scoping a backlog item, grep MISSIONS progress + `reports/` for its code** (W3, W4, R7 …) and carry earlier verdicts and gates forward. (11/27: W3 was called "the bigger lever" though 11/11 had gated it on routing.)
8. **Dry-run every new script on real rows + the edge cases** (L = 0, missing row, window unlocked) and hand-check one number before wiring it into a runbook. Exit codes match the printed verdict.

- Step (retro #7): before pasting pre-written text, grep it for "since", "no ", "0 ", "unapplied", "≈ Rp" and re-pull each dated claim or number for the current window (12/03: "no edit since 11/15" was false; 12/05: "113k sets ≈ Rp 15k/day" had become 101.7k). sweep.sh only finds numbers you already know are old.
- Step (retro #7): when a backlog date and a playbook timing disagree, the playbook wins.
- Step (retro #8): a runbook or NOW pre-plan that follows a read card copies the card's branches word for word (every branch, incl. "no action"), never a paraphrase like "> 95k → change list". See `meta-tests-and-proposals.md` D-retro8a.

- Step (retro #10): groups in pre-written reports are ID lists; after any build, re-check name-matched groups (see `meta-modelling-and-planning.md` E7).

## Connector outage (retro #11, 2027-01-02; from lesson 12/28 + outage 12/28–01/02)
- Day 1: one [RISK] with the fix (re-authorize the connector in claude.ai), do the non-Meta rows, then retry silently each run. A still-refused retry = no commit, never fill cells from earlier numbers.
- While it stays down: at most one push per retro week (12/30, then 01/02 with the retro report). No repeat [RISK] entries.
- Meta insights are historical: an outage costs timeliness, not data. On the first working run, catch up newest-first: (1) locks for every missed day + the current 7d CPL + gate; (2) dated reads over their original windows (W1 pooled 12/23–12/29); (3) weekly: before Monday 01/04 ship #8 as "late" (12/21–12/27); on/after 01/04 fold #8 into #9 (12/28–01/03) as the prior-week column. Skip superseded next-day §G tables; run only tomorrow's.

## Quality bar
A run 5 days from now can paste the runbook command as written and get today-correct output, or a loud error.

## Pitfalls
- Building a new script for an ask that is still unapplied (see Evolving rule "stage less, unblock more"): only build when the next readout needs it.

## Last validated
2027-01-02 (Retro #11: connector outage) · 2026-12-26 (Retro #10: groups by ID) · 2026-12-12 (Retro #8: card branches verbatim) · 2026-11-28 (Retro #6, from 6 lessons 11/23–11/28) · M-001 (`c1_closeout.py`, `bc_ladder_read.py`, `w1w2_read.py`, 11/30 weekly run sheet).
