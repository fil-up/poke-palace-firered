# Phase 16: GH 201-U Learning Overhaul: Curriculum Map

**Status:** Draft v2 (2026-12-16), Step 1 of 4. v2 = Option C ordering + corrected NPC audit
**Goal:** Swap GH 101 content for GH 201-U and turn the game from "quiz with battles" into "learn → practice → exam".

Sources used:
- SOA GH 201-U syllabus + Course Strategy Guide (Nov 2026 / Mar 2027 / Jul 2027)
- 5 past exams: Fall 2024 GHVRU, Spring 2025 GHVRU, Nov 2025, Mar 2026, Jul 2026 GH 201-U
- Phil's Study Map `GH201U_Coverage_and_Concepts.xlsx` (570 subtopics, 1,582 concepts, 6,960 links, 196 calc examples)
- NPC/trainer/sign audit of every `data/maps/*/map.json` in the decomp

---

## 1. The core loop (one sentence per tier)

| Tier | Where | What it does | Verbs used |
|------|-------|--------------|-----------|
| **Lesson** | Town NPCs, signs (plus route trainers before battle in thin areas) | Teaches one topic as an image-first card deck | All verbs, in ladder order |
| **Wild** | Grass / caves / water | One simple recall question | List, Identify, Define, State |
| **Trainer** | Route + building trainers | 1 question per Pokémon, on the topics just taught | Describe, Explain, Compare/Contrast, 1-step Calculate |
| **Gym** | Gym interior (locked in, no healing) | Exam-style scenario with parts (a)–(e), like a real SOA question | Multi-step Calculate, Critique, Assess, Recommend |
| **Elite Four + Champion** | Indigo Plateau | Mixed mock exam weighted by syllabus % | Everything |

**Gym rules (Phil, 2026-12-16):** Once you enter, you can't leave and there's no healing. Losing to the leader *or any gym trainer* = normal whiteout to the Pokémon Center.

---

## 2. Question-type model (the "verb ladder")

SOA writes every question part with a command verb tied to a learning level. Tagged from 150 question parts across 5 past exams (`16-PAST-EXAM-SEED-INDEX.csv`):

| Level | Verbs | Parts | Share | Game tier |
|-------|-------|------:|------:|-----------|
| L1 Recall | List, Identify, Define, State | 38 | 25% | Wild |
| L2 Understand | Describe, Explain | 41 | 27% | Trainer |
| L3 Compare | Compare, Contrast | 10 | 7% | Trainer |
| L4 Calculate | Calculate | 37 | 25% | Trainer (1-step) / Gym (multi-step) |
| L5 Judge | Critique, Assess, Evaluate | 9 | 6% | Gym |
| L6 Act | Recommend, Propose, Develop, Create, Construct | 14 | 9% | Gym |

**Takeaway:** Calculate is the single biggest verb, and L1+L2 together are half the exam. The game's question mix should roughly match this. Wild battles will over-index on L1 because there are so many of them, and gyms fix that by being L4–L6 heavy.

### Turning written-answer verbs into 4-option multiple choice

The real exam is written-answer; the GBA gives us 4 options. Each verb gets a fixed MC pattern so content authors (and agents) don't improvise:

| Verb | MC pattern | Image use |
|------|-----------|-----------|
| List | "Which is NOT one of the [N] X?" or "Which set correctly lists X?" | Icon grid of the items |
| Identify / Define / State | Term → definition, or definition → term | Term card |
| Describe / Explain | "Which best explains why…" (cause → effect) | Flow arrow diagram |
| Compare / Contrast | "Which is true of A but NOT B?" | 2-column A vs B card |
| Calculate | Exhibit + numeric options. Distractors = named common mistakes | Data exhibit (triangle, table) full-screen |
| Critique | NPC quotes an "actuarial memo" → "What's the main flaw?" | Memo excerpt card |
| Assess / Evaluate | "Is this appropriate?" → verdict + reason options | Scenario card |
| Recommend | Scenario → best next action | Scenario card |

**Every explanation ends with an "Exam answer:" line** written the way an SOA model solution would phrase it. That's the bridge from MC to the written exam.

### Seed → generate rule (Phil's example)

