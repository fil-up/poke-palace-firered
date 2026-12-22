# Phase 16, Step 4: GH 201-U content in the game

Step 4 fills the eight sections with GH 201-U questions and lessons, one playable slice at a time. This file is the running record: what is in, how it is wired, and what is next.

## Build order

| Slice | Content | Status |
|-------|---------|--------|
| 4a | Pipeline v2 + Section 1 Reserving 101 questions (GI Ch. 39) | Built, in review |
| 4a+ | Section 1 lessons on NPCs (Viridian, Pewter) | Built, in review |
| 4b | Section 1 Flow of Funds (Pewter Museum lessons, Route 3 questions; GH201-102, Getzen, SOA/CIA Canada report) | Built, in review |
| 4c | Section 2 Reserving calc (Misty; GH201-100 Health Reserves): questions, Misty scenarios, eight lessons Route 4 to Cerulean | Built, in review |
| 4d | Section 3 Beyond IBNR (Lt. Surge; non-IBNR reserves, PDR paper 2007, ASOPs 5, 42, 7, 23, 41): questions, Surge scenarios, ten lessons Route 5 to Vermilion | Built, in review |
| 4e | Section 4a Financial statements (Erika, first half; GH201-400, Read.Think.Write, ASOP 21): questions, Giovanni midterm in the Rocket Hideout, eleven lessons Route 9 to Route 8 | Built, in review |
| 4e+ | Section 4b RBC, reinsurance, performance (GI 41, GI 43, GH201-101/401/402): questions as a Route 7, Celadon and Pokemon Tower area, Erika scenarios on both halves, ten Celadon lessons | Built, in review |
| 4f | Section 5 Medicare (Koga; GI Ch. 9, GH201-403 Part D, GH201-404 ESRD, Health Watch MA articles): questions, four Koga scenarios, eleven lessons Route 12 to Fuchsia | Built, in review |
| 4g | Section 6 Regulation (Sabrina; GI 4, 15, 16, 17, four The Actuary drug articles, stand-in for GH201-408): questions, four Sabrina scenarios, ten lessons in Saffron and Silph Co | Built, in review |
| 4h | Section 7 Medicaid (Blaine; GI Ch. 9 Medicaid pages, GH201-406, ASOP 49): questions, four Blaine scenarios, eight lessons on Routes 16 and 18 and Cinnabar | Built, in review |
| 4i | Section 8 ACA (Giovanni; GI Ch. 19, GH201-405): questions, five Giovanni scenarios, eight lessons on Sevii Islands 1 to 3; Route 22 stays Section 1 until the seventh badge | Built, in review |
| 4j | Town-map progress view: SELECT on GRADES opens the town map with each place's percent and category | Built, in review |
| 4k | Elite Four mock exam: two sections per member, Champion mixes all eight and ends on your weakest section | Built, in review |
| 4l | Playtest audit: every trainer map, wild species and leader checked; Sevii 4 to 7 post-game review | Built, in review |

## Slice 4a: what a player meets from Pallet Town to Brock

- **Wild (Routes 1, 2, 22, Viridian Forest)**: one Level 1 question (define, list, identify). Each of the eight wild species carries four questions; the species are ordered so Route 1 starts with dates and lags and Viridian Forest ends with methods and ASOPs. Seeing all four unlocks the capture quiz on the same four, as before.
- **Trainers (Viridian Forest, Route 22 rival)**: one question per Pokemon from the 28 trainer-tier questions (explain, compare, apply, calculate), no repeats inside a battle.
- **Pewter Gym trainer**: two questions per Pokemon from the six loose gym-tier questions (calculate, critique, assess).
- **Brock**: an exam-style scenario per Pokemon, parts in order.
  - Geodude, "Pewter Mutual" group life, 3 parts: (a) derive the factor, (b) apply it, (c) critique reusing it after reporting sped up.
  - Onix, "Brock Health" development method, 5 parts: (a) reserve from a completion factor, (b) PMPM for the immature month, (c) critique the memo, (d) assess a claim backlog, (e) recommend the next step.
  - A part only moves on with a right answer, so a miss or a time-out brings the same part back (answers reshuffled). Two misses in a row is still a FULL RESTORE, and the scenario then restarts at part (a). A strong hit (critical or super effective) can finish the Pokemon before the last part; a weak one can need more questions than the scenario has, and those come from the gym pool.
- **GRADES**: one block, "1 Reserving 101", with nine lessons (Dates and lags, Unpaid claim pieces, Basis/margin/controls, What moves the lags, Reserve cells and LAE, Reserve methods, Development method, Stochastic reserving, Picking a method/ASOPs). The old GH 101 topics are gone from the screen; GH 101 questions still play in sections 2 to 8 until those are filled, but they are not graded.

## Question counts (Section 1, Reserving 101)

| Tier | Count | Levels |
|------|-------|--------|
| Wild | 21 | L1 |
| Trainer | 28 | L2-L4 |
| Gym, loose | 6 | L4-L5 |
| Gym leader scenarios | 8 parts (3 + 5) | L4-L6 |

Sources: GI Ch. 39 page references on every row. Twelve rows reuse the Step 1 sample set; four carry a `Seed_Of` past-exam reference.

## Slice 4a+: Section 1 lessons

Nine lessons, one per GRADES topic, sit on NPCs and signs the player passes between Viridian City and Brock. Each is a deck of image cards walked with the D-pad, L and R, and ends in one check question. The first right answer on each gives a small item once.

