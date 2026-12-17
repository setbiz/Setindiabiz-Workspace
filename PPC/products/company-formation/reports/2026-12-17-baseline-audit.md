# Company formation: paid ads baseline audit

Window: 18 Sep to 16 Dec 2026 (90 days, IST). Pulled 17 Dec 2026. Read-only; nothing was changed in any ad platform or in Zoho.
Labels: [Meta] Meta Ads connector, [Zoho] Zoho CRM COQL, [SM] Supermetrics, [calc] computed from those figures, [est] estimate.

## 1. Headline

- Only one paid campaign served Company formation in the window: **Meta "SIB-01 Incorporation"** (Instant Form). Google Ads and Microsoft Ads spent nothing. ChatGPT Ads has no Company formation campaign.
- SIB-01 spent **₹89,961** and produced **461 Zoho leads**, of which **85 are quality leads** (18.4%). **Cost per quality lead: ₹1,058** [calc].
- 11 won deals worth ₹47,758 came from those leads so far. Revenue is 0.53 times spend [calc], before margin. The campaign does not pay back on the first sale at today's close rate and ticket size.
- **The whole Meta ad account has stopped delivering since about 26 Nov 2026.** Every ad set shows delivery "off, account spend limit reached" [Meta]. SIB-01 is marked ACTIVE but has spent ₹0 since then, and the last Zoho lead from it is dated 25 Nov.

## 2. Spend by platform (90 days)

| Platform | Account | Company formation spend ₹ | Note |
|---|---|---|---|
| Meta | SETINDIABIZ 152154124583473 | 89,961 | SIB-01 only [Meta] |
| Google Ads | 1859576856 | 0 | No rows returned; no campaign had impressions [SM] |
| Microsoft Ads | 150488150, 150329248 | 0 | No rows returned [SM] |
| ChatGPT Ads | Setindiabiz Private Limited | 0 | ₹64,043 spent on CFO, GST, Branch and Liaison and a brand campaign; none is Company formation [SM] |
| LinkedIn | 506114635 | Not readable | Supermetrics licence does not include LinkedIn Ads |
| X, Reddit | none connected | Not readable | The repository records no campaigns on either |

Other Meta campaigns in the window, for context only: SIB-04 Annual Filings ₹1,33,311; SIB-02 Trademark ₹62,624; SIB-05 India Entry ₹41,223; India Entry US Founders ₹2,035 [Meta].

## 3. SIB-01 Incorporation in detail

Campaign 120240912969660449, ad set "SIB-01 | INC | Interest | Form | 18C" (120240912969640449), daily budget ₹3,000 [Meta]. The last change logged in `meta/changelog.md` set it to ₹1,250 on 2 Nov, so the later increase to ₹3,000 is not logged.

Zoho match: leads whose `Meta_Campaign` is "SIB-01 Incorporation" or "#IND 1 — Incorporation" (the name before the 2 Nov rename).

| Measure | Value | Source |
|---|---|---|
| Spend | ₹89,961 | [Meta] |
| Meta leads | 485 (₹185 each) | [Meta] |
| Zoho leads | 461 (452 open records + 9 converted) | [Zoho] |
| Quality leads | 85: Valid Lead 52, Proposal Sent 31, Payment Pending 2 (converted) | [Zoho] |
| Quality rate | 18.4% | [calc] |
| **Cost per quality lead** | **₹1,058** | [calc] |
| Won deals (W- stages) | 11, ₹47,758 | [Zoho] |
| Cost per won deal | ₹8,178 | [calc] |
| Revenue / spend | 0.53× | [calc] |
| Open deals (Qualified) | 3 | [Zoho] |

Won deals by product: Start Company 6 (₹28,884), Start Proprietorship 1 (₹11,375), Trademark filing 2 (₹6,000), Digital Signature 2 (₹1,499). Three more won deals (₹14,000) carry the older label "#IND 1 — Business Registration - Lead" and are left out because their leads pre-date the window.

Lead status of the 452 open records: Lost 294 (65%), Valid Lead 49, Establishing Contact 41, Postponed 28, Proposal Sent 27, no status 12, Payment Pending 1.

By 30-day block (open records only):

