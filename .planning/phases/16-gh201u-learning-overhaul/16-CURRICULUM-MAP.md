# Phase 16: GH 201-U Learning Overhaul: Curriculum Map

**Status:** Draft v1 (2026-12-16), Step 1 of 4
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

## 3. Syllabus → section allocation

Read order follows the Strategy Guide (Reserving → Financial Statements → Regulation → Gov Programs → Flow of Funds).

| # | Gym | Maps (from `section_config.c`) | Topic block | Readings | LOs | Subtopics |
|---|-----|------|-------------|----------|-----|----:|
| 1 | Brock | Pallet → Route 1/2 → Viridian → Forest → Pewter | **Reserving 101:** dates, lags, reserve vs liability, reserve components, method overview | GI Ch. 39 | 1a, 1b | 23 |
| 2 | Misty | Route 3, Mt Moon, Route 4, Cerulean, Route 24/25 | **Reserving methods + calc:** development/completion factors, projection, loss ratio, PAD | GH201-100 | 1b, 1c | 31 |
| 3 | Surge | Route 5/6/11, Vermilion, S.S. Anne, Diglett's Cave | **Beyond IBNR:** environmental factors, data quality, non-IBNR reserves, PDR, Reserving ASOPs (5, 7, 23, 41, 42) | PDR paper (+SN407), ASOPs | 1d–1g | 69 |
| 4 | Erika | Routes 7–10, Rock Tunnel, Lavender, Pokémon Tower, Celadon | **Financial statements:** stat vs GAAP, building and reading the statements, auditors | GH201-400, Read.Think.Write, ASOP 21 | 2a, 2b, 2e | 54 |
| 5 | Koga | Routes 12–15, Fuchsia, Safari Zone | **Performance, capital, reinsurance:** ROE/DuPont/Gordon, RBC (H0–H4), reinsurance types | GI 43, GI 41, GH201-101/401/402 | 2c, 2d | 90 |
| 6 | Sabrina | Saffron, Silph Co | **Regulation + ACA:** policy process, state vs federal, Rx/patent regulation, ACA rules | GI 4/15/16/17, 4 Actuary articles, SN408, GI 19, GH201-405 | 3a, 3b, 4c | 132 |
| 7 | Blaine | Routes 16–21, Seafoam, Cinnabar, Mansion | **Medicare + Medicaid:** MA, Part D, ESRD, Medicaid managed care, ASOP 49 | GI 9, MA articles, GH201-403/404/406, ASOP 49 | 4a, 4b | 108 |
| 8 | Giovanni | Route 22/23, Victory Road | **Flow of funds:** framework, physicians, hospital market power, Canada | GH201-102, Getzen, CIA paper | 5a–5d | 62 |
| E4 | Elite Four + Champion | Indigo Plateau | **Mock exam:** all topics, weighted by syllabus % | all | all | — |

**Weight check vs syllabus:**
- Reserving gets 3 of 8 sections (37.5%) vs 30–40% ✓
- Financial Statements gets 2 of 8 (25%) vs 25–35% ✓ (low end)
- Regulation: ACA moved into Sabrina so regulation-flavored content fills ~1.5 sections ✓
- Gov programs gets 1 section plus ACA crossover ✓
- Flow of Funds gets 1 section (12.5%) vs 5–15% ✓

**ASOP 23 and ASOP 41 can be tested anywhere** (per the Strategy Guide), so they get taught in Section 3 and then reappear as Critique questions in every later gym.

---

## 4. Room check: lessons vs NPC slots

Lesson slots = NPCs + signs. Trainer slots = trainers who can deliver a pre-battle lesson card.