| Lesson | Spot | Cards | Prize |
|--------|------|-------|-------|
| S1.L01 Dates & Lags | Viridian School blackboard (Step 2) | 14 | Potion |
| S1.L02 Unpaid Claim Pieces | Viridian School notebook | 7 | Poke Ball |
| S1.L03 Basis, Margin & Controls | Viridian Pokemon Center gentleman | 7 | Antidote |
| S1.L04 What Moves the Lags | Viridian Forest, sign on the path east of the entrance (39,59) | 10 | Potion |
| S1.L05 Reserve Cells & LAE | Viridian Forest, sign in the middle (28,44) | 8 | Poke Ball |
| S1.L06 Reserve Methods | Viridian Forest, sign on the west path before the exit (9,29) | 8 | Paralyze Heal |
| S1.L07 Development Method | Pewter City Trainer Tips sign | 10 | Super Potion |
| S1.L08 Stochastic Reserving | Pewter Pokemon Center gentleman | 10 | Awakening |
| S1.L09 Picking a Method | Pewter Gym sign | 8 | Great Ball |

- Order on the road matches the order the wild questions arrive: the school and the Pokemon Center cover what Route 1 and Route 2 ask, the forest signs cover what the forest trainers ask, and the two Pewter signs cover the development method and method choice that Brock's scenarios lean on.
- The lessons replace flavor text only (the notebook pages, three of the five forest tip signs, the Pewter EXP tip, two Pokemon Center lines). The gym sign keeps its leader line and Fame Checker entry.
- A lesson result is not written to GRADES. Only battle answers are graded.
- ROM after this slice: 16,599,164 bytes, about 178 KB under 16 MB. The eight new lessons cost about 549 KB. Slice 4b moved the ROM to the 32 MB size.

## Slice 4b: Flow of Funds

Flow of Funds is the standalone half of Brock's section. It is taught in the Pewter Museum, practiced on Route 3, and its hardest questions sit in the Pewter Gym pool.

- **Lessons (Pewter Museum, 50 entry fee as in the original game)**: ten decks, one per GRADES topic.

| Lesson | Spot | Prize |
|--------|------|-------|
| S1.F01 Supply, Demand & Price | 1F, Aerodactyl fossil case | Potion |
| S1.F02 Who Pays for Care | 1F, Kabutops fossil case | Poke Ball |
| S1.F07 Income & Spending | 1F, old man | Repel |
| S1.F03 Agency & Licensure | 2F, scientist | Antidote |
| S1.F04 Physician Supply & Groups | 2F, man near the moon stone | Awakening |
| S1.F05 Hospital Money Flow | 2F, moon stone case | Escape Rope |
| S1.F06 Hospital Competition | 2F, space shuttle | Super Potion |
| S1.F08 Canada: The System | 2F, old man | Great Ball |
| S1.F09 Canada: Transfers | 2F, little girl | Paralyze Heal |
| S1.F10 Canada: Sustainability | 2F, her father | Super Potion |

- **Wild (Route 3)**: Jigglypuff, Sandshrew and Bulbasaur each carry five Level 1 questions, in lesson order (economics and financing, then providers, then Canada). Spearow keeps its old GH 101 questions because it also lives on Route 22, before the museum.
- **Trainers (Route 3, eight of them)**: one question per Pokemon from 29 trainer-tier questions (explain, compare, apply, calculate).
- **Pewter Gym**: the 11 gym-tier Flow of Funds questions (calculate, critique, assess, recommend) join the six Reserving 101 ones in the gym pool, so the gym trainer and Brock's overflow questions mix both blocks. Brock's two scenarios stay Reserving 101.
- **GRADES**: a second block, "1 Flow of Funds", with ten lessons. Existing saves keep their record, because the new topics were added at the end.

| Tier | Count | Levels |
|------|-------|--------|
| Wild | 15 | L1 |
| Trainer | 29 | L2-L4 |
| Gym, loose | 11 | L4-L6 |

**How it is wired: areas.** A topic block can now live on a few maps inside a section instead of everywhere in it (`areas` in `config_201u.json`). An area has its own trainer and wild pools; its gym-tier questions still go to the section's gym. Without this, Viridian Forest trainers would have asked Flow of Funds questions before the player reaches the museum. The same mechanism will carry Erika's two blocks and the Sevii Islands ACA overflow.

**Sources.** GH201-102 and the SOA/CIA report were read from Phil's study folder. The Getzen excerpt (GH201-103, a 52 MB scan) was not downloaded; its questions and lessons follow the page-referenced notes in Phil's Study Map workbook.

**ROM size.** The ROM is now padded to 32 MB (17.2 MB used). The 16 MB build was 178 KB from full after the Reserving 101 lessons.

## Slice 4c: Section 2, Reserving calc (Misty)

Source: the GH201-100 Health Reserves study note (development method, Exhibits 1-6; recent months; seasonality, inventory and processing changes; margin and run-out). The 60 MB scan was not downloaded; content follows the page-referenced notes in Phil's Study Map workbook. Non-IBNR reserves from the same note (UPR, contract reserves, PDR, provider liabilities, ACA and Part D accruals) are left for Section 3.

| Lesson | Spot | Prize |
|---|---|---|
| S2.L01 Claim Triangles | Route 4 Pokemon Center, gentleman | Potion |
| S2.L02 Age-to-Ultimate | Route 4 Pokemon Center, newspaper | Poke Ball |
| S2.L03 Completion Factors | Mt. Moon 1F, Zubat warning sign | Escape Rope |
| S2.L04 Averaging Factors | Mt. Moon 1F, fossil digger | Repel |
| S2.L05 Ultimate, IBNR & Tail | Route 4 sign east of Mt. Moon | Antidote |
| S2.L06 Recent Months | Cerulean Pokemon Center, gentleman | Super Potion |
| S2.L07 What Bends the Pattern | Cerulean Trainer Tips sign | Paralyze Heal |
| S2.L08 Margin & Run-Out | Cerulean Gym sign | Great Ball |