| Block | Spend ₹ | Zoho leads | Quality | Quality rate | Spend per quality lead ₹ |
|---|---|---|---|---|---|
| 18 Sep to 17 Oct | 38,957 | 200 | 24 | 12% | 1,623 |
| 18 Oct to 16 Nov | 27,573 | 142 | 23 | 16% | 1,199 |
| 17 Nov to 16 Dec (delivery stopped about 26 Nov) | 23,431 | 110 | 29 | 26% | 808 |

Read the trend with care. Recent leads have had less time to be marked Lost, so the latest block flatters. The layer-2 targeting applied on 2 Nov may also be helping; the data cannot separate the two yet.

Ads (90 days) [Meta]: "INC-F1 | Rs2499 + GST | Form" ₹62,045, 346 leads, ₹179 each. "R2 | INC | C1 | cr-1v2 Price first within 7 days" ₹17,650, 84 leads, ₹210 each. Two C2 ads spent under ₹1,000 together. Zoho does not let quality be split by ad from this query set; that is a follow-up.

## 4. Lead handling

- **Not yet worked: 12 of 461 leads (2.6%) have no status.** All were created between 27 Oct and 25 Nov, so each is more than three weeks old [Zoho].
- A further 41 (9%) sit at Establishing Contact.
- Of 294 Lost leads, 163 have RM Quality blank or "Still Evaluating", so the reason for the loss is not recorded [Zoho]. Without it, bad targeting cannot be told apart from slow follow-up.
- Unworked share is low, so sales capacity is not the constraint today. Lead quality and close rate are.

## 5. Website leads for the same product (context, not paid)

Zoho leads with Product Cat "Start Company" or "Start LLP" in the window: Direct about 79, Self - Web Chat about 42, SEO - Google 1 [Zoho]. One SEO lead against 79 Direct on the main service page suggests the website form is not capturing the referrer or UTM values. Direct Start Company leads reach quality at 25% (18 of 72) [calc], against 18.4% for SIB-01. No lead in the window carries `Advt - Google` or `Advt - Microsoft` for this product.

## 6. Landing page review: /company-registration

Reviewed from the stored copy fetched 16 Dec 2026. Page speed and the live form submission were not tested because this workspace cannot reach setindiabiz.com directly. SIB-01 uses a Meta Instant Form, so this page currently receives no paid traffic.

Good:
- Title "Private Limited Company Registration in India | Setindiabiz", single H1, 14 H2s, 19 FAQs.
- Price is stated: professional fee ₹2,499, with DSC, government fee, stamp duty and GST extra, and a worked example of about ₹7,050 for Delhi. This matches the ad "Rs2499 + GST".
- States that Setindiabiz is an independent consultancy, not a government body, and that only the Registrar approves incorporation.
- Sections of the Companies Act, 2013 and the Companies (Incorporation) Rules, 2014 are cited throughout.

To fix before paid traffic is sent here:
1. "India's most trusted business structure" is an unsubstantiated superlative (Consumer Protection Act, 2019, s. 2(28)). Reword.
2. The page shows a Google rating of 4.6; `shared/business-context.md` records 4.8 from the home page. Use one current figure with a dated screenshot on file.
3. The form has a privacy note and policy link but no explicit consent line. Add one sentence of consent to be contacted by call, WhatsApp and email.
4. Seven different calls to action (form, call, WhatsApp, schedule, call back, quotation, cost calculator). A paid landing version should keep the form and WhatsApp only.
5. Confirm with a test lead that UTM values and click IDs (gclid, fbclid, msclkid) reach Zoho `First_Visited_URL` and the UTM fields. See section 5.
6. Statutory figures on the page (name reservation ₹1,000, PAN ₹66, TAN ₹77, INC-20A within 180 days under s. 10A, s. 446B relief) were not re-checked against MCA sources in this audit. They must be checked on the day any ad or page copy that repeats them is written.

## 7. Limits of this audit

- Deal `Amount` may include government fees (open question in `shared/business-context.md`), so revenue is an upper bound.
- "Won" means stages starting W- (W-Login, W-Finance, W-SKV, W-SPI). This assumption is still unconfirmed.
- Valid Lead is an intermediate status. Some of today's 52 will later move to Lost.
- `PPC/playbook.md` and the `/ppc-new-campaign` skill named in the project instructions do not exist in the repository. `PPC/CLAUDE.md` was used for the naming convention and rules.
