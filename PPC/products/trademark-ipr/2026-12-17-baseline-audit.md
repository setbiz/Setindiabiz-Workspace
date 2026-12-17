# Trademark and IPR: baseline audit, 17 Dec 2026

Pulled live on 17 Dec 2026 (IST) through the Meta Ads connector, Supermetrics (Google Ads `AW`, Microsoft Ads `AC`, ChatGPT Ads `CGPTA`) and Zoho CRM (COQL). No personal data is recorded here; Zoho record IDs are not copied.

**Definitions.** Quality lead = Zoho `Lead_Status` of `Valid Lead` or `Proposal Sent`, or the lead became a won deal. Won deal = deal stage starting `W-` (W-Login, W-Finance and so on), as in `shared/business-context.md`. Unworked = `Lead_Status` empty or `Establishing Contact`.

## 1. Live status by platform

| Platform | Trademark / IPR campaigns | Status on 17 Dec | Spend 1 Nov to 16 Dec |
|---|---|---|---|
| Meta 152154124583473 | SIB-02 Trademark (120247094837400449) | Campaign and 3 ad sets ACTIVE (Interest ad set PAUSED), but **no delivery since 25 Nov**: the whole account spent ₹0.01 from 26 Nov to 16 Dec, most likely because the prepaid balance is still empty (balance not readable from here) | ₹55,215.89 (all before 26 Nov) |
| Google Ads 1859576856 | Search \| Trademark Registration \| India; Search \| Copyright Registration \| India | Both PAUSED | ₹0 |
| Microsoft Ads 150488150 | None for trademark | No delivery | ₹0 |
| ChatGPT Ads | Trademark Registration | No delivery (only CFO, GST and Branch & Liaison show activity in the period) | ₹0 on trademark |
| LinkedIn, X, Reddit | None | Not set up for this product | ₹0 |

Live SIB-02 ad sets and daily budgets (Meta): Lists ₹2,000; Lookalike Broad ₹2,000; E-com Sellers ₹1,200; Interest ₹2,000 (paused). If the account is topped up, these would restart at about ₹5,200 a day without any further change.

## 2. Meta SIB-02, 1 to 25 Nov 2026 (Zoho is the scorecard)

| Ad set | Spend ₹ | Meta leads | Zoho leads | Quality leads | Unworked | Cost per quality lead ₹ | Won customers (deals) | Won ₹ |
|---|---|---|---|---|---|---|---|---|
| Lists \| 8C | 29,833.86 | 103 | 98 | 45 | 8 | 663 | 2 (3) | 27,700 |
| Interest \| 8C | 15,841.42 | 57 | 54 | 15 | 10 | 1,056 | 2 (2) | 3,500 |
| E-com Sellers | 7,128.10 | 28 | 27 | 7 | 3 | 1,018 | 0 | 0 |
| Lookalike Broad (from 24 Nov) | 2,412.51 | 15 | 13 | 3 | 1 | 804 (n = 3) | 2 (3) | 12,000 |
| **Total** | **55,215.89** | **203** | **192** | **70** | **22 (11.5%)** | **789** | **6 (8)** | **43,200** |

Notes on the numbers:
- Quality leads are counted in the Leads module. Leads converted to deals may not appear there, so the true count is between 70 and 76 (adding the 6 won customers). Cost per quality lead is therefore ₹726 to ₹789.
- Won ₹ is the Zoho deal `Amount`. It is not confirmed whether this includes the government fee. One Lists deal (₹6,700) is a Section 8 incorporation, not a trademark, from a trademark lead.
- Cost per won customer: ₹55,216 / 6 = **₹9,203**. Won ₹ / spend = **0.78×**. The November cohort is still maturing (10 leads are `Postponed`, 55 `Valid Lead`), so this will rise.
- Unworked leads: 22 of 192 (11.5%) still have no status or `Establishing Contact` three to six weeks after arrival. Interest is worst (10 of 54).
- Meta-reported weekly CPL: ₹282, ₹262, ₹247, ₹308 (weeks from 1, 8, 15, 22 Nov).
- Top disqualification reasons seen: Avoiding Call, Not Interested, Other CA (already has a consultant), Plan Drop, Inquired by Mistake. "Other CA" appears often enough to check whether professionals are still reached despite the playbook rule.

Earlier won deals tagged SIB-02 (Oct, old ad sets `Form | IN` and the `- Copy` campaign): 5 deals, ₹14,000 in Oct to early Dec. They are outside this baseline window.

### Unit economics (estimate)
- Quality lead to won customer: 6 / 70 = **8.6%**.
- Average won value per customer: ₹43,200 / 6 = **₹7,200**.
- Break-even cost per quality lead = 8.6% × ₹7,200 × gross margin. At an **assumed** 50% margin that is about **₹310**, against ₹726 to ₹789 actual. At first-deal value, SIB-02 is not yet paying back. It needs either a lower cost per quality lead, a higher quality-to-won rate, a higher value per customer (renewals, objections, other services), or a confirmed margin that is higher than 50%.

## 3. Ads in SIB-02 (live creatives, checked 17 Dec)

