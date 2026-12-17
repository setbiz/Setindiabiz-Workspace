# Company formation: paid ads

Handover file for the "PPC: Company formation" project. Keep it current. Rules and naming: `PPC/CLAUDE.md`.

Last updated: 17 Dec 2026.

## Scorecard

A quality lead is a Zoho lead with status Valid Lead or Proposal Sent, or one that became a won deal. Zoho is the only scorecard.

How to pull it: Zoho Leads where `Meta_Campaign` is "SIB-01 Incorporation" or "#IND 1 — Incorporation" (name before 2 Nov 2026). Converted leads need a second query with `Converted__s = true`. For non-Meta sources use `Product_Category` in ("Start Company", "Start LLP") with `Lead_Source`. COQL needs nested brackets for more than two conditions.

## Campaigns

| Platform | Campaign | ID | Budget | Status on 17 Dec 2026 |
|---|---|---|---|---|
| Meta (account 152154124583473) | SIB-01 Incorporation | 120240912969660449 | ₹3,000/day on ad set 120240912969640449 | Marked ACTIVE, not delivering since about 26 Nov: account spend limit reached |
| Google Ads (1859576856) | none | | | No spend in 90 days |
| Microsoft Ads (150488150, 150329248) | none | | | No spend in 90 days |
| ChatGPT Ads | none for this product | | | |
| LinkedIn, X, Reddit | none | | | LinkedIn not readable through Supermetrics; X and Reddit have no connector |

## Results

| Window | Spend ₹ | Zoho leads | Quality leads | Cost per quality lead ₹ | Won deals | Won ₹ |
|---|---|---|---|---|---|---|
| 18 Sep to 16 Dec 2026 | 89,961 | 461 | 85 | 1,058 | 11 | 47,758 |

Full detail: `reports/2026-12-17-baseline-audit.md`. Plan and targets: `plan.md`.

## Landing page

`https://www.setindiabiz.com/company-registration`. States ₹2,499 professional fee. Not yet used for paid traffic. Fix list is in section 6 of the baseline audit.

## Open steps

1. Owner: confirm targets in `plan.md`, gross margin on the ₹2,499 fee, and whether follow-on revenue counts.
2. "PPC Accounts and tracking": Meta account spend limit; website form source capture; Google and Microsoft conversion tracking.
3. Owner decision: how SIB-01 restarts once the spend limit is lifted (plan recommends restarting with qualifying questions on the form).
4. Sales: 12 leads with no status, created 27 Oct to 25 Nov; 163 Lost leads have no quality reason recorded.
5. Not in the repository: `PPC/playbook.md`, named in the project instructions. `PPC/CLAUDE.md` holds the rules. The `/ppc-new-campaign` skill is at `.claude/skills/ppc-new-campaign/`.
