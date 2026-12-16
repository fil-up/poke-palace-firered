# Stand-in notes for GH201-408-26: A Tale of Two Systems

**Full title:** *A Tale of Two Systems: How Regulatory and Market Structures Make US Gene Therapies Pricier than Europe's*

**Status:** Unofficial stand-in, written 2026-12-16. **This is not the SOA study note and was not written from it.** No free copy exists that I could find, and the syllabus lists no author. These notes rebuild the topic the title describes from free public sources (listed at the bottom). Expect the real note to use different examples and numbers.

**Syllabus slot:** Regulation, LO 3b: "Describe the major applicable laws and regulations and evaluate their impact." It sits next to the four Feb 2021 *The Actuary* articles on drug regulation and patents. Game slot: Section 6 (Sabrina), lesson `S6.L408`.

**Source tags** are defined in the table at the bottom. `[inference]` means my own reasoning, not a source.

---

## 0. The one-paragraph version

Europe approves fewer gene therapies and pays less for the ones it covers, because a single national buyer decides coverage and price *after* a formal value assessment, and it can walk away. The US approves more, faster, and lets the manufacturer set the launch price, then spreads the bill across thousands of payers who can't walk away and can't be sure the patient will still be theirs when the benefit shows up. Same drug, two systems, different price. The cost of Europe's lower price is slower or lost access.

---

## 1. LIST

### 1.1 Structural reasons US gene therapy prices run higher

**Regulatory structure**
1. FDA approval and payer coverage are separate steps. No national value assessment gates the price. [JAMA25], [USC26]
2. Europe runs **health technology assessment (HTA)** on added therapeutic value versus standard of care before reimbursement. [JAMA25]
3. European regulators mostly granted **narrower indications** than FDA for the same gene therapy. [VOK23]
4. Medicare can't negotiate a biologic's price until **13 years** after approval, and orphan drugs are excluded. [CONT26], [SID25]

**Market structure**
5. **Fragmented payers**: commercial insurers, self-funded employers, 50+ Medicaid programs, Medicare. Each has less leverage than a national buyer. [JAMA25], [USC26]
6. **Member churn**: the payer that buys a one-time cure may not keep the member long enough to see the savings. Later payers "free ride." [USC26], [JAMA25]
7. **State budget limits** in Medicaid: one therapy can swallow a visible share of a state's drug budget. [USC26], [JAMA25]
8. **Confidential net pricing in Europe**: published list prices hide discounts of roughly 10% to 45%, sometimes ~60%. [ISPOR24]
9. **Uniform national price** after negotiation in Europe versus payer-by-payer deals in the US. [JAMA25]

### 1.2 The players

| | US | Europe |
|---|---|---|
| Approves the drug | FDA | EMA (central EU authorization) |
| Judges value | No official body. ICER is private and advisory | National HTA bodies (for example NICE in England, G-BA in Germany, HAS in France, AIFA in Italy) plus EU joint clinical assessments from 2025 |
| Sets price | Manufacturer at launch | National negotiation after HTA |
| Pays | Many payers | Mostly one public payer or a small set of statutory insurers |

Sources: [JAMA25], [FRONT23], [EMA25], [USC26]. The NICE/G-BA/HAS names are from general knowledge plus [FRONT23] and [ISPOR24]'s references to German and French ratings.

### 1.3 Payment tools both sides use

- Outcomes-based agreements (pay-for-performance, rebates if the therapy fails)
- Instalment or annuity payments ("drug mortgages")
- Warranties
- Stop-loss, reinsurance, and risk pools
- Subscription / PMPM carve-out programs
- Patient registries for real-world evidence

Sources: [USC26], [FRONT23], [CONT26], [NPC24]

### 1.4 Reference numbers worth knowing

| Fact | Number | Source |
|---|---|---|
| FDA-approved cell and gene therapies (May 2025) | 46 | [JAMA25] |
| EMA-approved | 19 | [JAMA25] |
| Gene therapies approved through Dec 2022: US / EU / Switzerland | 13 / 15 / 9 | [VOK23] |
| Hemgenix US launch price | $3.5M | [ISPOR24], [CONT26] |
| Casgevy US price | $2.2M | [CONT26] |
| Lyfgenia US price | about $3M | [USC26] |
| Luxturna: US vs France | $850K vs $630K | [SAND23] |
| Yescarta (CAR-T): US vs Germany | $424K vs $306K | [SAND23] |
| European net price vs visible list | 10% to 45% lower, ~60% for Roctavian in Germany | [ISPOR24] |
| CGT Access Model participants | 33 states + DC + Puerto Rico, about 84% of Medicaid sickle cell patients | [CMS25] |