| Tier | Count | Levels |
|---|---|---|
| Wild | 21 (3 each: Zubat, Geodude, Paras, Clefairy, Ekans, Oddish, Abra) | L1 |
| Trainer | 30 | L2-L4 |
| Gym, loose | 7 | L4-L6 |
| Misty scenarios | 8 parts: Cerulean Health (3, Staryu), Misty Mutual (5, Starmie) | L4-L6 |

**Tested:** all eight lessons (wrong answer gives nothing, right gives the prize once); a Mt. Moon trainer draws from the Section 2 pool; Mt. Moon wild Zubat, Geodude and Paras ask their three questions and the capture quiz works; a Cerulean Gym trainer draws gym-tier questions; Misty runs both scenarios (two misses in a row trigger the Full Restore), the battle ends and the badge is set; GRADES shows the new block. ROM: 17.6 MB of 32 MB.

## Slice 4d: Section 3, Beyond IBNR (Lt. Surge)

Sources: the non-IBNR chapters of GH201-100 Health Reserves (active life reserves, provider liabilities, stabilization reserves, rebates, ACA and Part D accruals), the AAA Premium Deficiency Reserves paper (March 2007) with the stand-in GH201-407 supplement notes (SSAP 54R, ASC 944-60, ASOP 42 2018 PDR considerations, risk-sharing collectability), and ASOPs 5, 7, 23, 41 and 42, all via Phil's Study Map notes. Phil chose not to buy GH201-407; the supplement content is limited to what those public sources say.

| Lesson | Spot | Prize |
|---|---|---|
| S3.L01 Non-IBNR Reserves Map | Route 5 Underground Path sign | Potion |
| S3.L02 UPR and Contract Reserves | Route 6 Underground Path sign | Poke Ball |
| S3.L03 Provider Liabilities | Vermilion Pokemon Center, hiker | Super Potion |
| S3.L04 PDR: What and When | Vermilion Harbor sign | Repel |
| S3.L05 PDR: Calculating | Vermilion house 3, letter | Great Ball |
| S3.L06 PDR: Assumptions | Vermilion Gym sign | Paralyze Heal |
| S3.L07 ASOP 5 Incurred Claims | Vermilion Mart, balding man | Antidote |
| S3.L08 ASOP 42 Other Liabilities | Pokemon Fan Club, left rules sign | Awakening |
| S3.L09 ASOP 7 Cash Flow Analysis | Pokemon Fan Club, right rules sign | Burn Heal |
| S3.L10 ASOP 23 and 41 | Vermilion City sign | Escape Rope |

No lesson sits on the S.S. Anne: the ship leaves for good after the captain scene, so anything there would be missable.

| Tier | Count | Levels |
|---|---|---|
| Wild | 24 (3 each: Meowth, Pidgeotto, Butterfree, Beedrill, Diglett, Dugtrio, Drowzee, Raticate) | L1 |
| Trainer | 35 | L2-L4 |
| Gym, loose | 10 | L4-L6 |
| Surge scenarios | 11 parts: Vermilion Health (3, Voltorb), S.S. Anne Mutual (3, Pikachu), Surge Health (5, Raichu) | L4-L6 |

**Tested:** all ten lessons (wrong answer gives nothing, right gives the prize once, repeat gives nothing); a Route 6 trainer draws from the Section 3 pool; Diglett's Cave Diglett and Dugtrio ask their three questions each and the capture quiz works; a Vermilion Gym trainer draws gym-tier questions; Lt. Surge runs all three scenarios (two misses in a row trigger the Full Restore), the battle ends and the badge is set; GRADES shows the "3 Beyond IBNR" block. ROM: 18.2 MB of 32 MB.

## Slice 4e: Section 4a, Financial statements (midterm at Giovanni)

Sources: GH201-400 (insurer financial statements, statutory vs GAAP), Read. Think. Write. (actuarial opinions) and ASOP 21 (responding to auditors and examiners), all via Phil's Study Map notes. Section 4 is split: 4a is taught on the way from Cerulean to Celadon and tested by a midterm, 4b (RBC, reinsurance, performance) is taught in Celadon, and Erika's gym tests both.

**Midterm.** Giovanni's Rocket Hideout battle is the Section 4a midterm. Scenario rows whose name starts with "Midterm" go to their own table (gQuiz201UMidterms), and Giovanni is treated as a leader: three questions per Pokemon, five on the last, two misses in a row give him a Full Restore, overflow comes from the section's gym pool. He keeps the normal battle clock (he is not in a gym), and the player can leave and heal as usual.

| Lesson | Spot | Prize |
|---|---|---|
| S4.L01 Premium Accounting | Route 9 sign | Potion |
| S4.L02 Claims Expense | Route 10 Pokemon Center, youngster | Poke Ball |
| S4.L03 Expenses and ASO | Route 10 north Rock Tunnel sign | Antidote |
| S4.L04 Sharing the Risk | Rock Tunnel 1F sign | Repel |
| S4.L05 Refunds, Corridors | Route 10 south Rock Tunnel sign | Escape Rope |
| S4.L06 Two Views of Claims | Lavender Pokemon Center, gentleman | Super Potion |
| S4.L07 Who Reports What | Lavender Town sign | Great Ball |
| S4.L08 GAAP for Insurers | Lavender Mart, balding man | Awakening |
| S4.L09 Statutory vs GAAP | Volunteer House, fan magazine | Paralyze Heal |
| S4.L10 Actuarial Opinion | Pokemon Tower sign | Ice Heal |
| S4.L11 ASOP 21 | Route 8 Underground Path sign | Full Heal |

