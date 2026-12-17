# Trademark and IPR: PPC handover

_Handover written 17 Dec 2026; statuses below re-checked live on 17 Dec 2026 (see `2026-12-17-baseline-audit.md`). Plan: `plan.md`. Read `../../playbook.md` first._

**Product:** trademark registration and objection replies, copyright registration, provisional patent filing.
**Landing pages:** `/trademark-registration`, `/trademark-objection`, `/copyright-registration`, `/provisional-patent-filing`.

## Campaigns
| Platform | Campaign (ID) | Budget | Status |
|---|---|---|---|
| Meta 152154124583473 | SIB-02 Trademark (120247094837400449): Lists 8C (120247318106490449) ₹2,000/day; Lookalike Broad (120247701094720449) ₹2,000/day; E-com Sellers (120247613161870449) ₹1,200/day; Interest 8C (120247094867020449) ₹2,000/day, paused | ₹5,200/day across the active ad sets | ACTIVE but no delivery since 25 Nov, most likely the empty prepaid balance (₹0.01 spent 26 Nov to 16 Dec, checked 17 Dec) |
| Google Ads 1859576856 | Search \| Trademark Registration \| India (24046453436) | ₹1,000/day | Paused; 4 RSAs approved |
| Google Ads | Search \| Copyright Registration \| India (24041433549) | ₹1,000/day | Paused, never served |
| ChatGPT Ads | Trademark Registration | ₹2,000/day | Paused 24 Nov, never spent (no delivery to 16 Dec) |
| Microsoft Ads, LinkedIn, X, Reddit | None | — | — |

## Results on record
- **Baseline 1 to 25 Nov 2026 (live pull 17 Dec):** SIB-02 ₹55,216 spend, 203 Meta leads, 192 Zoho leads, 70 to 76 quality leads, CPQL ₹726 to ₹789, 6 won customers (8 deals, ₹43,200), 22 leads (11.5%) still unworked. By ad set CPQL: Lists ₹663, Lookalike ₹804 (n = 3), E-com ₹1,018, Interest ₹1,056. Break-even CPQL about ₹310 at an assumed 50% margin.
- SIB-02 is the best paid performer. 2 to 15 Nov: Lists ₹12,337, 42 CRM leads, 25 qualified, ₹493 per qualified lead; Interest ₹679 per qualified lead.
- Before the 25 Nov stop: TM Lookalike Broad ₹161 per lead, E-com Sellers ₹297, Lists ₹394.
- Google Dec 2025: ₹71,836, 0 won. 79% of visible spend went to "trademark search", "ip india" and similar portal searches; 7% to service intent.

## Where things are
- Meta: `meta/creatives/chatgpt-21-trademark-targeting.md`, `chatgpt-24-whatsapp-dpiit-trademark.md`, owner's audience, form and copy in `meta/quality-lead-settings-playbook.md` (service 2), TM-INC WhatsApp spec in `meta/history/cowork-meta-ads-project/`.
- Google: `google-ads/campaigns/chatgpt-18-trademark-usa-keywords-and-ads.md`; audit with the search-term analysis on branch `ppc/google-ads-2026-11-22` (PR #5). Shared list "2022 Trademark Negative List" (239 terms) exists but is not attached.

## Rules specific to this product
- Never target trademark attorneys, law firms, CAs or company secretaries (competitors).
- Copy in the owner's playbook says "₹1,999", "Filed in 24 Hours, Guaranteed", "50,000+ brands". These need a matching landing-page price and evidence first.
- Government fee and timeline statements must be checked against the Trade Marks Rules, 2017 (First Schedule) and the Trade Marks Act, 1999 on the day.

## International campaigns (decided 17 Dec 2026)
The owner will advertise both scenarios below. Both stay in this project as separate campaign groups; neither gets its own project unless it earns a regular budget and separate sales handling.

| | A. Foreign businesses registering in India | B. Indian clients filing abroad |
|---|---|---|
| Audience | Founders, brand owners and IP counsel outside India | Indian exporters, D2C brands, SaaS and Amazon global sellers |
| Service | Indian trademark application through Setindiabiz as agent | Madrid Protocol international application, or a direct national filing (for example USA) |
| Legal basis to check before copy | Trade Marks Act, 1999, s. 18 (application) and s. 154 (convention priority, 6 months); Trade Marks Rules, 2017 on an address for service in India (confirm the rule number) and the First Schedule fees | Trade Marks Act, 1999, Chapter IVA, ss. 36A to 36G (international applications with India as office of origin; needs an Indian basic application or registration); WIPO fee schedule in Swiss francs. For the USA, 37 CFR 2.11 requires a US-licensed attorney for foreign-domiciled applicants, so copy must not imply Setindiabiz files directly |
| Campaign naming | `<Platform>_Leads_TrademarkIndia_<Geo>_<Audience>_<YYYYMM>` | `<Platform>_Leads_TrademarkIntl_India_<Audience>_<YYYYMM>` |
| Landing page | Needs an English page for foreign applicants, with currency and time-zone-friendly contact; none exists yet | `/trademark-registration` does not cover this; a Madrid or USA page is needed. Existing draft: `google-ads/campaigns/chatgpt-18-trademark-usa-keywords-and-ads.md` |

Rules for both:
- Separate campaigns, budgets and ad schedules from the domestic SIB-02 work, so domestic results are not blurred.
- Scenario A overlaps with India Entry (FDI) audiences. A lead who wants a company or subsidiary in India belongs to that project; agree shared exclusions with it.
- Add a Zoho field or campaign tag that separates domestic, inbound and outbound trademark leads before launch (accounts project).
- Foreign-geo Google search was expensive in Dec 2025 (Subsidiary CPCs above ₹2,500): exact and phrase match, capped bids, negatives attached.
- Plan each with `/ppc-new-campaign`; build paused; owner approves.

## Open steps (17 Dec 2026)
1. **Meta account funding** (accounts project). Nothing runs until it is topped up. When it is, SIB-02 restarts at ₹5,200/day on its own; plan proposes ₹3,200/day (Lists ₹1,600, Lookalike ₹1,000, E-com ₹600). Needs owner approval before funding restarts it.
2. **Fix ad claims before restart:** align ₹1,999 (ads) with ₹2,000 (page); remove "14,000+ trademark applications filed"; keep "filed within 24 hours" only with an SLA record. Build corrected ads paused.
3. Switch the Meta ads from the V4 form back to Trademark V2 (planned 27 Nov, still pending).
4. Owner inputs: gross margin on trademark fees; whether deal `Amount` includes the government fee; confirm the plan targets.
5. Landing page fixes in `plan.md` §8 (single CTA for paid traffic, consent line, remove adult meta tag, evidence for rating and struck-through prices; copyright page disclaimer and Rules citation).
6. Google trademark test only after the five conditions in `plan.md` §6.
7. Ask sales to clear the 22 unworked November leads.
8. Plan the two international campaign groups (landing pages first) and a trademark renewal offer.
