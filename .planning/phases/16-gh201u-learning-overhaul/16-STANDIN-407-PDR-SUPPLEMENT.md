# Stand-in notes for GH201-407-26: Supplement to PDR Paper

**Status:** Unofficial stand-in, written 2026-12-16. **This is not the SOA study note and was not written from it.** It was built only from free public sources (listed at the bottom) to cover what a "supplement" to the 2007 AAA PDR paper most plausibly updates. If the real SN407 ever turns up, it wins on every conflict.

**Syllabus slot:** Reserving, LO 1f: "Describe, calculate, and evaluate non-IBNR types of reserves and explain when each is required." Game slot: Section 3 (Surge), lesson `S3.L407`.

**How to read the source tags**
- `[PDR07]` the 2007 AAA discussion paper (already on the syllabus, so anything tagged this way *is* testable)
- `[ASOP42]` ASOP No. 42, revised 2018 (ASOP 42 is also on the syllabus in Section 3)
- `[AAA13]`, `[HW20]`, `[CNC24]`, `[AAA02]` outside sources, see list at the bottom
- `[inference]` my own reasoning from the rules. Not from a source. Treat as lower confidence.

---

## 0. The one-paragraph version

A premium deficiency reserve (PDR) pulls a known future loss into today's financials. The 2007 paper is still the backbone. What moved since 2007: (1) ASOP 42 was rewritten in 2018 and now has a full PDR section, (2) the accounting citations were renumbered (SSAP 54 became 54R, FAS 60 became ASC 944-60), and (3) the ACA and Medicare Advantage created the textbook modern PDR case: a calendar-year contract with rates locked months ahead, so you know at December 31 that next year loses money.

---

## 1. LIST

### 1.1 Sources of PDR guidance (then vs now)

| 2007 paper cited | What it is today | Source |
|---|---|---|
| ASOP 42 (2004) | **ASOP 42 revised**, adopted March 2018, effective for valuation dates on or after **August 1, 2018**. New title: *Health and Disability Actuarial Assets and Liabilities Other Than Liabilities for Incurred Claims* | [ASOP42] |
| SSAP No. 54 | SSAP No. 54**R** (same PDR concept, paragraphs renumbered, check current numbering before quoting a paragraph number) | [PDR07], [inference] on numbering |
| FAS 60 | ASC 944-60 after the 2009 FASB codification | [inference], from general knowledge, not fetched |
| NAIC Health Reserves Guidance Manual (HRGM) | Still the NAIC's how-to manual for health reserves | [PDR07] |
| NAIC Health Insurance Reserves Model Regulation | Still the model reg behind gross premium valuation | [PDR07] |

### 1.2 The eleven PDR considerations in ASOP 42 (2018), section 3.5

1. **Blocks of business** (3.5.1)
2. **Time period** (3.5.2)
3. **Exposure** (3.5.3)
4. **Premium rate changes** (3.5.4)
5. **Claim trend** (3.5.5)
6. **Risk-sharing arrangements** (3.5.6)
7. **Interest rates** (3.5.7)
8. **Reinsurance** (3.5.8)
9. **Taxes** (3.5.9)
10. **Non-claim expenses** (3.5.10)
11. **Applicable authority** (3.5.11)

Memory hook: **B-TEP-CRIRT-NA** is ugly, so use the story instead: *pick the Block and Time period, project Exposure, Premium, and Claims, then adjust for Risk sharing, Interest, Reinsurance, Taxes, Expenses, and check the Authority.*

### 1.3 The four statutory reporting lines for PDR (HRGM, per the 2007 paper)

Comprehensive major medical, long-term care, income protection (disability), limited benefit plans. A deficiency in one line **cannot** be offset by profit in another. [PDR07]

### 1.4 Modern situations that trigger a PDR look

- Calendar-year individual/small group ACA rates filed months before the year starts [AAA13]
- Medicare Advantage bids locked in June for the next calendar year [CNC24], [inference]
- Multi-year rate guarantees
- Guaranteed-issue business written at a known loss [PDR07]
- A block in start-up or wind-down that can't carry its expenses [PDR07]