All four checked creatives send to `/trademark-registration` with `utm_source=meta&utm_medium=cpc&utm_campaign={{campaign.name}}&utm_content={{ad.name}}` (one older Lists creative has no `url_tags`). Lead forms capture Meta campaign and ad set into Zoho correctly (`Meta_Campaign`, `Meta_Ad_Set` populated on all 192 leads).

| Statement in the ad | Check | Status |
|---|---|---|
| "Government fee ₹4,500 per class for individuals, startups and small enterprises (₹9,000 for others)" | Trade Marks Rules, 2017, First Schedule, entry 1 (TM-A): e-filing ₹4,500 for individual/startup/small enterprise, ₹9,000 in all other cases, per class per mark. Confirmed on ipindia.gov.in "Forms & Official Fees" on 17 Dec 2026; no amendment shown | OK, but say "e-filing" (physical is ₹5,000 / ₹10,000) |
| "valid for 10 years and can be renewed" | Trade Marks Act, 1999, s. 25(1) and (2) | OK |
| "Use ™ once filed; ® only after registration" | Use of ® for an unregistered mark is an offence under s. 107 | OK |
| "Professional fee ₹1,999 + GST" | Landing page shows Basic pack **₹2,000** with a struck-through ₹2,500 | **Mismatch.** Align ad and page on one price |
| "14,000+ trademark applications filed" | No evidence on file | **Remove** until substantiated (Consumer Protection Act, 2019, s. 2(28); CCPA Misleading Advertisements Guidelines, 2022) |
| "Filed within 24 hours of receiving complete documents" | No process record on file | Keep only with a written internal SLA record |
| "Free trademark search" | Service promise | Confirm the search is included in every pack |

## 4. Landing pages

### `/trademark-registration` (used by every SIB-02 ad)
- **Message match:** good. H1 "Trademark Registration in India: Brand Name & Logo", government fees shown with the Trade Marks Rules, 2017 cited.
- **Mobile speed:** Ubersuggest PageSpeed (mobile) LCP 2.5 s, FCP 2.1 s, TBT 0 ms, CLS 0, Speed Index 5.2 s; field data "average" for LCP and INP. Opportunities: redirects (630 ms), unused CSS (300 ms). The audit tool may have scored the domain rather than this exact URL.
- **One clear action:** no. Six button labels (Explore Pricing, Schedule Consultation, Request a Quotation, Request a Call Back, Get Started ×3, Submit) plus phone, WhatsApp and email. For paid traffic, one form plus one WhatsApp button is enough.
- **Consent notice:** "How we handle your details: read our privacy policy." There is no statement of purpose and nothing that covers ad measurement or retargeting (SPDI Rules, 2011, r. 5(3); DPDP Act, 2023, s. 5 once in force).
- **Claims:** "Google rating 4.6 out of 5" (business-context says 4.8: needs a dated screenshot); strikethrough "Save ₹500 / ₹1,500 / ₹3,000" prices need evidence that the higher price was actually charged, or they are a misleading reference price (CCPA Guidelines, 2022; Dark Patterns Guidelines, 2023, "false urgency"/"drip pricing" family). "Trademark Registration 100% Online Process" is fine.
- **Disclaimer:** present: "Setindiabiz is an independent consultancy, not a government body or law firm", with filings by a registered trade marks agent or advocate (s. 145).
- **Small points:** the page names Form TM-M both for the agent authorisation and for expedited examination. The First Schedule confirms TM-M for expedited examination under rule 34 (entry 7). TM-M is the general request form under the 2017 Rules, so both uses may be right, but the page should say they are separate filings; confirm the authorisation form against the Rules before editing. A meta tag `meta-ya:ovs:adult` is set to 1, which could trigger ad review flags; remove it.
- **UTM and click IDs into Zoho:** Google Tag Manager GTM-WKF7QJSK is present. Hidden fields for `gclid`, `fbclid` and UTMs could not be confirmed from the page text, and this session's network cannot load the page directly. Meta Instant Form leads do not depend on it. **Before any Google spend,** submit a test lead with `?utm_source=google&utm_medium=cpc&gclid=TEST` and check the Zoho record (accounts project).

### `/copyright-registration` (Google campaign built, paused)
- H1 "Copyright Registration 100% Online IPR Services". No "private firm, not government" disclaimer. The fee line says the fee is "as per the second schedule of the act"; the fee schedule is in the Copyright Rules, 2013, not the Copyright Act, 1957. Fix before any spend.

### `/trademark-objection`, `/provisional-patent-filing`
Not reviewed in this pass; no campaign uses them today.

## 5. Other signal in Zoho
Trademark renewal deals are arriving in volume (more than 25 `Trademark Renewal India` deals created 7 to 17 Dec, mostly `Qualified`, `Lead_Source` empty). They are not from ads. Renewal (Trade Marks Act, 1999, s. 25; Form TM-R, ₹9,000 e-filing per class) is a candidate offer for paid search.

Sources: [IP India, Forms & Official Fees](https://ipindia.gov.in/pages/trade-marks/learn/forms-and-official-fees) (Trade Marks Rules, 2017, First Schedule), fetched 17 Dec 2026.