1. **Seed:** each past-exam / curated part becomes a row tagged with LO + verb (e.g. "List the types of claim reserves", L1).
2. **Climb:** generate siblings on the *same concept* at other levels: Describe each type (L2), Contrast claim reserve vs claim liability (L3), Calculate a reserve with one method (L4), Critique a memo that uses the wrong method (L5).
3. **Compare pairs come from the concept graph:** any two concepts linked in `Links` (6,960 edges) that share an LO are a candidate Compare/Contrast question (e.g. PDR vs contract reserve, a real Nov 2025 part).

### Lesson structure mirrors the ladder

Each lesson is one topic, laid out as the ladder so the NPC literally walks you up the levels:

```
[L1 LIST]     "There are 4 pieces to X"          ← icon grid
[L2 DESCRIBE] one card per piece                 ← one image per card
[L3 COMPARE]  A vs B card                         ← 2-column image
[L4 CALC]     worked example, 1 step per page     ← exhibit image
[L5 TRAP]     "Spot the flaw" memo excerpt        ← memo card
```

Controls (Step 2 builds this): **L/R** = move between ladder levels · **Up/Down** = items within a level · **A** = drill into detail/example · **Select** = topic index / recap · **B** = exit.

---

## 3. Syllabus → section allocation (Option C: locked chain + floaters)

**Decision (Phil, 2026-12-16):** don't follow strict learning-objective order. Keep the real prerequisite chain in order and place everything else by available space.

- **Locked chain (order matters):** Reserving 101 → Reserving calc → PDR / non-IBNR / ASOPs → Financial statements → RBC / reinsurance / performance.
- **Floaters (standalone, placed by space):** Flow of Funds, Medicare, Regulation, Medicaid, ACA.
- **Player's choice:** Erika, Koga and Sabrina can be beaten in any order in FireRed. Koga (Medicare) and Sabrina (Regulation) are both floaters, so that freedom costs nothing.

| # | Gym | Topic block | Type | Readings | LOs | Subtopics |
|---|-----|-------------|------|----------|-----|----:|
| 1 | Brock | **Reserving 101** (dates, lags, reserve vs liability, components, method overview) + **Flow of Funds** ("follow the money" intro: framework, physicians, hospitals, Canada) | chain + floater | GI 39; GH201-102, Getzen, CIA paper | 1a, 1b; 5a–5d | 23 + 62 = 85 |
| 2 | Misty | **Reserving calc:** development / completion factors, projection, loss ratio, PAD | chain | GH201-100 | 1b, 1c | 31 |
| 3 | Surge | **Beyond IBNR:** environmental factors, data quality, non-IBNR reserves, PDR, Reserving ASOPs (5, 7, 23, 41, 42) | chain | PDR paper (+SN407), ASOPs | 1d–1g | 69 |
| 4 | Erika | **Financial statements** (stat vs GAAP, building and reading statements, auditors), then **RBC, reinsurance, performance** (H0–H4, reinsurance types, ROE / DuPont / Gordon) | chain | GH201-400, Read.Think.Write, ASOP 21; GI 41, GI 43, GH201-101/401/402 | 2a–2e | 54 + 90 = 144 |
| 5 | Koga | **Medicare:** Parts A–D, Medicare Advantage, Part D, ESRD | floater | GI 9 (Medicare part), MA articles, GH201-403/404 | 4a | 54 |
| 6 | Sabrina | **Regulation:** policy process, state vs federal, Rx and patent regulation, gene therapy | floater | GI 4/15/16/17, 4 Actuary articles, SN408 | 3a, 3b | 97 |
| 7 | Blaine | **Medicaid:** program structure, risk-based managed care, capitation rates, ASOP 49 | floater | GI 9 (Medicaid part), GH201-406 + Excel, ASOP 49 | 4b | 56 |
| 8 | Giovanni | **ACA (capstone):** touches regulation, Medicaid expansion and risk adjustment, so it comes last | floater | GI 19, GH201-405 | 4c | 35 |
| E4 | Elite Four + Champion | **Mock exam:** all topics, weighted by syllabus % | | all | all | |

**Erika is the long one** (25–35% of the exam in one section), so it gets a midterm:
1. Financial statements are taught on the way in (Routes 9–10, Rock Tunnel, Lavender, Route 8).
2. **Midterm: Giovanni in the Rocket Hideout** tests financial statements.
3. RBC, reinsurance and performance are taught in Celadon (Dept Store, Condominiums, Game Corner).
4. **Final: Erika's gym** tests both halves.