> **Exam answer:** Sources of PDR guidance are ASOP 42, SSAP 54R (statutory), ASC 944-60 (GAAP, formerly FAS 60), the NAIC Health Reserves Guidance Manual, and the Health Insurance Reserves Model Regulation. ASOP 42 says to consider blocks of business, time period, exposure, premium rate changes, claim trend, risk-sharing arrangements, interest, reinsurance, taxes, non-claim expenses, and applicable authority.

---

## 2. DESCRIBE

### 2.1 Definition

- **ASOP 42 (2018), 2.10:** a liability for the shortfall, if any, between *future revenues plus current reserves* and *future claims plus related expenses*. [ASOP42]
- **SSAP 54 (as quoted in the 2007 paper):** required when expected claims, claim adjustment expenses, and administration costs exceed premiums for the remainder of the contract period. Booked as a charge to operations. [PDR07]

Plain version: if the block is a losing bet you're already committed to, book the loss now.

### 2.2 When it's required

- A block shows near-term losses, **or** it looks fine near-term but loses over the projection because of long-term guarantees. [PDR07]
- A PDR may be needed **before the contract period even starts** if you're already committed. Both SSAP 54 and ASOP 42 say this. [PDR07], [ASOP42]
- Existing contract reserves and future premium can make a PDR unnecessary. [PDR07]

### 2.3 Block of business / grouping

- Statutory rule: group by how contracts are **marketed, serviced, and measured**. No offsetting across groupings. [PDR07]
- ASOP 42 adds characteristics to consider: benefit type, contract type, demographic grouping, length of rate guarantee. The block must be **large enough to be material** to the entity. [ASOP42]
- Two levels in the 2007 paper: a *testing* level (fine-grained projections) and a *reporting* level (rolled up to the four statutory lines). [PDR07]
- Under the ACA, issuers read "marketed, measured and serviced" differently. On-exchange and off-exchange products may or may not be separate blocks. [AAA13]

### 2.4 Time period

- Starts at the **valuation date**. [ASOP42], [PDR07]
- Ends based on: contract end, anticipated renewal, and when the block stops needing a PDR. [ASOP42]
- SSAP 54 limits the test to the **remainder of the contract period**. A gross premium valuation can look further out. [PDR07]
- "Remainder of the contract period" is ambiguous (rate guarantee period vs renewability period). The Academy flagged this back in 2002 and it never got a crisp answer. [AAA02]

### 2.5 Risk-sharing arrangements (the biggest post-2007 expansion)

- 2004 ASOP 42 talked about **provider** risk sharing: expected provider payouts are an expense, and amounts due *from* providers count only if collectible. [PDR07]
- 2018 ASOP 42 widens it to arrangements with **providers, government bodies, and employers**, and adds a definition and guidance on **collectability** plus a new "reliance on experts" section (3.16) to support it. [ASOP42]
- Why it matters: risk adjustment, reinsurance, and risk corridor receivables are government risk-sharing. If you overestimate a risk adjustment receivable, you overstate future revenue and **understate the PDR**. [AAA13]
- Real-world proof that collectability matters: risk corridor collections averaged well below 10% until the Supreme Court ruled for plans in April 2020. [HW20]

### 2.6 Premium rate changes

- Assumed increases must be reasonable versus projected claim costs and the entity's expectations, considering market conditions, regulation, and rate guarantees. [ASOP42]
- Under ACA rate review, assuming a big rate increase in six months only works if management has actually proposed it and no regulator stands in the way. [AAA13]

### 2.7 Expenses, interest, reinsurance, taxes

- **Expenses:** look at the entity's total expenses. If a deficient block only gets part of the expense load, verify the other blocks really cover the rest. [ASOP42]. The 2007 paper frames this as direct costs always in, plus allocable indirect/overhead that some business must support. [PDR07]
- **Interest:** if discounting, consider the projection period and market conditions. [ASOP42]. Statutory disclosure must say whether anticipated investment income was used. [PDR07]
- **Reinsurance:** consider expected effects and changes in reinsurance premiums. Usually net of reinsurance. [ASOP42], [PDR07]
- **Taxes:** see the Compare section. The two sources point in different directions.

