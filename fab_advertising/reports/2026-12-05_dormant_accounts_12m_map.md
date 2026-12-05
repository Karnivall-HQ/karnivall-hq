# Dormant ad accounts: 12-month map (M-005 groundwork, 2026-12-05 10:0x WIB)

Read-only. Window **2025-12-01 → 2026-11-30**, account level, monthly (Rudi MCP `ads_get_ad_entities`, `lead` = Meta lead metric). Fab (Warehouse Storage) and Incess Ads are live and excluded. Purpose: an asset map that answers "is there a dormant account with a cheaper lead than Fab today?" without needing anything from Alvian.

## Answer
**No.** Of 22 readable dormant accounts, **20 spent Rp 0 in 12 months**. The 2 that spent both have a CPL above Fab's 7d 65.2k (11/28–12/04) and far above Incess 33.8k. M-005 as a "cheaper lead" mission has no data to stand on. *(account data)*

## Accounts with spend

| Account (business) | Active months | Spend | Leads | CPL *(calc)* | Main campaign | Status |
|---|---|---|---|---|---|---|
| **Babycess Ad** `400897610666311` (Incess Dress) | Mar–Jul 2026 | Rp 32,655,487 | 243 | **134.4k** | "VT Wedding Dress 2 BC" Rp 31,706,037 / 238 = 133.2k; "Wedding Dress Bidcap" 949,450 / 5 | both PAUSED, Rp 0 since Aug |
| **Kemitraan** `413031991751788` (Jinhe Korean BBQ) | Dec 2025–Jan 2026 | Rp 3,596,599 | 39 | **92.2k** | "CBO23 TMPL OriAud Bass45 7D JKTcity ExcLead" 2,045,262 / 31 = 66.0k; CBO26 832,966 / 4; CBO22 718,371 / 4 | all PAUSED, Rp 0 since Feb |

Monthly CPL *(calc)*: Babycess Mar 120.6k · Apr 246.5k · May 112.1k · Jun 126.7k (peak month Rp 15.07M / 119) · Jul 100.2k. Kemitraan Dec 127.9k · Jan 40.9k.

## Accounts with Rp 0 in 12 months (20)
Heyy AdAccount, Dress Ad (Incess Dress) · Kari Ads (Karnivall) · Jinhe, Tenant Dapurhubcom, Mitra DapurhubID, DapurHub 2 (Jinhe) · TF Ads, TF Ads for in FB Newsfeed, FeverAlert, Uniso, Roketso USD, Giantso USD, Bikeso, Kitchenso (Travell Fi) · Ghub, OMOrental, OMO AlatBerat, OMO (GudangHub) · Sumobaby, Sumo2 (The North Case).

## Not readable (9)
- MCP not enabled yet (Meta rollout): 309618823 (USD, no business), Babyso USD, Iklan 1 Opening (TNC), OMOrental Vendor, Venue AdAccount, Rental AdAccount.
- Disabled by Meta ("unusual activity"): For App in Audience Network Ads, WooCore Ads, Alv Ads (Alvian Lim's Business), Babyso Rp. Same set as the 11/05 scan.
- No payment method on file (readable, all Rp 0): Heyy, TF Newsfeed, Kari Ads, Kitchenso, OMO, Venue, For App, Alv Ads.

## Reads
1. **The only cheaper-than-Fab slice is Kemitraan CBO23 at 66.0k on 31 leads** (Dec 2025), built on the same "CBO TMPL OriAud Bass45 JKTcity" template as Fab's BC. It shows the template travels; it is not a reason to relaunch a franchise-partner lead. *(INFERRED)*
2. **A lead is not the same value across businesses.** A wedding-dress rental lead at 134k may beat a 65k storage lead on margin. That is M-003's question (lead value), not a CPL ranking. *(INFERRED)*
3. **M-005 → downgrade.** Drop "find a cheaper dormant account"; if a second business is ever worth ads, pick it by lead value (M-003 method), with Babycess as the only one with real history (5 months, 243 leads).

## Limits
- `lead` counts Meta leads only; WA/messaging conversions are not in it. Neither account's campaigns are messaging-objective (both OUTCOME_LEADS).
- Ownership ("ours vs client", still operating) is unknown (open since 11/05). Not asked here: the answer no longer changes the ranking.
- 6 accounts not readable via MCP; if any of them spent, this map misses it.