| Tier | Count | Levels |
|---|---|---|
| Wild | 24 (3 each: Nidoran F, Nidoran M, Fearow, Voltorb, Machop, Onix, Kadabra, Persian) | L1 |
| Trainer | 35 | L2-L4 |
| Gym, loose | 4 (used as midterm overflow now, Erika's gym later) | L4-L6 |
| Midterm scenarios | 11 parts: Game Corner Health (3, Onix), Hideout Mutual (3, Rhyhorn), Rocket Holdings (5, Kangaskhan) | L4-L6 |

**Tested:** all eleven lessons (wrong answer gives nothing, right gives the prize once, repeat gives nothing); a Route 9 trainer draws from the 35-question Section 4 pool and re-asks a miss; Rock Tunnel Onix asks S4.FS.016-018 and Machop S4.FS.013; Giovanni runs all three midterm scenarios in order, two misses send him back to part (a) with a Full Restore, overflow comes from the Section 4 gym pool, and the battle ends. ROM: 18.7 MB of 32 MB.

## Slice 4e+: Section 4b, RBC, reinsurance and performance (Erika)

Sources: GI Ch. 41 (Health RBC formulas), GH201-101 (group and health reinsurance primer), GH201-401 (structured reinsurance), GH201-402 (RBC calculation examples) and GI Ch. 43 (financial and operational performance), all via Phil's Study Map notes.

The block "4 RBC and reinsurance" is an area, like Flow of Funds: Route 7, Celadon (not its gym, and not the Rocket Hideout, which keeps the 4a pool as midterm practice) and the Pokemon Tower. Their trainers ask the block's 40 trainer questions; Growlithe and Vulpix (Route 7) carry the first lessons and Gastly, Cubone and Haunter (Tower) the later ones. Gym-tier rows join the Section 4 gym pool, so Celadon Gym trainers and the midterm overflow mix both halves. Erika's scenarios test both halves.

| Lesson | Spot | Prize |
|---|---|---|
| S4.L12 Why RBC? | Dept Store 1F floor guide | Potion |
| S4.L13 The RBC Formula | Dept Store 2F floor sign | Poke Ball |
| S4.L14 H2 Underwriting | Dept Store 4F, man | Antidote |
| S4.L15 The Other H's | Dept Store 5F floor sign | Super Potion |
| S4.L16 RBC Shortcuts | Dept Store roof, cooltrainer | Great Ball |
| S4.L17 Reinsurance Types | Celadon Trainer Tips sign | Repel |
| S4.L18 Risk Transfer | Condominiums 3F computer | Escape Rope |
| S4.L19 Structured Re | Game Corner, balding man | Full Heal |
| S4.L20 ROE and DuPont | Celadon Pokemon Center, youngster | Paralyze Heal |
| S4.L21 Performance Ratios | Restaurant, man at the counter | Ice Heal |

| Tier | Count | Levels |
|---|---|---|
| Wild | 25 (5 each: Growlithe, Vulpix, Gastly, Cubone, Haunter) | L1 |
| Trainer | 40 | L2-L4 |
| Gym, loose | 14 (plus the 4 from 4a) | L4-L6 |
| Erika scenarios | 11 parts: Celadon Health (3, Victreebel; RBC ratio and action level), Tangela Re (3, Tangela; quote data, ERD, ceded claims), Erika Mutual (5, Vileplume; ratios, DuPont, RBC, structured reinsurance critique) | L4-L6 |

**Tested:** all ten lessons pass the three-pass check; a Pokemon Tower channeler draws from the 40-question area pool and re-asks a miss; a Celadon Gym trainer draws gym-tier questions from both halves; Route 7 Growlithe asks RB.001-003 and Vulpix starts at RB.006; Erika runs A1, A2 missed twice (Full Restore back to A1), A1 to A3, one overflow, B1 to B3, C1 to C5, and the badge is set; Giovanni's midterm still runs end to end; GRADES lists six blocks. ROM: 19.2 MB of 32 MB.

## Slice 4f: Section 5, Medicare (Koga)

Sources: GI Ch. 9 (Medicare), GH201-403 (Part D and employer retiree options), GH201-404 (ESRD in MA) and two Health Watch articles (MA supplemental benefits 2021, MA bid data quality 2019), all via Phil's Study Map notes. The Part D cards use the note's 2025 deductible estimate (555); the real 2025 figure was 590, but the exam follows the note.

Routes 12 to 15 and Fuchsia teach the block. Their wild Venonat, Gloom and Ditto ask Section 5 questions; Oddish and Pidgey keep their earlier banks.

| Lesson | Spot | Prize |
|---|---|---|
| S5.L01 Medicare Basics | Route 12 sign | Potion |
| S5.L02 Parts A and B | Route 13 Trainer Tips (west) | Poke Ball |
| S5.L03 Medigap, Funding | Route 13 Trainer Tips (east) | Antidote |
| S5.L04 Paying Providers | Route 14 sign | Super Potion |
| S5.L05 MA Bids, Rebates | Route 15 sign | Great Ball |
| S5.L06 Risk, Stars, MLR | Fuchsia City sign | Repel |
| S5.L07 Part D Design | Fuchsia Pokemon Center, man | Paralyze Heal |
| S5.L08 Part D Subsidies | Fuchsia Pokemon Center, cooltrainer | Awakening |
| S5.L09 Extra MA Benefits | Fuchsia Mart, gentleman | Ice Heal |
| S5.L10 MA Bid Data | Safari Zone office, worker | Full Heal |
| S5.L11 ESRD in MA | Warden's House, fossil display | Ultra Ball |

| Tier | Count | Levels |
|---|---|---|
| Wild | 15 (5 each: Venonat, Gloom, Ditto) | L1 |
| Trainer | 24 | L2-L4 |
| Gym, loose | 6 | L4-L6 |
| Koga scenarios | 14 parts, one scenario per Pokemon: Fuchsia Advantage (3, Koffing; rebate, its use, MLR remittance), Muk Medical Group (3, Muk; RBRVS fee, MS-DRG incentive, Part A stay cost), Safari Drug Plan (3, Koffing; 2025 Part D cost sharing, who pays, low-income help), Koga Health (5, Weezing; risk-adjusted pay, ESRD design, bid data critique, supplemental benefit test, RDS vs EGWP advice) | L4-L6 |

**Tested:** all eleven lessons pass the three-pass check (wrong answer, right answer with prize, right again with no second prize); Route 13 Picnicker Valerie draws from the 24-question Section 5 pool and re-asks a miss; a Fuchsia Gym trainer draws the six gym-tier questions, then trainer-tier overflow; Route 13 grass gives Venonat MC.001, Gloom MC.006 and Ditto MC.011; Koga runs A1, A2 missed twice (Full Restore back to A1), A1 to A3, one overflow, B1 to B3, C1 to C3, D1 to D5, and the Soul Badge is set; GRADES lists seven blocks with "5 Medicare". ROM: 19.7 MB of 32 MB.

## Slice 4g: Section 6, Regulation (Sabrina)

Sources: GI Ch. 4 (health policy), 15 (principles of regulation), 16 (state regulation) and 17 (federal regulation); the four Feb 2021 *The Actuary* articles on drug patents, patent abuses, and federal and state drug regulation; and the unofficial stand-in notes for GH201-408 (gene therapy pricing, US vs Europe) from the stand-in branch, since Phil chose not to buy the note. Gene therapy rows carry the source tag "STANDIN SN408". All via Phil's Study Map notes.

Saffron has no grass, so the section has no wild tier. Its 55 trainer questions (some at L2, to stand in for wild warm-ups) are asked by Silph Co, Dojo, Saffron Gym and other Saffron trainers. GI lessons are in town; the drug and gene therapy lessons are inside Silph Co.

| Lesson | Spot | Prize |
|---|---|---|
| S6.L01 Health Policy | Saffron City sign | Super Potion |
| S6.L02 Why Regulate | Saffron Trainer Tips (east) | Great Ball |
| S6.L03 State Regulation | Saffron Pokemon Center, gentleman | Hyper Potion |
| S6.L04 Group Rules, COB | Saffron Mart, youngster | Full Heal |
| S6.L05 ERISA and COBRA | Copycat's house, her dad | Revive |
| S6.L06 HIPAA, Mandates | Saffron house, youngster | Ultra Ball |
| S6.L07 Taxes, HSAs, FSAs | Saffron Trainer Tips (west) | Max Repel |
| S6.L08 Drug Patents | Silph Co 2F floor sign | Super Repel |
| S6.L09 Rx Regulation | Silph Co 5F Pokemon report | Max Potion |
| S6.L10 Gene Therapy Prices | Silph Co 11F, secretary | Full Restore |

| Tier | Count | Levels |
|---|---|---|
| Wild | 0 (no grass in Saffron) | |
| Trainer | 55 | L2-L4 |
| Gym, loose | 10 | L4-L6 |
| Sabrina scenarios | 14 parts, one per Pokemon: Saffron Mutual (3, Kadabra; MLR rebate, runoff, prior approval), Silph Benefits Plan (3, Mr. Mime; deemer clause, COBRA premium, COBRA length), Silph Pharma (3, Venomoth; 30-month stay, inter partes review, pay-for-delay critique), Sabrina Health (5, Alakazam; outcomes-based net price, why US prices run higher, counterparty risk, BPCIA exclusivity, CGT Access Model) | L4-L6 |

**Tested:** all ten lessons pass the three-pass check; Silph Co 2F grunt draws from the 55-question pool and re-asks a miss; Saffron Gym Channeler Stacy draws gym-tier questions; Sabrina runs A1, A2 missed twice (Full Restore back to A1), A1 to A3, B1 to B3, C1 to C3, D1 to D5, and the Marsh Badge is set; GRADES lists eight blocks with "6 Regulation". ROM: 20.2 MB of 32 MB.

## Slice 4h: Section 7, Medicaid (Blaine)

Sources: GI Ch. 9 (Medicaid pages 143-147), GH201-406 (Medicaid managed care rate setting: eligibility, FMAP, MCO rules, cost model, loads, withholds, rate ranges, MLR, corridors, reinsurance, pools, risk adjustment) and its Excel example, and ASOP 49. All via Phil's Study Map notes.

Section 7 runs from Route 16 to Cinnabar. The basics are taught on the bike-road routes, the money and rate-setting lessons on Cinnabar, mostly in the Pokemon Lab. The 25 trainer questions are asked by every Section 7 trainer (Routes 16 to 21, Seafoam, the Mansion and the Cinnabar Gym).

| Lesson | Spot | Prize |
|---|---|---|
| S7.L01 Medicaid Basics | Route 16 Cycling Road sign | Hyper Potion |
| S7.L02 Benefits, Waivers | Route 18 sign | Ultra Ball |
| S7.L03 FMAP, Funding | Cinnabar Island sign | Max Repel |
| S7.L04 Managed Care | Cinnabar Pokemon Center, youngster | Revive |
| S7.L05 Rate Setting | Pokemon Lab, Meeting Room sign | Full Heal |
| S7.L06 Loads, Withholds | Pokemon Lab, R and D Room sign | Max Potion |
| S7.L07 MLR, Corridors | Cinnabar Mart, scientist | Max Revive |
| S7.L08 Risk Adj., ASOP 49 | Research Room computer (after the bird e-mail) | Full Restore |

| Tier | Count | Levels |
|---|---|---|
| Wild | 15: Doduo, Seel, Grimer, Koffing, Tangela (3 each) | L1 |
| Trainer | 25 | L2-L4 |
| Gym, loose | 6 | L5-L6 |
| Blaine scenarios | 14 parts, one per Pokemon: Cinnabar Medicaid (3, Growlithe; blended FMAP state share, provider tax, 1915(c) waiver), Volcano MCO (3, Ponyta; cost model PMPM, 15% non-benefit cap, achievable withhold), Mansion Health (3, Rapidash; corridor gain, corridor recoupment, no retroactive corridor), Blaine Health Plan (5, Arcanine; risk-adjusted rate, reinsurance net cost, de minimis change, attainable savings, qualified opinion) | L4-L6 |

Right answers are spread evenly over A to D (15 each): the author script now places each non-numeric answer in the least-used position so far.

**Tested:** all eight lessons pass the three-pass check; Pokemon Mansion 1F Scientist Ted draws from the 25-question pool and re-asks a miss; Cinnabar Gym Super Nerd Zac draws gym-tier questions; Route 16 Doduo asks MD.001 to MD.003 in order; Route 21 Tangela asks its own bank; Blaine runs A1, A2 missed twice (Full Restore back to A1), A1 to A3, one overflow, B1 to B3, C1 to C3, D1 to D5, and the Volcano Badge is set; GRADES lists nine blocks with "7 Medicaid". ROM: 20.5 MB of 32 MB.

## Slice 4i: Section 8, ACA (Giovanni)

Sources: GI Ch. 19 (the Affordable Care Act) and GH201-405 ("A Hard Pill to Swallow", the ACA subsidy math). Both via Phil's Study Map notes. GI Ch. 19 is current to about 2020, so questions use the reading's rules (PTC 100-400% FPL, individual mandate penalty before it went to zero).

Viridian has almost no room, so the ACA is taught on One, Two and Three Island, which the game opens right after Blaine (per the curriculum map). Section 8 trainers are on Sevii Islands 1 to 3, Route 22 and 23, Victory Road and in Giovanni's gym. Route 22 now counts as Section 1 until the seventh badge, so the rival's first fight there still asks Section 1 questions (checked in test: pool 1 early, pool 8 late).

| Lesson | Spot | Prize |
|---|---|---|
| S8.L01 ACA Early Reforms | One Island sign | Max Potion |
| S8.L02 Rating Rules, EHB | One Island Pokemon Center, hiker | Ultra Ball |
| S8.L03 Exchanges, Metals | Kindle Road, Ember Spa sign | Max Repel |
| S8.L04 The Three Rs | Ember Spa, old man | Max Revive |
| S8.L05 Subsidies, Mandates | Two Island sign | Full Restore |
| S8.L06 Taxes, Waivers | Two Island Pokemon Center, kid | PP Up |
| S8.L07 Subsidy Math | Three Island Pokemon Center, rocker | Max Elixir |
| S8.L08 Silver Loading, RA | Three Island Mart, bug catcher | Rare Candy |

| Tier | Count | Levels |
|---|---|---|
| Wild | 15: Ponyta, Exeggcute, Machoke, Arbok, Marowak (3 each) | L1 |
| Trainer | 34 | L2-L4 |
| Gym, loose | 8 | L5-L6 |
| Giovanni scenarios | 17 parts, one per Pokemon: Viridian Health (3, Rhyhorn; age rating cap, tobacco cap, MLR rebate), Rocket Exchange (3, Dugtrio; metal level from AV, CSR variant, marketplace type), Earth Badge Mutual (3, Nidoqueen; transitional reinsurance with a cap, corridor proration, risk adjustment critique), Nidoking Benefits (3, Nidoking; employer mandate, Cadillac tax, small business credit), Giovanni Health (5, Rhyhorn; contribution, subsidy, net premium, the lower-rates paradox, competition critique) | L5-L6 |

**Tested:** all eight lessons pass the three-pass check (the One Island Pokemon Center test skips Celio's first-visit scene); Kindle Road Swimmer Garrett draws from the 34-question pool and re-asks a miss; Viridian Gym Cooltrainer Samuel draws gym-tier questions; Kindle Road Ponyta asks AC.001 to AC.003 in order; Victory Road Marowak and Arbok ask their banks; the early Route 22 rival asks Section 1 and the late one Section 8; Giovanni runs A1, A2 missed twice (Full Restore back to A1), A1 to A3, one overflow, B1 to B3, C1 to C3, D1 to D3, E1 to E5, and the Earth Badge is set; GRADES lists ten blocks with "8 ACA". ROM: 20.9 MB of 32 MB.

## Slice 4j: Town-map progress view

Phil's ask: a town map he can scroll that shows his percent per section or route and its category. On the GRADES screen (category list) SELECT now opens the town map. The name box shows the place, its GRADES category's percent right ("--" before any answer), and the category name on a second line. B goes back to GRADES, and B again to the field. The Town Map item and the Fly map are unchanged.

- Which category a place shows comes from where its questions come from: `tools/quiz/build_grades_map.py` reads `section_config.c`, each map's town-map section and the config areas, and writes `src/quiz/grades_map_gen.h` (67 places with a category). Route 3 shows Flow of Funds, Celadon, Route 7 and Pokemon Tower show RBC and reinsurance, Route 22 shows Reserving 101 until the seventh badge and ACA after.
- A dungeon shows over its town or route only when its category differs (Pokemon Tower over Lavender Town; Fuchsia City, not the Safari Zone).
- The percent is the whole category's, not the single route's: the save keeps results per topic, not per map. Per-route numbers would need a new save field (backlog).

**Tested:** GRADES shows SELECT MAP; the map opens on Fuchsia City (82%, 5 Medicare); a cursor tour over Pokemon Tower, Route 10, Saffron, Celadon, Route 4 and its Pokemon Center, Route 3, Pewter, Route 22, Indigo Plateau, Victory Road and Cinnabar shows the right name, percent and category; Route 22 shows 8 ACA with the seventh badge; B returns to GRADES with the same numbers and then to the field, and the START menu still opens. Evidence: project files `gh201u/step4/townmap-*.png`.

## Slice 4k: Elite Four mock exam

The League is the mock exam. Each Elite Four member covers two sections with the gym-tier (L5-L6) questions, three per Pokemon, 15 per member:

| Room | Sections | Gym-tier questions in the pool |
|---|---|---|
| Lorelei | 1 Reserving 101 and Flow of Funds, 2 Reserving calc | 24 |
| Bruno | 3 Beyond IBNR, 4 Financial statements and RBC | 28 |
| Agatha | 5 Medicare, 6 Regulation | 16 |
| Lance | 7 Medicaid, 8 ACA | 14, then the trainer tier |
| Champion | all eight, mixed | 82 |

The Champion's last party Pokemon (the starter's final form) asks the final five-part gym scenario of the player's weakest section on GRADES (lowest percent; no answers counts as 0%). Weak topics already hit "not very effective", so that Pokemon takes more answers: the exam ends on what the player knows least. Full Restore after two misses works as in the gyms.

Fixed on the way: two foes of the same species in a row (Lance's two Dragonairs) used to count as one, so the second went down after one answer and reused the last question. A new party slot now always starts a new foe.

**Tested:** Lorelei (15 questions, all Sections 1 and 2), Agatha (15, Sections 5 and 6, all gym tier), Lance (15, 14 gym tier then one ACA trainer-tier question; the second Dragonair took three answers), Champion with Section 5 poked weakest (17 answers over seven sections; Charizard asked Koga's "Koga Health" D1 to D5 at half damage, then two overflow questions). Giovanni's gym run and a Kindle Road trainer re-run unchanged. Bruno not run (same code path as the other three). Logs: project files `gh201u/step4/e4-*-run.txt`.

## Slice 4l: Playtest audit and post-game review

A scripted audit of the whole game against the content (full list: project files `gh201u/step4/playtest-audit.txt`):

- **Leaders:** every gym leader has one scenario per Pokemon, the last one five parts (Brock 2, Misty 2, Surge 3, Erika 3, Koga 4, Sabrina 4, Blaine 4, Giovanni 5).
- **Trainer maps:** 16 maps with trainers were in no section and fell back to Section 1: all on Sevii Islands 4 to 7 (post-game). Fixed: their trainers now ask a mixed review sample of every section's trainer and gym tiers. Tested on Five Island Resort Gorgeous (Swimmer Rayna: review pool of 100, a Medicaid question, a miss re-asked).
- **Wild species:** 107 species have no 201-U bank and still ask GH 101 questions, which are not graded. Most are water and fishing encounters (Psyduck, Magikarp, Gyarados, Tentacool, Horsea, Krabby, Goldeen, Poliwag) plus Golbat and Spearow on land. Closed on 2026-12-21, see "Wild species switch" below.
- **Bug fixed:** two same-species foes in a row counted as one (slice 4k).

What a headless run cannot judge, and only a real playthrough can: pacing between lessons and gyms, whether gym clocks feel fair, and question difficulty.

## Decisions made while building (Claude's calls, open to change)

- A missed scenario part is asked again instead of being swapped for another question.
- The model "Exam answer" line is shown after the explanation only on trainer and gym questions that are not calculations (on wild questions and calculations it repeated the explanation).
- Wild questions count toward a lesson's grade the same as harder ones, so a lesson can reach "mastered" on Route 1 questions alone. Weighting by tier is a backlog idea.
- Flow of Funds gym-tier questions are asked in the Pewter Gym, before the player has practiced the block on Route 3. The museum lessons come first, but a player who skips the museum meets them cold.
- Placement and prizes of all Section 1 to 4a lessons, including keeping Section 3 off the S.S. Anne.
- Giovanni's Rocket Hideout battle as the Section 4a midterm, with leader rules but the normal clock. Rocket Hideout trainers stay on the 4a pool as midterm practice.
- Section 4b as an area (Route 7, Celadon, Pokemon Tower) rather than splitting the section. Route 7 comes before the Celadon lessons, so Growlithe and Vulpix ask the first, most basic RBC questions.
- Koga gets four scenarios, one per Pokemon (two 3-part Koffing scenarios, Muk, and a 5-part Weezing finale), instead of three.
- Section 6 has no wild tier (Saffron has no grass); its easy questions are trainer rows at L2 instead.
- Section 7 wild questions ride on Doduo, Seel, Grimer, Koffing and Tangela. Other species on those maps keep their earlier banks (Growlithe and Vulpix in the Mansion ask RBC questions, Raticate asks Section 3), which works as review.
- The Research Room computer still shows its legendary bird e-mail before the Section 7 risk adjustment lesson.
- Giovanni gets five scenarios, one per Pokemon (four 3-part, a 5-part finale on the subsidy math).
- Route 22 is Section 1 until the seventh badge (code change in section_config.c), so the first rival fight is not an ACA exam.
- Section 8 wild questions ride on Ponyta and Exeggcute (Sevii) and Machoke, Arbok and Marowak (Victory Road area). Species with no bank yet (Spearow, Psyduck, Golbat) keep GH 101 questions.
- The gene therapy lesson and questions use the unofficial GH201-408 stand-in notes; swap them if Phil gets the real note.
- Section 5 lesson spots and prizes, including an Ultra Ball for the last lesson in the Warden's House.
- The midterm's overflow questions come from the whole Section 4 gym pool, so a 4b question can appear at Giovanni.
- A fast (critical) answer can finish a leader's Pokemon early, so the last part of a scenario is sometimes never asked (seen with Surge Health part e).
- Section 2 keeps Spearow on its GH 101 bank, since it also lives on Routes 3 and 22.
- Questions are kept to three lines on screen where possible, so R is not needed to read the ask. Dollar signs are written as K and M because the game font has no dollar sign.

## Backlog from this slice

- GRADES holds at most 96 topics (95 used). Any new topic needs the limit raised (it is part of the save layout).
- Town map: per-route percent (needs results saved per map, a new save field); green and red percent colors like GRADES; open a place's weakest lesson from the map.
- Mock exam: a score screen after the Champion (percent per section for the run); a timed mode closer to the real sitting; let the player pick the Elite Four order of sections.
- Numeric options are sorted, so the right answer sits in B or C more often (Section 4b: B 36, C 22, A 16, D 16; Section 5: B 21, C 16, D 13, A 9). Balance by picking distractors on both sides.
- Keep the midterm overflow to 4a gym rows only.

- Weight GRADES by question level, or grade wild and trainer tiers apart.
- Show exhibits (tables, memos) as images in battle for the longer scenarios.
- Drop the unused GH 101 questions from the ROM once every section is filled.
- Sort GRADES lessons weakest first.
- A harder last question for each Route 3 trainer, drawn from the gym tier, so the block has a capstone after practice.
- Link a lesson to its GRADES row (open the lesson for a weak topic from the GRADES screen).
- Shrink lesson images (shared tiles across cards) if ROM size ever matters.

## Wild species switch (2026-12-21)

Phil's call: the 107 wild species still on GH 101 questions switch to the section of the place where the player meets them, so their answers count toward GRADES.

- `tools/quiz/assign_wild_sections.py` (game repo) reads the FireRed wild tables, `section_config.c` and the areas, and writes `data/questions/wild_extra_201u.json`. `build_201u.py` reads that file and gives each species three wild-tier questions of its pool. Hand-picked banks did not move.
- A species goes to the earliest place the player can meet it. Fishing and water count from the point the method opens up: Old Rod is Section 3, Good Rod and Super Rod Section 5, Surf Section 7 (after Koga's badge, and Section 6 has no wild tier), Rock Smash Section 8. The Power Plant counts as Section 7 because it needs Surf.
- Result: Section 1 gets 1 species (Spearow), Section 2 gets 4, Section 3 gets 3 (Magikarp, Shellder, Tentacool), RBC area 1 (Gengar), Section 5 gets 26, Section 7 gets 23, Section 8 gets 21.
- The 28 Johto species (nearly all post-game) ask random questions from any section, three then the catch quiz. Phil's call: keep the post-game cheap. Before this the save did not track them, so they would have repeated one question and never been catchable. Their progress is 50 new bytes at the end of the save (`quizJohto`); older saves read them as zeros.
- Checked: 131 wild species have a 201-U bank and the other 28 are the Johto ones. In headless runs Magikarp asked a Section 3 question that landed on its GRADES topic, and on a save from the previous build Sentret went through its random questions, was caught, and stopped appearing.
- Not covered: scripted Articuno, Moltres and Mewtwo.
- Left as is: the GH 101 questions are still in the ROM (trainer fallbacks use them); dropping them stays on the backlog.

## Lesson / Talk menu (2026-12-21)

Phil's ask: every NPC or sign that has a lesson offers a quick choice between its original content and the learning content, so town hints and sign text are never lost.

- All 95 lesson spots had replaced a vanilla script. Each now opens with a two-line menu: LESSON / TALK for people, LESSON / READ for signs and objects. The cursor starts on LESSON and B closes the menu.
- TALK or READ runs the untouched vanilla script, side effects included: Fame Checker entries (Brock, Misty, Lt. Surge, Mr. Fuji), the museum fossil pictures, the Game Corner man turning back to his machine, and the Trainer School blackboard topics and notebook pages, whose scripts and text were restored.
- The lesson branch no longer sets Fame Checker entries, and the Pewter Gym sign text is vanilla again.
- Pattern for new lessons: `lessonmenu <label>_Talk, MULTICHOICE_LESSON_READ` after `lock`/`lockall` (macro in `asm/macros/event.inc`, notes in `tools/quiz/lessons/README.md`).
- Checked in headless runs: the school blackboard (READ, LESSON, B), the school notebook (READ) and the Viridian Pokemon Center gentleman (TALK, LESSON). The other spots use the same generated pattern and were checked by the build only.