### 2.8 Disclosure and documentation

- Statutory: disclose the PDR amount and whether anticipated investment income was used. [PDR07]
- Document groupings, assumptions, and projection period **even when the answer is zero**. [PDR07]
- ASOP 42 section 4 points to ASOP 23 and ASOP 41 and asks for disclosure of significant risks and uncertainties, explicit adverse-deviation provisions, and material changes in assumptions or methods. [ASOP42]
- PDRs sit in the aggregate policy reserves line of the health statement, so they appear to fall inside the appointed actuary's opinion. [AAA02]

> **Exam answer:** A PDR is a liability for the shortfall between future revenues plus current reserves and future claims plus expenses. It is required when expected claims, claim adjustment expenses, and administrative costs exceed premiums for the remainder of the contract period, including contracts committed but not yet effective. Contracts are grouped consistent with how they are marketed, serviced, and measured, and deficiencies are not offset by profits in other groupings.

---

## 3. COMPARE / CONTRAST

### 3.1 2007 paper vs ASOP 42 (2018)

| Topic | 2007 AAA paper | ASOP 42 (2018) |
|---|---|---|
| Authority | Non-binding discussion paper | Binding standard of practice |
| Risk sharing | Provider risk sharing | Providers **+ government + employers**, with collectability guidance |
| Taxes | Calculate without income tax effects; tax goes through deferred tax accounting (SSAP 10) | **Consider** the effect of assumed losses on taxes; a tax credit **may be included where appropriate** |
| Grouping | "Marketed, serviced, measured"; testing vs reporting level | Same idea, plus the block must be **material** to the entity |
| Expenses | Direct + allocable indirect; long discussion of start-up/wind-down problems | Check total entity expenses; make sure other blocks cover what the deficient block doesn't |
| Use | Financial reporting | Financial reporting **or management reporting** |

Sources: [PDR07], [ASOP42]

**The tax row is the one to watch.** If an exam question asks about taxes and you only have the 2007 paper, answer from the paper and note that ASOP 42 allows a tax effect where appropriate. [inference] on exam strategy.

### 3.2 Statutory vs GAAP

| | Statutory | GAAP |
|---|---|---|
| Goal | Solvency | Going-concern earnings, recognize a contingent obligation |
| Conservatism | Unclear whether margins are allowed | FAS 60 bars booking a loss that creates future income, so assumptions should be best estimate |
| Investment income | May be included; must disclose | Company policy choice that must be disclosed (Centene **excludes** expected investment income) |
| Grouping words | Marketed, serviced, measured | Acquired, serviced, and measured for profitability |

Sources: [PDR07], [CNC24]

### 3.3 PDR vs contract reserve vs claim reserve

| | PDR | Contract reserve | Claim reserve / liability |
|---|---|---|---|
| Covers | Future losses on committed business | Pre-funding of rising claim costs under level premiums | Claims already incurred |
| Trigger | Premium inadequacy | Policy design (issue-age rating, long guarantees) | Any incurred-but-unpaid claim |
| Looks | Forward, block level | Forward, policy level | Backward |
| Interaction | Existing contract and claim reserves are counted *before* a PDR is needed | Can absorb a deficiency | Not available to fund future losses |

Sources: [PDR07]. PDR vs contract reserve was a real Nov 2025 exam part per the curriculum map.

### 3.4 PDR test vs gross premium valuation (GPV)

- PDR: stops at the end of the contract period. GPV: the "ultimate test of reserve adequacy", can run the life of the block and allows reasonable future rate increases. [PDR07], [AAA02]
- SSAP 54 treats them as two separate requirements with the same purpose. [AAA02]

> **Exam answer:** Under the 2007 paper the PDR is calculated before income tax, with tax effects handled through deferred tax accounting; ASOP 42 (2018) says the actuary should consider the tax effect of assumed losses and may include a tax credit where appropriate. ASOP 42 also extends risk-sharing considerations from providers to governmental and employer arrangements and requires collectability to be reflected.

---

## 4. CALCULATE

### 4.1 The formula