> **Exam answer:** US gene therapy prices are higher because (1) FDA approval is not tied to a value assessment or price negotiation, (2) the manufacturer sets the launch price, (3) payers are fragmented and have limited bargaining leverage, (4) member turnover means a payer may not realize the long-term savings of a one-time therapy, and (5) statutory limits delay or exclude Medicare negotiation. European countries use health technology assessment and single-payer negotiation to tie price to added therapeutic value.

---

## 2. DESCRIBE

### 2.1 How Europe gets to a price

1. **EMA** grants one EU-wide marketing authorization. That settles safety and efficacy, nothing about price.
2. Each **country** then runs HTA: how much better is this than what we already use?
3. The HTA rating drives a **national price negotiation**. Coverage usually lands within about two years of approval in most western European countries. [JAMA25]
4. Deals often include confidential discounts, pay-for-performance instalments, spending caps, and mandatory registries. [FRONT23]

Country flavor [FRONT23]:
- **Germany:** free pricing at launch, then a negotiated price. The free-pricing window was cut from 12 months to **6 months** in November 2022. Registries required; insurers negotiate outcomes-based rebates.
- **France:** confidential discounts, plus hospital add-on funding when the product costs more than 30% of the DRG tariff.
- **Italy:** pay-for-performance in instalments tied to patient-level registry data (AIFA). Reassessment after about 2 years.
- **Spain:** pay-for-performance with eligibility limits and spending caps, tracked in the VALTERMED registry.
- **Denmark:** yearly instalments that continue only while the patient keeps responding.

**New in 2025: the EU HTA Regulation (2021/2282).** Joint clinical assessments at EU level started **12 January 2025** for new cancer medicines and **all advanced therapy medicinal products**, extend to orphan drugs in **January 2028**, and to all centrally authorized medicines in **2030**. The joint assessment covers relative clinical effectiveness and safety only. Price and reimbursement decisions stay with each country. [EMA25], [FRONT23]

### 2.2 How the US gets to a price

