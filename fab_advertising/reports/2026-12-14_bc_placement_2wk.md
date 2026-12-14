# BC placement split, 2 weeks (pre-pull for the 12/15 07:00 check (c))
_Written 2026-12-14 08:0x WIB, cloud heartbeat. Read-only. Campaign BC `120236222888610572`, breakdown publisher_platform × platform_position. Numbers copied from tool output; *(calc)* = Fuku's arithmetic. Attribution = campaign default (multiple)._

## Why this exists
The 12/14 diagnosis (weekly #6) found IG stories + WA Status = 23.8% of BC spend for 2 leads (12/07–12/13), but it had no prior-week split, so a one-week result couldn't be told apart from noise. Check (c) on 12/15 needs that prior week. Prior week = locked data, so it was pulled today, not at the readout.

## Prior week 11/30–12/06 (pulled 12/14 08:0x)
| Placement | Spend | Leads | CPL | Share | Lead÷LPV |
|---|---|---|---|---|---|
| IG feed | 471,780 | 12 | 39.3k | 27.5% | 12.5% (12/96) |
| IG reels | 292,217 | 6 | 48.7k | 17.0% | 3.8% |
| **IG stories** | **390,513** | **2** | **195.3k** | **22.8%** | 1.7% |
| Threads | 181,682 | 3 | 60.6k | 10.6% | 1.4% |
| FB reels | 171,668 | 1 | 171.7k | 10.0% | 2.2% |
| FB feed | 98,544 | 1 | 98.5k | 5.7% | 6.7% |
| **WA Status** | **77,872** | **1** | 77.9k | 4.5% | 5.3% |
| 10 small placements | 29,812 | 0 | | 1.7% | |
| **Total** | 1,714,088 | 26 | 65.9k | | |
_(calc). Total is Rp 206 above the weekly #5 lock (1,713,882): late spend, ignore._

## Two weeks side by side *(calc)*
| | 11/30–12/06 | 12/07–12/13 (weekly #6) | 2 weeks |
|---|---|---|---|
| IG stories + WA Status | 468,385 / 3 = 156.1k (27.3%) | 638,329 / 2 = 319.2k (23.8%) | **1,106,714 / 5 = 221.3k** |
| Rest of BC | 1,245,703 / 23 = 54.2k | 2,039,620 / 28 = 72.8k | **3,285,323 / 51 = 64.4k** |
| BC total | 65.9k | 89.3k | 4,392,037 / 56 = 78.4k |

- At the rest-of-BC rate, the 1.1M in stories + WA Status should have brought ≈ 17.2 leads; it brought 5. P(≤ 5 | 17.2) ≈ 0.06% *(calc, Poisson)*. **Not noise: two weeks running, same direction.** (IG stories alone carries most of it; WA Status is small: 188,433 / 1 over 2 weeks.)
- ⚠️ Trade-off (INFERRED): BC is bid-cap-bound (4–5% of the Rp 5M budget). Excluding placements under a cap does **not** move that spend elsewhere for sure. Fixed-rate counterfactual (spend not reallocated): BC CPL 78.4k → 64.4k, but BC spend −25% → criterion 2 falls from ≈ 39% to ≈ 29% of Rp 1M *(calc)*. So this is a **criterion-1 lever that costs criterion 2**, unless Meta moves the spend.
- Ad-account benchmark tool (12/14, CTR only, not CPL): most BC/Fab Real sets sit below the peer CTR median of 2.89%. Not used for any decision (CTR ≠ cost per lead).

## How the 12/15 check (c) uses this
- Branch (verbatim from NOW.md 12/14 07:01): "BC Lead÷LPV since 12/11 still < 2% on ≥ 500 LPV → write placement change list (IG stories 527,768 / 2 + WA Status 110,561 / 0 = 23.8% of BC 7d) with prior-week placement split for the counterfactual." Otherwise: no change list.
- When it fires: the change list is "BC (all ad sets): remove IG stories (+ WA Status)", stated as a criterion-1 fix that costs ≈ 10 points of criterion 2, with this table as the counterfactual. Re-pull 12/08–12/14 before writing it (pre-written numbers go stale).