```
Deficiency = PV(future claims + claim adjustment expense + admin/maintenance expense)
           - PV(future premium and other revenue, incl. collectible risk-sharing receipts)
           - existing claim and contract reserves held for the block
PDR = max(0, Deficiency)      tested per grouping, no cross-group offset
```
Built from the HRGM test as described in [PDR07] and the ASOP 42 definition [ASOP42].

### 4.2 Worked example A: locked calendar-year contract (illustrative, my numbers)

Valuation date 12/31/2026. An MA plan's 2027 bid is locked. Projection for 2027:

| Item | $M |
|---|---:|
| Revenue (CMS payments + member premium) | 1,000 |
| Claims | 930 |
| Claim adjustment expense | 20 |
| Maintenance/admin expense | 75 |
| Risk-sharing receivable from providers, booked | 10 |
| ...of which reasonably collectible | 4 |

Steps:
1. Costs = 930 + 20 + 75 = **1,025**
2. Revenue = 1,000 + **4** (collectible part only) = **1,004**
3. Deficiency = 1,025 - 1,004 = **21**. PDR at 12/31/2026 = **$21M**.

Named traps (these become the wrong options in the quiz):
- Using the full $10M receivable gives **$15M** (ignores collectability).
- Leaving out maintenance expense gives a $54M *profit*, so **$0** (expenses must be in).
- Waiting until 1/1/2027 to book it gives **$0 at year-end** (ignores "committed but not yet effective").

### 4.3 Worked example B: grouping (from the 2007 paper, Appendix III)

2006 projected results, $000s: Group LTD **-15**, Group LTC **+17**, Individual major medical **-19**, Group dental **+15**.

- LTD and LTC are different reporting lines. LTC's +17 can't rescue LTD. PDR for LTD = **15**.
- Add individual major medical on its own: total reporting PDR = 15 + 19 = **34**.
- If individual major medical is combined with dental in one grouping: -19 + 15 = -4. Total reporting PDR = 15 + 4 = **19**.

Lesson: grouping changes the answer by 15. That is why regulators care how you group. [PDR07]

### 4.4 Worked example C: run-off (from the 2007 paper)

Group LTD projects a loss of $15K in 2006 and $6K in 2007. With no discounting, PDR at 12/31/2005 = **$21K**. As 2006 plays out to plan, release $15K, leaving $6K. [PDR07]

### 4.5 Worked example D: a real one (Centene)

- December 2023: recorded a **$250M** PDR for the **2024** Medicare Advantage contract year.
- December 2024: recorded a **$92M** PDR for the **2025** contract year.
- Net change in the PDR during 2024 = 92 - 250 = **-$158M** (a release that helps 2024 earnings while the 2024 losses it was built for flow through). [CNC24]

> **Exam answer:** PDR = expected claims + claim adjustment expenses + maintenance expenses − expected premium and collectible risk-sharing recoveries − existing reserves, floored at zero, calculated separately for each contract grouping with no offset for profitable groupings. PDR = 930 + 20 + 75 − 1,000 − 4 = $21M.

---

## 5. CRITIQUE

Memo excerpts and what's wrong with each. These are the "spot the flaw" cards.

| Memo says | Flaw | Source |
|---|---|---|
| "Our profitable dental block offsets the major medical deficiency, so no PDR." | Can't offset across groupings unless they're genuinely marketed, serviced, and measured together. | [PDR07] |
| "2027 contracts aren't effective yet, so there's nothing to reserve at 12/31/2026." | A PDR may be required before the contract period starts once the entity is committed. | [PDR07], [ASOP42] |
| "We included the full risk adjustment receivable in future revenue." | Must reflect collectability and estimation risk. Overstating the receivable understates the PDR. | [ASOP42], [AAA13] |
| "We assumed a 25% rate increase mid-year to cure the deficiency." | Rate increases must be reasonable given regulation, rate review, and what management has actually proposed. | [ASOP42], [AAA13] |
| "Only direct expenses were charged to the deficient block." | Then show the remaining blocks cover the leftover overhead. Otherwise the entity-level expenses aren't funded. | [ASOP42], [PDR07] |
| "We added a 10% margin to be safe." (GAAP) | GAAP shouldn't book a loss that manufactures future income. Best estimate. | [PDR07] |
| "No PDR was needed, so no documentation was kept." | Document groupings, assumptions, and period even when the result is zero. | [PDR07] |
| "We split the block into tiny groups so each one tests separately." | Groupings should be manageable and the block material to the entity. Over-splitting creates false positives. | [ASOP42], [AAA02], [PDR07] |