**Why this order still respects the exam:**
- All of Reserving (30–40%) is finished by gym 3, so the biggest topic gets the most review time.
- Financial Statements (25–35%) is finished by gym 4.
- ASOP 23 and ASOP 41 can be tested anywhere (per the Strategy Guide). They're taught in Section 3 and come back as Critique questions in every later gym.

---

## 4. Room check: lessons vs NPC slots

**Audit method (v2, corrected).** Counted from every `data/maps/*/map.json`:
- **People** = object events that are not trainers, minus rocks, cut trees, boulders, item balls, legendary sprites, Pokémon sprites, and functional NPCs (nurses, mart clerks, Cable Club staff).
- **Signs** = readable `bg_events` of type sign, minus Silph Co doors, slot machines, trash cans, cages, braille and quiz machines.
- **Lesson slots** = people + signs. **Trainers** can carry a pre-battle lesson card on top of that.
- Per-map numbers are in `16-NPC-AUDIT.csv`.

> The v1 audit counted rocks, boulders, cut trees and 80 Silph Co doors as lesson slots. That inflated every section, Sabrina and Giovanni the most. The numbers below are the corrected ones.

| # | Gym | Topic | Subtopics | Lesson slots | Trainers | Verdict |
|---|-----|-------|----------:|-----:|-----:|---------|
| 1 | Brock | Reserving 101 + Flow of Funds | 85 | 110* | 6 | ✅ fits once Pewter Museum moves here |
| 2 | Misty | Reserving calc | 31 | 51 | 37 | ✅ trainers run calc drills |
| 3 | Surge | PDR, non-IBNR, ASOPs | 69 | 71 | 35 | ✅ snug. S.S. Anne cabins = one ASOP each |
| 4 | Erika | Fin statements + RBC + reinsurance | 144 | 155* | 78 | ✅ snug, 78 trainers as backup |
| 5 | Koga | Medicare | 54 | 77 | 49 | ✅ |
| 6 | Sabrina | Regulation | 97 | 91 | 42 | ⚠️ 6 over. Silph Co trainers carry the Rx-regulation articles |
| 7 | Blaine | Medicaid | 56 | 60 | 67 | ✅ most of the trainers are on Routes 16–21, good for drills |
| 8 | Giovanni | ACA | 35 | 24 (+82 Sevii) | 21 (+24) | ⚠️ needs overflow, see below |

\* Pewter Museum (22 slots) is currently mapped to Erika's section in `section_config.c`. It moves to Section 1 and becomes the Flow of Funds exhibit hall. Brock goes 88 → 110, Erika 177 → 155.

**Two fixes this layout needs:**
1. **Giovanni's area is tiny** (24 slots: Route 22/23, Viridian Gym, Victory Road). ACA lessons go on **Sevii Islands 1–3**, which the original game opens right after Blaine (82 slots, 24 trainers). Giovanni's gym stays the ACA exam. Victory Road trainers do mixed review before the Elite Four.
2. **Sabrina is 6 over.** The four Rx / patent regulation articles (32 subtopics) ride on Silph Co and Saffron trainers.

Not every subtopic needs its own NPC, since minor subtopics merge into one lesson deck. Slots ≥ subtopics just means there's no squeeze.

**`section_config.c` changes for Step 3:**
- `MAP_PEWTER_CITY_MUSEUM_1F/2F` → `QUIZ_SECTION_BROCK`
- Sevii Islands 1–3 maps (One, Two, Three Island + Kindle Road, Treasure Beach, Cape Brink, Bond Bridge, Three Isle Port/Path, Mt. Ember, Berry Forest) → `QUIZ_SECTION_CHAMPION`

**Fun fits worth keeping:** Pewter Museum as the "health system museum" for Flow of Funds. Blaine's gym is already a quiz gym in the original game. Silph Co's 11 floors as the regulation "building code". Sevii Islands as the ACA marketplace islands.

---

## 5. Question budget (target for Step 4)

Target ~600 questions, split by syllabus midpoint weights (normalized), then by gym:

