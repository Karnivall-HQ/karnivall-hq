# Pixel Form÷ViewContent drop: day split (2026-11-30 08:02 WIB)

**Verdict: NOT a page break. The drop is noise plus more, lower-engagement visitors.** Weekly #4 called it "INFERRED page leak → ask #2"; that inference is downgraded. Ask #2 (W1+W2) stands on its own grounds (wrong area ×9, wrong price), not on this week's ratio.

## Source
Two `ads_get_dataset_stats` calls, same window (PT days 11/16–11/29, `aggregation=event`, `granularity=day`): one `WEB_ONLY`, one `SERVER_ONLY`. Form/Lead = max(web, server) per day (playbook dedup rule). Counts differ from the weekly #4 pull (different source split; VC 1,010 there = web+server style) — compare ratios within this file only. `url` aggregation strips paths, so a per-page split isn't possible.

## Weeks *(calc)*
| | VC web | VC server | srv÷web | Form | Lead | Form÷VC web | Lead÷VC web | TimeOnPage÷VC | Scroll÷VC |
|---|---|---|---|---|---|---|---|---|---|
| 11/16–11/22 | 394 | 494 | 1.25 | 28 | 18 | 7.11% | 4.57% | 0.50 | 0.44 |
| 11/23–11/29 | 460 | 587 | 1.28 | 24 | 15 | 5.22% | 3.26% | 0.42 | 0.35 |

- Forms: 28 → 24 (−4). VC web: +17%. The ratio fell because the denominator grew, not because forms collapsed.
- Two-proportion z = **1.15** (p ≈ 0.25) *(calc)*: not significant at n = 24–28 forms.
- Not one day: low days are 11/20 (1.7%), 11/22 (3.9%), 11/25 (4.1%), 11/28 (3.1%), 11/29 (1.7%), spread across both weeks; 11/27 (8.3%) and 11/24 (7.6%) are normal. No step change after any date.
- Engagement per VC fell (TimeOnPage 0.50 → 0.42, Scroll 0.44 → 0.35): the extra VCs are lighter visits. INFERRED: traffic mix (BC201 carrying 38.8% of BC this week), not the page — the page HTML was unchanged (`w1w2_snapshot.py`, 11/30 07:02).
- Server÷web VC ratio steady (1.25 → 1.28): no tracking change.

## Rule taken
Before calling a funnel-ratio drop a "leak": z-test it and check whether the numerator (forms) moved or only the denominator. At < 30 forms/week a 2-pt swing is inside noise.