The 2007 paper's own framing for critique questions: a good PDR process minimizes **false positives** (booking a PDR you didn't need) and **false negatives** (missing one you did), and those two goals pull against each other. [PDR07]

> **Exam answer:** The approach is inappropriate because deficiencies may not be offset by anticipated profits in other contract groupings; contracts must be grouped consistent with how they are marketed, serviced, and measured. The actuary should test the major medical grouping on its own and record a PDR for its full deficiency.

---

## 6. What a real "supplement" probably also covers (lower confidence)

All `[inference]`. I couldn't confirm any of this from a free source, so it is flagged and kept out of the quiz questions.

- **MLR rebates:** expected rebates reduce future revenue in the projection. MLR pools (state by market, multi-year average) don't line up with PDR groupings, so one entity can hold a rebate liability on one pool and a PDR on another.
- **Part D after the IRA redesign:** more plan liability in the catastrophic phase from 2025 raises the stakes on bid accuracy, which raises PDR risk for standalone PDPs. Risk corridors still cushion it, subject to the collectability test.
- **GAAP long-duration changes (ASU 2018-12):** changed loss recognition for long-duration contracts. Short-duration health PDR testing under ASC 944-60 was left alone.
- **COVID-19:** deferred care and premium credits made 2020 and 2021 projections unusually uncertain. The NAIC's COVID interpretation on premium refunds (INT 20-08) didn't address PDR.

---

## Sources

| Tag | Source | Link |
|---|---|---|
| PDR07 | American Academy of Actuaries, *Premium Deficiency Reserves Discussion Paper*, March 2007 | https://actuary.org/wp-content/uploads/2025/05/pdr_march07.pdf |
| ASOP42 | Actuarial Standards Board, ASOP No. 42 (Doc. No. 191), adopted March 2018, effective August 1, 2018 | https://www.actuarialstandardsboard.org/?p=18270 |
| ASOP42 (ED) | 2017 exposure draft of the ASOP 42 revision (shows what was added vs 2004) | https://www.actuarialstandardsboard.org/asops/proposed-revision-of-asop-no-42-health-and-disability-actuarial-assets-and-liabilities-other-than-liabilities-for-incurred-claims/ |
| AAA13 | American Academy of Actuaries, *Financial Reporting Implications Under the Affordable Care Act*, June 2013 | https://actuary.org/content/financial-reporting-implications-under-aca |
| HW20 | Jones and Shellabarger, "Health Insurer Balance Sheets 10 Years After ACA," SOA *Health Watch*, June 2020 | https://www.soa.org/globalassets/assets/library/newsletters/health-watch-newsletter/2020/june/hsn-2020-iss-06-jones-shellabarger.pdf |
| CNC24 | Centene Corporation 2024 Form 10-K, medical claims liability note and PDR accounting policy | https://capedge.com/filing/1071739/0001071739-25-000027/CNC-10K-2024FY/file/118/data |
| AAA02 | American Academy of Actuaries Health Practice Financial Reporting Committee, comments to the NAIC on SSAP 54, January 2002 | https://issuu.com/actuarypdf/docs/comments-on-naic-accounting_jan021 |
| (checked, not used for PDR) | NAIC INT 20-08, COVID-19 premium refunds | https://content.naic.org/sites/default/files/inline-files/INT%2020-08_0.pdf |
| Syllabus | SOA GH 201-U syllabus 2026-2027 (confirms 407 sits under LO 1f next to the 2007 paper) | https://www.soa.org/globalassets/assets/files/edu/2026/gh-201u/2026-2027-gh-201u-syllabus.pdf |

**Not found for free:** the current SSAP 54R paragraph text (the NAIC manual is paid) and any Academy practice note dedicated to PDR newer than 2007. The SSAP wording above comes from the excerpts quoted inside the 2007 paper.
