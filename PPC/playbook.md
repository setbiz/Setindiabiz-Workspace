# Setindiabiz PPC Playbook

How Setindiabiz runs paid advertising on every platform. Every product project reads this first, then its own note in `products/<product>/README.md`. Written 17 Dec 2026 from the platform sessions, project memory and this repo. Account facts are as recorded up to 29 Nov 2026 (ChatGPT Ads to 13 Dec) and must be re-checked live before use.

## 1. How the work is organised

- **One Claude project per product.** A product project owns that product's campaigns on every platform. See `products/README.md`.
- **One accounts project** ("PPC Accounts and tracking") owns anything shared by all products: billing, pixels and tags, conversion goals, Zoho lead-source rules and routing, data access, the weekly cross-product review and the monthly budget review.
- **This repo is the shared memory.** Projects do not share memory with each other, so anything another project needs goes here: `playbook.md`, `shared/`, `products/`, and each platform's `changelog.md`.
- The platform folders (`meta/`, `google-ads/` and so on) stay for account facts, audits and changelogs, because a change is made in an account.

## 2. Rules that never change

1. **No spend without the owner's explicit yes.** Never create or activate a campaign, raise a budget or bid, or change CRM routing without Sanjeev's approval in the thread. New entities are built PAUSED.
2. **Log every change** in that platform's `changelog.md`: date, change, why, expected impact, review date, approver.
3. **Zoho CRM is the source of truth.** Judge every channel on CRM qualified leads and won deals (`Lead_Source` + deal stage), never on platform conversions or CPL alone.
4. **Never invent numbers.** Pull live data through the connectors (Meta Ads connector, Supermetrics, Zoho). Label estimates.
5. **No personal data or secrets in the repo.** No lead names, phones, emails or customer lists; no tokens.
6. **Check the law before the copy.** Every statutory date, fee or penalty in an ad is checked against the current Act, Rules or circular on the government site on the day the copy is written, and the provision is cited in the creative file.
7. **Plans and weekly reviews go through the Elephant-Goldfish review** (`docs/egm-operating-plan.md`, skills `ppc-new-campaign` and `ppc-weekly-cycle`) and reach the owner as a draft pull request.

## 3. Compliance guardrails

Verify the current text of each provision before relying on it.

| Topic | Provision | What it means for ads |
|---|---|---|
| Misleading claims | Consumer Protection Act, 2019, s. 2(28) (misleading advertisement) and s. 21 (CCPA powers); CCPA Guidelines for Prevention of Misleading Advertisements and Endorsements, 2022; ASCI Code | No "Govt approved", "guaranteed", "lowest price", client counts or years in business without evidence on file. Evidence status is in `shared/business-context.md` |
| False urgency | CCPA Guidelines for Prevention and Regulation of Dark Patterns, 2023 | Deadlines and penalties must be the real, current ones |
| Prices | Ad-copy standard (`egm/standards/ad-copy-standard.md`) | The website publishes no package prices. An ad quotes a price only if the landing page shows the same price |
| Personal data now | IT Act, 2000, s. 43A; SPDI Rules, 2011, r. 4 and r. 5 | Customer lists for audiences and conversion uploads need a recorded source, notice, purpose and approver |
| Personal data, coming | DPDP Act, 2023, ss. 5 and 6 (notice and consent), with the DPDP Rules, 2025 phasing in (most obligations about 13 May 2027; confirm on meity.gov.in) | Lead forms need a notice that covers ad targeting and hashed uploads before those are used |
| WhatsApp | WhatsApp Business messaging policy | Marketing messages after the 24-hour window need opt-in |
| Government-service ads | Each platform's policy on government documents and official services | Google has disapproved Company Registration, GST, Subsidiary and Annual Filing ads under it. Use "private firm, not Government" wording and the landing-page disclaimer; find the exact trigger before relaunch |

## 4. What the data says (as of Nov 2026)

