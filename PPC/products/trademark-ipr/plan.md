# Trademark and IPR: PPC plan (v1, 17 Dec 2026)

Baseline and evidence: `2026-12-17-baseline-audit.md`. Rules: `../../playbook.md`. Every target below is a **proposal for the owner to confirm**; figures marked "estimate" are not measured.

## 1. Goal and scorecard
More quality leads every month at a falling cost per quality lead, judged only in Zoho CRM.
- Quality lead = `Lead_Status` Valid Lead or Proposal Sent, or a won deal.
- Weekly report: spend, Zoho leads, quality leads, cost per quality lead (CPQL), won deals and ₹, share unworked, by platform and ad set; compared with the previous week and with target.

## 2. Where we start (Nov 2026, Meta SIB-02 only)
₹55,216 spend, 192 Zoho leads, 70 to 76 quality leads, **CPQL ₹726 to ₹789**, 6 won customers (₹43,200), 11.5% of leads unworked. Break-even CPQL at an assumed 50% margin is about ₹310 on first-deal value (estimate). Meta has delivered nothing since 25 Nov most likely because the prepaid balance is empty.

## 3. Targets (proposed)

| Month | Platforms live | Spend (estimate) | Quality leads | CPQL | Other gates |
|---|---|---|---|---|---|
| Jan 2027 | Meta SIB-02 | ₹1,00,000 (₹3,200/day) | ≥ 120 | ≤ ₹750 | Unworked ≤ 10% after 7 days |
| Feb 2027 | Meta + Google TM test | ₹1,30,000 | ≥ 160 | ≤ ₹650 | Quality-to-won ≥ 10% on the Jan cohort |
| Mar 2027 | Meta + Google if it passed | ₹1,50,000 | ≥ 200 | ≤ ₹550 | Won ₹ / spend ≥ 1.0× on the Jan cohort |

The long-run target is CPQL at or below break-even. That figure needs the owner's gross margin on trademark professional fees and an answer on whether deal `Amount` includes the government fee.

## 4. Audiences
| Audience | Platform | Evidence | Plan |
|---|---|---|---|
| Customer lists (Lists 8C) | Meta | Best: CPQL ₹663, 2 won customers | Keep as the core; only lists with a recorded source and notice (IT Act s. 43A, SPDI Rules r. 5) |
| Trademark lookalike, all India | Meta | 3 quality leads, 2 won from ₹2,413 in 2 days (too small to judge) | Main scaling test once funded |
| Interest (business owners, 8 cities) | Meta | CPQL ₹1,056, most unworked | Keep paused |
| E-commerce sellers | Meta | CPQL ₹1,018, 0 won | Reduce to ₹600/day or pause after 2 more funded weeks with no win |
| Search intent: "trademark registration", "register brand name", "trademark renewal" (exact and phrase) | Google | Dec 2025: 79% of spend went to IP India portal searches | Test only after the conditions in §6 |
| Foreign applicants into India; Indian brands filing abroad | Google, LinkedIn, Meta | None yet | Later, per the README's international section; landing pages first |
| Exclude | All | "Other CA" is a frequent loss reason | Exclude lawyers, CAs, CSs and trademark agents (job titles, interests) |

## 5. Budget split (proposed for Jan 2027, total ≈ ₹1,00,000)
- Meta SIB-02: ₹3,200/day: Lists ₹1,600, Lookalike Broad ₹1,000, E-com Sellers ₹600.
- Google Trademark Search: ₹0 in January; ₹1,000/day from February only if §6 is done.
- ChatGPT, Microsoft, LinkedIn, X, Reddit: ₹0 for this product until Meta and Google have a stable CPQL.
- Move money each week toward the ad set with the lowest CPQL that also produces won deals; no ad set gets more budget while its unworked share is above 15%.

## 6. Conditions before any Google spend
1. Test lead from `/trademark-registration?utm_source=google&utm_medium=cpc&gclid=TEST` arrives in Zoho as `Advt - Google` with the GCLID stored (accounts project).
2. Exact and phrase match only; the shared "2022 Trademark Negative List" attached plus portal terms (ip india, search, status, login, public search, tm search, journal).
3. One-per-click lead conversion as the bidding goal; manual or capped CPC to start.
4. Copy reviewed for the government-services policy ("private firm, not Government").
5. Owner approval of budget and start date.

## 7. Offers and copy
- Lead offer: free trademark search and a written estimate (professional fee + government fee at actuals + GST).
- Price in ads only if it matches the page to the rupee. Today the ads say ₹1,999 + GST and the page says ₹2,000: fix one of them.
- Government fees, when quoted, cite the Trade Marks Rules, 2017, First Schedule, entry 1 (TM-A e-filing ₹4,500 individual/startup/small enterprise, ₹9,000 others, per class). Verified on ipindia.gov.in on 17 Dec 2026; re-check on the day any new copy is written.
- Remove "14,000+ trademark applications filed" until there is evidence (Consumer Protection Act, 2019, s. 2(28)).
- New angle to test: **trademark renewal** (Act s. 25; Form TM-R ₹9,000 e-filing per class; surcharge ₹4,500 within the 6-month grace period). Zoho shows strong organic renewal demand in December.

## 8. Landing pages
| Page | Use | Before spend |
|---|---|---|
| `/trademark-registration` | All trademark ads | One form + one WhatsApp button above the fold for paid visitors; consent line covering purpose; remove the `meta-ya:ovs:adult` tag; evidence for the 4.6 rating and the struck-through prices, or remove them |
| `/copyright-registration` | Google copyright campaign (paused) | Add the private-firm disclaimer; cite Copyright Rules, 2013 for fees |
| New: trademark renewal section or page | Renewal test | Draft copy, FAQ, schema and SEO title in a later thread |
| New: international pages | Inbound and outbound groups | See README |

Proposed consent line for the form (draft, needs the owner's and counsel's review): "By submitting, you agree that Setindiabiz may contact you by phone, WhatsApp or email about this enquiry and may use your details to measure our advertising. See our privacy policy." (SPDI Rules, 2011, r. 5(3); prepares for DPDP Act, 2023, s. 5.)

## 9. Tests queued (each goes through `/ppc-new-campaign` before build)
| # | Test | Expected effect | Check |
|---|---|---|---|
| T1 | Lists vs Lookalike Broad at equal budget, 14 funded days | Find which scales below ₹700 CPQL | 14 days after funding |
| T2 | Price-led vs search-led creative (₹ fee vs "free trademark search") | Price-led should raise quality share (fewer "Pricing" losses) | 14 days |
| T3 | Form V2 (higher intent questions) vs current V4 | Fewer "Inquired by Mistake"/"Avoiding Call" | 14 days |
| T4 | Google trademark exact/phrase, ₹1,000/day | First Google quality leads; stop if CPQL > ₹1,000 after ₹15,000 | ₹15,000 spent |
| T5 | Renewal offer | New quality-lead source | After page is live |

Finished tests go into `../../shared/learnings.md`.

## 10. Sales capacity signal
At the January target (120 quality leads from about 250 Zoho leads, estimate), sales must work about 60 new trademark leads a week. If unworked leads stay above 10% after 7 days, the next step is more sales staff, not more budget.