| # | Gym | Topic | Qs | Wild L1 | Trainer L2–L4 | Gym L4–L6 |
|---|-----|-------|---:|----:|----:|----:|
| 1 | Brock | Reserving 101 | 45 | 15 | 20 | 10 |
| 1 | Brock | Flow of Funds | 50 | 15 | 25 | 10 |
| 2 | Misty | Reserving calc | 65 | 20 | 30 | 15 |
| 3 | Surge | PDR, non-IBNR, ASOPs | 80 | 25 | 35 | 20 |
| 4 | Erika | Financial statements | 75 | 25 | 35 | 15 (midterm) |
| 4 | Erika | RBC, reinsurance, performance | 90 | 25 | 40 | 25 |
| 5 | Koga | Medicare | 42 | 12 | 20 | 10 |
| 6 | Sabrina | Regulation | 80 | 25 | 37 | 18 |
| 7 | Blaine | Medicaid | 43 | 13 | 20 | 10 |
| 8 | Giovanni | ACA | 30 | 10 | 13 | 7 |
| | **Total** | | **600** | 185 | 275 | 140 |

By topic: Reserving 190 (32%), Financial Statements 165 (27%), Regulation + ACA 110 (18%), Gov Programs 85 (14%), Flow of Funds 50 (9%). Elite Four draws from the full pool, so it adds no new questions.

---

## 6. CSV schema (v2, replaces GH 101 format)

One row per question (options inline, not one row per option like the GH 101 sheet). See `16-QUESTIONS-201U-SAMPLE.csv`.

| Column | Example | Notes |
|--------|---------|-------|
| `Question_ID` | `S1.RES.001` | Section.Topic.seq |
| `Section` | `1` | 1–8 = gym number per Section 3 table |
| `Topic` | `Reserving` | Syllabus topic |
| `LO` | `1a` | Syllabus learning outcome |
| `Verb` | `List` | SOA command verb |
| `Level` | `L1` | L1–L6 per table above |
| `Tier` | `wild` | wild / trainer / gym |
| `Gym_Scenario` | `S1.GYM` | Groups gym parts (a)–(e) under one scenario; blank otherwise |
| `Source` | `GI39 p.663` | Reading + page |
| `Seed_Of` | `2026-jul Q2(a)` | Past exam part it's modeled on; blank if generated |
| `Lesson_ID` | `S1.L01` | Lesson that teaches it |
| `Image_Ref` | `s1_lags.png` | Optional exhibit / card |
| `Question` | | ≤ 3 GBA text pages |
| `A`–`D` | | Options |
| `Correct` | `C` | |
| `Explanation` | | Why right + what each trap was |
| `Exam_Answer` | | One-line SOA-solution-style phrasing |

---

## 7. Open items / risks

- **Missing readings (confirmed by Phil 2026-12-16):**
  - *GH201-407-26: Supplement to PDR Paper.* It's an SOA study note (purchase only). The base 2007 AAA PDR paper is already in the folder (PDR07). Section 3 PDR questions are written from the 2007 paper and tagged `Source=PDR07` + `Verify=SN407`. Once the supplement is in hand, re-check those rows, and the supplement wins wherever the two conflict (per the Strategy Guide).
  - *GH201-408-26: A Tale of Two Systems: How Regulatory and Market Structures Make US Gene Therapies Pricier than Europe's.* Section 6 (Sabrina, Regulation, LO 3b). Its lessons and questions are held as a placeholder until the text is available. No free copy was found online.
- **Health Reserves scan** (SN100) ends mid-sentence at printed p.74 (from the Study Map Issues tab).
- **MC ≠ written exam.** Exam_Answer lines and the gym's multi-part scenarios are the mitigation. The game can't grade written prose, and that's fine for a study tool.
- **Brock's area has only 6 trainers**, so Reserving 101 and Flow of Funds get little trainer-tier (L2–L4) practice there. Proposed fix for Step 2: every lesson deck ends with a one-question check, and Route 3 trainers (start of Misty's section) review Section 1.
- **Screen budget:** 240×160 at 16 colors. One idea per card. Tables max ~5 rows × 4 cols per image.

## Backlog (parked)

- Type-based moves (old ENH-D)
- Sevii Islands 4–7 (post-game) as a review region / spaced-repetition zone
- Topic journal (Pokédex-style list of lessons seen + mastery %)
- Review NPCs that resurface your most-missed concepts
