# PPC Accounts and tracking: handover

_Handover written 17 Dec 2026. Statuses as recorded up to 29 Nov 2026 and not re-checked live. Read `../../playbook.md` first._

This project owns everything shared by all products. It runs no product campaigns.

## Accounts
| Platform | Account | Access | Billing and state |
|---|---|---|---|
| Meta | SETINDIABIZ 152154124583473 (INR, prepaid) | Meta Ads connector | Prepaid funds ran out 25 Nov; ₹0 spend to 29 Nov. Only the owner adds funds. About ₹13,000 to ₹14,000 a day when funded |
| Google Ads | 1859576856 "SETINDIABIZ PRIVATE LIMITED 2026" (INR) | Supermetrics `AW` | Billing not readable; owner to confirm payment method |
| Microsoft Ads | 150488150 "SETINDIABIZ 2026-27"; 150329248 (empty) | Supermetrics `AC` | No delivery since 24 Apr 2026, billing hold suspected |
| ChatGPT Ads | adacct_6a4a938005f0819d88f16e3e1c8c5e57 | Supermetrics `CGPTA`, set to "All live changes" | Spend to reconcile with billing (D5) |
| LinkedIn | 506114635 | Setup reads only | Licence blocks performance data |
| X | 18ce54c2t0g (USD) | Blocked | `x/README.md` wrongly says INR |
| Reddit | a2_h6g5l0mhl1xy | Blocked | Unknown whether it ever ran |

Supermetrics licence 2091472 does not include X Ads or Reddit Ads, and limits LinkedIn. Options given to the owner: add sources to the plan, or export CSVs into `<platform>/reports/`.

## Tracking and attribution
- Zoho CRM is the source of truth. Runbook: `shared/lead-source-attribution-runbook.md`. Classifier `autoClassifyLeadSource` maps google + cpc to `Advt - Google` (applied 23 Nov; rule ID 1123581000914152864 to be confirmed with a test lead on `/company-annual-return?utm_source=google&utm_medium=cpc&utm_campaign=test`).
- Google: conversions count "many per click"; no offline import; only 6 of 84 Google leads carry a GCLID. Capture gclid, gbraid and wbraid into a hidden form field and a Zoho field.
- Microsoft: UET 26047336 through GTM-WKF7QJSK; three 2026 goals with 0 conversions; no offline goal. Q3: fix goals and create an offline "Zoho Won Deal" goal. Q4: Zoho API names for Source URL and First Page.
- ChatGPT Ads: event quality 5%; platform counts about half the CRM leads. Needs `oppref` carried through the form and the Conversions API from Zoho. D4: Zoho rule so paid ChatGPT leads get `Advt - ChatGPT`, and relabel 2 `AI - ChatGPT` leads. Awaiting the owner's screenshots of the event quality panel, data source setup and billing (asked 13 Dec).
- Meta: WhatsApp leads reach Zoho without `Meta_Ad_Set`; 3 form leads a week unreconciled in mid-November; CAPI status not verified.
- LinkedIn: no Insight Tag conversions. Add `Advt - LinkedIn` and `Advt - Reddit` to Zoho before those platforms launch.
- Sending hashed email or phone to any platform is processing personal data: IT Act, 2000, s. 43A and SPDI Rules, 2011 now; DPDP Act, 2023, ss. 5 and 6 as the DPDP Rules, 2025 commence (confirm dates on meity.gov.in).

## Lead handling
- Zoho office routing sends leads only to staff who are online; Mumbai, Bengaluru and Hyderabad leads fall back to Pavneet when office staff are offline. Owner to decide whether that stays.
- 35% to 52% of paid Meta leads were unworked after a week in mid-November.

## Routines
- Weekly review, Mondays 10:17 IST, skill `ppc-weekly-cycle`: from now it reports by product, then by platform. Past runs: PR #1 and PR #4 (unmerged).
- Monthly budget review on the 2nd, 11:43 IST. `shared/budget-plan.md` is still empty.
- Daily Meta lead-quality watch runs in Cowork ("Meta Ads - Optimisation", 09:40 IST); weekly paid-channel report Monday 09:00 IST; monthly LeadChain reconciliation. See `imports/claude/INDEX.md`.
- These schedules were attached to the old sessions. Re-create them in this project and confirm none is left running twice.

## Open pull requests (none merged as of 17 Dec 2026)
#1 weekly review 9 Nov; #2 India Entry; #3 India Entry drip plan; #4 weekly review 16 Nov; #5 Google audit; #6 Microsoft audit; #7 ChatGPT Ads audit. Each product note names the branch it depends on. Merge or close them so main holds everything.

## Open steps
1. Meta: owner tops up the prepaid balance; consider a low-balance alert.
2. Microsoft Q2: billing status; retire account 150329248.
3. ChatGPT Ads D5 and D6: reconcile spend; find who created the never-delivering campaigns.
4. Fill `shared/budget-plan.md` by product and platform; confirm gross margin for break-even CPL (`shared/kpis.md`).
5. Evidence file for website claims (`shared/business-context.md`).
6. Data access for X, Reddit and LinkedIn.