1. **FDA** approves, often on limited data for rare diseases, and has been moving toward faster and more flexible pathways (including a February 2026 draft "plausible mechanism" pathway for individualized gene editing). [CONT26]
2. The **manufacturer sets the list price**, usually justified by lifetime cost offsets (Hemgenix's $3.5M was pitched against roughly $20M of lifetime care). [CONT26]
3. **Each payer** decides coverage and negotiates on its own. Coverage policies are frequently tighter than the FDA label: 68.3% of the time in Medicaid and 53.5% in commercial plans in one study of 11 therapies. [NPC24]
4. **Hospitals** carry big set-up costs and face thin reimbursement. Medicare's new-technology add-on payment covered 50% to 65% of cost above the bundle, raised to 75% in 2025. [USC26]

### 2.3 US laws and rules that shape the price (the LO 3b core)

| Rule | What it does to gene therapy pricing | Source |
|---|---|---|
| **Medicaid Drug Rebate Program / best price** | Manufacturers must give Medicaid their best commercial price. A big outcomes refund to one payer could reset the price for every state, which discouraged outcomes deals. | [CIB22], [inference] on the "discouraged" mechanism |
| **Multiple best prices (final rule Dec 31, 2020; in effect July 2022)** | Lets a manufacturer report more than one best price when it offers a value-based purchasing arrangement to all states. Removes the main obstacle above. | [CIB22] |
| **Inflation Reduction Act (IRA) negotiation** | Biologics eligible only **13 years** after approval, so most current gene therapies won't be negotiated until the early-to-mid 2030s. CAR-T often misses anyway (inpatient, low volume). | [CONT26] |
| **IRA orphan exclusion, widened July 2025 (One Big Beautiful Bill Act)** | Exclusion used to apply to drugs with a single rare-disease designation. Now covers drugs designated for **one or more** rare diseases. The clock starts only after a non-orphan approval. Most gene therapies are orphan drugs. | [SID25] |
| **CMS Cell and Gene Therapy (CGT) Access Model** | CMS negotiates one outcomes-based deal with manufacturers on behalf of state Medicaid programs. First target: sickle cell disease. States began joining January 2025. Up to $9.55M per state in optional support. | [CMS-CGT], [CMS25] |
| **ACA pre-existing condition rules** | Insurers can't deny the person, so benefit exclusions of the therapy itself become the tempting lever. | [USC26] |
| **Anti-kickback rules** | Limit manufacturers from directly funding hospital set-up costs. | [USC26] |
| **Most-favored-nation proposals** | US policy keeps revisiting international reference pricing. Would import Europe's prices if ever applied. | [CONT26] |

### 2.4 Why churn matters so much (the actuarial heart of it)

- A cure is paid once but the benefit runs for decades.
- Median job tenure for workers under 45 is three to five years. [USC26]
- So the buying payer books the full cost and a future payer books the savings. Rational payers under-invest, restrict, or exclude.
- Europe's single payer keeps the member for life, so it captures the whole payoff and can justify paying for it.

### 2.5 Describe the CGT Access Model (likely exam bait because it's current)

- **Who:** CMS Innovation Center, state Medicaid agencies, two manufacturers of sickle cell gene therapies.
- **How:** CMS negotiates pricing discounts and outcomes-based rebates. States choose whether to sign. Participating states adopt a standard access policy.
- **Extras:** manufacturers cover fertility preservation and related travel costs, because the conditioning chemotherapy usually causes infertility.
- **Early read:** eased administrative burden and gave small states leverage they couldn't get alone by pooling beneficiaries. CMS says it will broaden the framework.

Sources: [CMS-CGT], [CMS25]

> **Exam answer:** In Europe, the EMA grants marketing authorization, then each country's HTA body assesses added therapeutic benefit versus the standard of care, and that assessment drives a national price negotiation, often with confidential discounts and outcomes-based or instalment payment terms. In the US, FDA approval carries no price review; the manufacturer sets the price and each payer negotiates separately. US rules such as Medicaid best price, the IRA's 13-year delay for biologics, and its orphan drug exclusion limit government leverage over gene therapy prices.

---

## 3. COMPARE / CONTRAST

### 3.1 Head to head

| Dimension | United States | Europe |
|---|---|---|
| Approvals | More (46 CGTs) and broader labels | Fewer (19) and mostly narrower indications |
| Price setter | Manufacturer | Government/payer negotiation after HTA |
| Value test | None required (ICER advisory) | Required, national, now with EU joint clinical assessment |
| Buyer | Fragmented | Concentrated |
| Price transparency | List price public; rebates private | List price public; net price confidential and 10% to 45% lower |
| Can the buyer say no? | Hard. Coverage mandates, litigation, employer pressure | Yes, and it does |
| Access risk | Coverage restrictions, travel, patient cost, churn | Delay, or the product leaves the market |
| Who keeps long-term savings | Whoever insures the patient later | The same national system |
| Outcomes-based deals | Growing; one-off contracts, plus the CGT Access Model | Common; built into national reimbursement, registry-backed |

Sources: [JAMA25], [VOK23], [ISPOR24], [USC26], [FRONT23]

### 3.2 FDA vs EMA

- Both decide on safety and efficacy only.
- Through 2022, 11 gene therapies were approved in both. Where indications differed, Europe's were mostly more restrictive. [VOK23]
- About two-thirds of rated gene therapies had high added therapeutic value, versus about one-third of new drugs overall. So they're not overpriced junk; the fight is about price, not value. [VOK23]

### 3.3 Medicaid vs commercial vs self-funded employer [inference], built from [USC26], [NPC24], [CONT26]

| | Medicaid | Fully insured commercial | Self-funded employer |
|---|---|---|---|
| Price protection | Statutory rebate + best price | Negotiated | Negotiated via TPA/PBM |
| Must cover? | Generally yes if the manufacturer is in the rebate program | Subject to plan terms and state mandates | Plan sponsor decides (ERISA) |
| Main risk | State budget hit | Churn, adverse selection | One claim can blow the year; stop-loss may laser or cap it |
| Typical response | Join the CGT Access Model, prior authorization | Utilization management, outcomes contracts | Stop-loss, carve-out subscription programs, exclusions |

### 3.4 Outcomes-based agreement vs instalment ("mortgage") payment [USC26]

- **Outcomes-based:** shifts *performance* risk to the manufacturer. Example: bluebird rebates up to 80% if the patient is hospitalized for the disease within two to three years. Roctavian's warranty steps down from 100% in year one to 25% in year four.
- **Instalment:** shifts only *timing*. A $2M therapy paid $500K a year for four years. Does nothing if the drug stops working, and still leaves the churn problem.

> **Exam answer:** Europe has fewer approved gene therapies with narrower indications but lower net prices and uniform national coverage, because a concentrated public payer negotiates after a mandatory value assessment and retains the long-term savings. The US has more approvals and earlier availability but higher prices and uneven access, because the manufacturer sets the price and fragmented payers with member turnover negotiate separately.

---

## 4. CALCULATE

Nothing here is likely to be a heavy calc question, but these four are easy to build one from.

### 4.1 Budget impact (the Maryland example) [USC26]

5,812 people with sickle cell disease × 20% eligible × 10% treated in a year = **116** patients. At about $3M each that is roughly **$350M**. The authors put it at about 6% of the state's share of annual Medicaid funding.

### 4.2 Outcomes-based net price (illustrative, my numbers, mechanics from [USC26])

List price $3.0M. Rebate 80% if the therapy fails within three years. Failure probability 15%.

- Expected rebate = 3.0 × 0.80 × 0.15 = **$0.36M**
- Expected net price = 3.0 - 0.36 = **$2.64M**

Trap answers: $2.55M (rebates 100% instead of 80%), $2.40M (takes 80% of list and ignores the probability), $0.60M (reports the net cost of a failed case, not the expectation).

### 4.3 Instalment plan [USC26]

$2M over four equal annual payments = **$500K a year**, before any time-value charge. If the member leaves after year two, the first payer has paid **$1M** unless the contract moves the remaining payments to the new payer. This is the churn problem in one line.

### 4.4 List versus net gap [ISPOR24], [SAND23]

- Luxturna: France $630K ÷ US $850K = 74%. France's visible price is **26% lower**.
- Apply a further 10% to 45% confidential discount and the real French net is about $347K to $567K, or **33% to 59% lower** than the US list. (US net prices are confidential too, so this overstates the gap by an unknown amount. Say so.)

### 4.5 Value-based price check [USC26]

ICER's value-based price at $150,000 per QALY was about **$1.91M** for Lyfgenia and Casgevy. Against list prices of about $3M and $2.2M, list is roughly **57%** and **15%** above the benchmark (3.0 ÷ 1.91 and 2.2 ÷ 1.91).

> **Exam answer:** Expected net price = list price − (rebate % × probability of failure × list price) = $3.0M − (0.80 × 0.15 × $3.0M) = $2.64M. The outcomes-based agreement transfers performance risk to the manufacturer but does not address the timing of the payment or member turnover.

---

## 5. CRITIQUE

### 5.1 Critique the claim in the title

"US gene therapies are pricier than Europe's" is true on list prices and likely true on net, but:

1. **List vs net.** Europe's real prices are confidential and 10% to 45% below list. US net prices (after Medicaid rebates, 340B, outcomes refunds) are hidden too. The true gap is unknown. [ISPOR24]
2. **Not every product is cheaper in Europe.** The highest visible price in one survey was Upstaza at $3.8M in Germany, above Hemgenix at $3.5M in the US. One drug in the Senate report's table (not a gene therapy) was cheaper in the US. [ISPOR24], [SAND23]
3. **Lower price isn't free.** Zynteglo was withdrawn from Europe after price talks failed; Skysona was pulled too. Patients there got nothing. [USC26], [CONT26]
4. **Fewer therapies reach Europe at all.** 19 approvals versus 46. [JAMA25]
5. **Even Europe's negotiated prices are roughly ten times traditional drugs**, and outcomes-based deals haven't fixed that. [USC26]
6. **High US prices haven't produced high US uptake either.** Only 25% of enrolled Zynteglo/Lyfgenia patients were infused; Casgevy treated fewer than about 30 patients commercially in 18 months. Price isn't the only barrier. [CONT26]

### 5.2 Critique the proposed fixes

| Proposal | For | Against | Source |
|---|---|---|---|
| National single payer for CGTs | Fixes churn, pools leverage, gives manufacturers predictability | Funding, eligibility rules, political feasibility | [JAMA25] |
| Outcomes-based agreements | Ties price to results | Hard to administer and compare; needs long-term data; **counterparty risk** if the manufacturer exits (bluebird sold for under $30M) | [FRONT23], [CONT26] |
| Stop-loss / reinsurance | Familiar tool | Patients are known in advance, so carriers price it in, laser, or exclude. One program caps payouts at $30K to $400K per treatment | [USC26] |
| Drug mortgages | Smooths cash | No protection if efficacy fades | [USC26] |
| Adopt formal HTA | Predictable, objective prices | ICER's method is contested; risk of European-style delays | [USC26], [NPC24] |
| CMS CGT Access Model | Pooled leverage for states, lower admin burden | Medicaid only, sickle cell only so far, voluntary, future uncertain | [CMS-CGT], [CONT26] |

### 5.3 Spot-the-flaw memos

- *"We priced our outcomes contract assuming the manufacturer will pay rebates through year 15."* Ignores counterparty risk. Check the manufacturer's financial stability. [CONT26]
- *"Utilization = eligible population × list price."* Overstates near-term cost. Manufacturing and treatment-center bottlenecks hold uptake well below eligibility. [CONT26]
- *"Stop-loss fully protects the plan."* Known candidates get lasered or excluded, and caps can sit far below the price. [USC26]
- *"IRA negotiation will bring these prices down soon."* Not before the 2030s, and orphan drugs are excluded. [CONT26], [SID25]

> **Exam answer:** The comparison is incomplete because it relies on list prices; European net prices are confidential and can be 10% to 45% lower, and US net prices are also undisclosed. Lower European prices also come with trade-offs: fewer approved therapies, narrower indications, reimbursement delays, and product withdrawals when negotiations fail. A complete evaluation would weigh price against access and time to treatment.

---

## 6. Gaps versus the coordinator's research list

- **PBMs:** I found nothing free that ties PBMs specifically to the US/EU gene therapy price gap. Gene therapies are mostly medical-benefit, hospital-administered products, so PBM rebating matters less here than for retail drugs. `[inference]`. If the real note leans on PBMs, these notes under-cover it.
- **JAMA Internal Medicine viewpoint:** read through its press summary only; the full text is paywalled.
- **Vokinger 2023:** abstract only.

---

## Sources

| Tag | Source | Link |
|---|---|---|
| JAMA25 | Brendbekken and Dusetzina, "Advancing a US Single-Payer Model for Cell and Gene Therapy," *JAMA Internal Medicine*, Oct 20, 2025 (via University of Bergen press summary) | https://www.eurekalert.org/news-releases/1102614 |
| VOK23 | Vokinger, Glaus, Kesselheim, "Approval and therapeutic value of gene therapies in the US and Europe," *Gene Therapy* 30:756-760 (2023), abstract | https://www.nature.com/articles/s41434-023-00402-4 |
| ISPOR24 | Mycka, Dalal, Dellamano, "Cell and Gene Therapy Access in the US and European Countries," ISPOR 2024 / *Value in Health* | https://www.ispor.org/heor-resources/presentations-database/presentation/intl2024-3895/137879 |
| FRONT23 | Rejon-Parrilla et al., "Pricing and reimbursement mechanisms for advanced therapy medicinal products in 20 countries," *Frontiers in Pharmacology* 2023 (open access, CC BY) | https://pmc.ncbi.nlm.nih.gov/articles/PMC10715052 |
| USC26 | Sexton Ward, Fowler, Shane, Lakdawalla, *High-Stakes Medicine: Rethinking Policies for the Cost and Value of Cell and Gene Therapies*, USC Schaeffer white paper, March 19, 2026 | https://schaeffer.usc.edu/research/cell-gene-therapy-policies/ |
| CONT26 | Nanda, "What Actuaries Need to Know About Emerging Therapies," *Contingencies* (American Academy of Actuaries), May/June 2026 | https://actuary.org/article/what-actuaries-need-to-know-about-emerging-therapies/ |
| NPC24 | Wagner et al., "Improving access to gene therapies," *Journal of Comparative Effectiveness Research* 2024 (open access) | https://pmc.ncbi.nlm.nih.gov/articles/PMC11610046 |
| CMS-CGT | CMS Innovation Center, Cell and Gene Therapy Access Model page | https://cms.gov/priorities/innovation/innovation-models/cgt |
| CMS25 | CMS press release, July 15, 2025, state participation in the CGT Access Model | https://www.cms.gov/newsroom/press-releases/cms-expands-access-lifesaving-gene-therapies-through-innovative-state-agreements |
| CIB22 | CMS Informational Bulletin, July 21, 2022, value-based purchasing and multiple best prices | https://www.medicaid.gov/sites/default/files/2022-07/cib07212022_0.pdf |
| SID25 | Sidley Austin, "Key Inflation Reduction Act Amendment Broadens U.S. Protection for Orphan Drugs," July 15, 2025 | https://www.sidley.com/en/insights/newsupdates/2025/07/key-inflation-reduction-act-amendment-broadens-us-protection-for-orphan-drugs |
| EMA25 | European Medicines Agency, "New EU rules for health technology assessments become effective," Jan 10, 2025 | https://www.ema.europa.eu/en/news/new-eu-rules-health-technology-assessments-become-effective |
| SAND23 | Report on publicly funded medicines released by Sen. Sanders' office, June 2023 (US vs international price table). Advocacy document; use the price table, discount the framing | https://www.sanders.senate.gov/wp-content/uploads/Public-Medicines-Report-6.9.23.pdf |
| Syllabus | SOA GH 201-U syllabus 2026-2027 (confirms 408 sits under LO 3b) | https://www.soa.org/globalassets/assets/files/edu/2026/gh-201u/2026-2027-gh-201u-syllabus.pdf |
