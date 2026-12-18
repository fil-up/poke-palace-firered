# Phase 16, Step 4: GH 201-U content in the game

Step 4 fills the eight sections with GH 201-U questions and lessons, one playable slice at a time. This file is the running record: what is in, how it is wired, and what is next.

## Build order

| Slice | Content | Status |
|-------|---------|--------|
| 4a | Pipeline v2 + Section 1 Reserving 101 questions (GI Ch. 39) | Built, in review |
| 4a+ | Section 1 lessons on NPCs (Viridian, Pewter) | Built, in review |
| 4b | Section 1 Flow of Funds (Pewter Museum; SN102, SN103, CAN13) | Planned |
| 4c-4i | Sections 2 to 8 in curriculum order (see 16-CURRICULUM-MAP.md) | Planned |
| 4j | Town-map progress view, Elite Four mock exam, full playtest | Planned |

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
- ROM after this slice: 16,599,164 bytes, about 178 KB under 16 MB. The eight new lessons cost about 549 KB. Slice 4b moves the ROM to the 32 MB size.

## Decisions made while building (Claude's calls, open to change)

- A missed scenario part is asked again instead of being swapped for another question.
- The model "Exam answer" line is shown after the explanation only on trainer and gym questions that are not calculations (on wild questions and calculations it repeated the explanation).
- Wild questions count toward a lesson's grade the same as harder ones, so a lesson can reach "mastered" on Route 1 questions alone. Weighting by tier is a backlog idea.
- Questions are kept to three lines on screen where possible, so R is not needed to read the ask. Dollar signs are written as K and M because the game font has no dollar sign.

## Backlog from this slice

- Weight GRADES by question level, or grade wild and trainer tiers apart.
- Show exhibits (tables, memos) as images in battle for the longer scenarios.
- Drop the unused GH 101 questions from the ROM once every section is filled.
- Sort GRADES lessons weakest first.
- Link a lesson to its GRADES row (open the lesson for a weak topic from the GRADES screen).
- Shrink lesson images (shared tiles across cards) if ROM size ever matters.