- **Meta produces almost all paid revenue.** Facebook and Instagram gave about 96% of ad-attributed won revenue in Nov 2025 to Oct 2026 (164 won deals); Google gave 0 won from 84 leads.
- **Unit economics** (directional): AOV about ₹8,750; paid lead-to-won 3.7% on Facebook; break-even CPL about ₹130 to ₹135 at an assumed 50% margin (margin not confirmed).
- **Lead handling limits results.** In mid-November 35% to 52% of paid Meta leads were unworked after a week. Fix follow-up before adding budget.
- **One prepaid balance feeds everything on Meta.** When it ran out on 25 Nov, every product stopped. Normal spend is ₹13,000 to ₹14,000 a day.
- Full list of tests, winners and losers: `shared/learnings.md`. Add to it whenever a test ends.

## 5. Platform by platform

| Platform | Account | Access from Claude | Standing lessons |
|---|---|---|---|
| Meta | SETINDIABIZ 152154124583473 (INR, prepaid) | Meta Ads connector | Start from the owner's settings in `meta/quality-lead-settings-playbook.md` (age 25 to 45, business cities, small business owners or Page admins AND college-educated, manual placements). Its sample ad copy quotes prices, client counts and "guaranteed" timelines that fail section 3 until substantiated. Instant Form ads need a website URL to publish. Customer lists and lookalikes beat interest targeting on qualified-lead cost. Click-to-WhatsApp leads arrive without the ad set name in Zoho |
| Google Ads | 1859576856 (INR) | Supermetrics `AW`; status changes need the owner's approval link | Dec 2025: ₹99,927 spent, 0 won. 79% of trademark spend went to people looking for the IP India search portal. Never relaunch without phrase or exact match, the shared negative lists attached, one-per-click lead conversions, GCLID captured into Zoho, and policy-safe copy |
| Microsoft Ads | 150488150 (live), 150329248 (empty) | Supermetrics `AC` | No delivery since 24 Apr 2026. UET tag 26047336 fires but the 2026 goals have 0 conversions. Test a lead end to end before any spend; Manual CPC until 15 to 30 conversions a month |
| ChatGPT Ads | adacct_6a4a938005f0819d88f16e3e1c8c5e57 (INR) | Supermetrics `CGPTA`; the account is set to "All live changes", so writes can apply without an approval link | Platform counts about half the CRM leads; event quality 5%. Needs the `oppref` click reference carried through the form and the Conversions API before any restart. A5 rule: stop if no deal is won by 31 Dec 2026 |
| LinkedIn | 506114635 (ignore 530370581 and 502298970) | Setup reads only; performance by CSV export | One ₹25,000 test in Dec 2025. No Insight Tag conversions. Add `Advt - LinkedIn` to Zoho before launch |
| X | 18ce54c2t0g (USD) | Blocked by the Supermetrics licence; CSV export | 3 CRM leads ever. Judge only on CRM |
| Reddit | a2_h6g5l0mhl1xy | Blocked by the Supermetrics licence | Never confirmed to have run. Add `Advt - Reddit` to Zoho before launch |

## 6. Naming and tracking

- Campaign name: `<Platform>_<Objective>_<Service>_<Geo>_<Audience>_<YYYYMM>`, for example `META_Leads_IndiaEntry_US_Founders_202612`. Older Meta campaigns use `SIB-01` to `SIB-05`.
- Every ad URL carries `utm_source`, `utm_medium=cpc`, `utm_campaign`. Zoho's lead-source classifier maps these to `Advt - <Platform>` (`shared/lead-source-attribution-runbook.md`).
- Zoho `Lead_Source` values in use: `Advt - Facebook`, `Advt - Instagram`, `Advt - WhatsApp`, `Advt - Google`, `Advt - Microsoft`, `Advt - ChatGPT`, `Advt - Twitter (X)`, `Advt - Email Campaign`.

## 7. Starting a session in any product project

1. Read this playbook, `shared/learnings.md`, `shared/kpis.md` and `products/<product>/README.md`.
2. Read the changelog of every platform the product runs on.
3. Check live status through the connectors before quoting any status from a file.
4. Propose, get approval, act, log.