| # | Section | Maps | NPCs | Signs | Trainers | Subtopics | Fits in NPCs+signs? | Plan |
|---|---------|-----:|-----:|------:|---------:|----------:|:---:|------|
| 1 | Brock | 21 | 74 | 43 | 6 | 23 | ✅ lots of room | NPC lessons only, 2–3 NPCs per lesson (intro/recap) |
| 2 | Misty | 18 | 52 | 24 | 37 | 31 | ✅ | Mt Moon trainers run calc drills |
| 3 | Surge | 44 | 73 | 31 | 35 | 69 | ✅ tight-ish | S.S. Anne cabins = one ASOP per cabin |
| 4 | Erika | 52 | 156 | 100 | 78 | 54 | ✅ huge | Celadon Dept Store floors = balance sheet line items |
| 5 | Koga | 24 | 64 | 39 | 49 | 90 | ⚠️ 103 slots / 90 subtopics | Routes 12–15 trainers (43 of them) carry RBC/reinsurance cards |
| 6 | Sabrina | 24 | 75 | 113 | 42 | 132 | ✅ | Silph Co floors = state vs federal; signs carry law summaries |
| 7 | Blaine | 25 | 39 | 49 | 75 | 108 | ⚠️ 88 slots / 108 subtopics | **Trainer-taught section** (Routes 16–21 have 53 trainers and only 4 NPCs). Mansion journals = lesson pages |
| 8 | Giovanni | 16 | 55 | 4 | 22 | 62 | ⚠️ 59 / 62 | Victory Road trainers carry lessons |

Not every subtopic needs its own NPC. Minor subtopics merge into one lesson deck. The ⚠️ sections are where Phil's "put topic info on route trainers" rule kicks in.

**Fun fits worth keeping:** Blaine's gym is already a quiz gym in the original game (quiz machines open doors), so it's a natural gym-exam room. Silph Co's 11 floors work as a regulation "building code". Pokémon Tower works as the "statement graveyard" for Erika's audit topics (ASOP 21).

---

## 5. Question budget (target for Step 4)

Target ~600 questions. Split by syllabus midpoint weights, normalized:

| Topic | Weight | Qs | Wild L1 | Trainer L2–L4 | Gym L4–L6 |
|-------|-------:|---:|----:|----:|----:|
| Reserving (S1–S3) | 32% | 190 | 60 | 85 | 45 |
| Financial Statements (S4–S5) | 27% | 165 | 50 | 75 | 40 |
| Regulation + ACA (S6) | 18% | 110 | 35 | 50 | 25 |
| Gov Programs (S7) | 14% | 85 | 25 | 40 | 20 |
| Flow of Funds (S8) | 9% | 50 | 15 | 25 | 10 |
| **Total** | | **600** | 185 | 275 | 140 |

Elite Four draws from the full pool, so it adds no new questions.

---

## 6. CSV schema (v2, replaces GH 101 format)

One row per question (options inline, not one row per option like the GH 101 sheet). See `16-QUESTIONS-201U-SAMPLE.csv`.

| Column | Example | Notes |
|--------|---------|-------|
| `Question_ID` | `S1.RES.001` | Section.Topic.seq |
| `Section` | `1` | 1–8, E4 |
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
  - *GH201-408-26: A Tale of Two Systems: How Regulatory and Market Structures Make US Gene Therapies Pricier than Europe's.* Section 6 (Regulation, LO 3b). Its lessons and questions are held as a placeholder until the text is available. No free copy was found online.
- **Stand-ins for the two missing readings (2026-12-16):** Phil chose not to buy SN407/SN408. Unofficial notes built from free public sources, structured by verb, live in `16-STANDIN-407-PDR-SUPPLEMENT.md` and `16-STANDIN-408-GENE-THERAPY-PRICING.md`, with 25 draft questions in `16-QUESTIONS-STANDIN-407-408.csv` (IDs 801+, `Source` prefixed `STANDIN`, lessons `S3.L407` and `S6.L408`). They are not the SOA notes. Keep the `STANDIN` tag so these rows can be down-weighted or swapped if the real notes show up.
- **Health Reserves scan** (SN100) ends mid-sentence at printed p.74 (from the Study Map Issues tab).
- **MC ≠ written exam.** Exam_Answer lines and the gym's multi-part scenarios are the mitigation. The game can't grade written prose, and that's fine for a study tool.
- **Screen budget:** 240×160 at 16 colors. One idea per card. Tables max ~5 rows × 4 cols per image.

## Backlog (parked)

- Type-based moves (old ENH-D)
- Sevii Islands (441 NPCs, unused) as a post-game review region / spaced-repetition zone
- Topic journal (Pokédex-style list of lessons seen + mastery %)
- Review NPCs that resurface your most-missed concepts
