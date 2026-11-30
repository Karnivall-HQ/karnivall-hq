# Incess ImageAd047: fatigue or page? 2026-11-30 09:02 WIB

Read-only (M-002 watch line from weekly #4). Ad `120239723303440222` in ad set `120239723303450222` (047 – Copy), campaign OMO ADVLeads, account `2017038114993984`.

## Verdict
**Neither "post-click drop" nor fatigue. It's a pre-click CTR softening that post-click gains offset: CPL went DOWN 40.1k → 38.6k (−3.6%) *(calc)*.** The weekly #4 label "post-click drop, not fatigue" was wrong; corrected there. No ask, no cut. Watch line kept.

## Data (ads_get_ad_entities, 7-day rows, account data)
| Week | Spend | Impr | Freq | CPM | CTR (all) | Link clicks | LPV | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|
| 11/16–11/22 | 1,322,758 | 47,249 | 1.62 | 27,995 | 3.02% | 921 | 694 | 33 | 40,084 |
| 11/23–11/29 | 1,313,552 | 45,814 | 1.51 | 28,671 | 2.54% | 756 | 572 | 34 | 38,634 |

Funnel *(calc)*:
| Week | Link CTR | LPV ÷ click | Lead ÷ LPV | Lead ÷ click | CPC |
|---|---|---|---|---|---|
| 11/16–11/22 | 1.95% | 75.4% | 4.76% | 3.58% | 1,436 |
| 11/23–11/29 | 1.65% (−15%) | 75.7% (flat) | 5.94% (+25%, z 0.94 = noise) | 4.50% | 1,738 (+21%) |

- **Pre-click:** link CTR −15%, CPC +21%. CPM only +2.4% → not auction.
- **Fatigue? Not yet:** frequency fell 1.62 → 1.51 (no saturation). CTR drop on falling frequency = early creative wear or placement mix, INFERRED.
- **Post-click:** LPV ÷ click flat, Lead ÷ LPV up (noise-level). Page is not the problem.
- **Page:** creative "Car Rental (Self-drive) in Bali Airport: from 175.000" → `https://omorental.com/sewa-mobil-rental-bali`; curl 200, 0 redirects, 1.90 s, 264,753 B (same size as the 11/23 check = unchanged); "175.000" ×6 matches the ad.
- `ads_insights_performance_trend` (full history, no window) said CPR +170.66% BAD / CTR +17.66% GOOD: window unstated and contradicts the explicit weekly rows, so not used. `performance_vs_peers`: no benchmark data.

## Watch rule for weekly #5 (12/07)
- 047 link CTR < 1.5% **and** CPL > 40k → write a refresh brief (new image, same body) per `meta-creative-build.md`; propose-only.
- Otherwise close the 047 line.
