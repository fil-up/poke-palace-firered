# Area-by-area agent playtest (2026-12-28)

Asked by Phil before starting the real playthrough on a phone (RetroArch).
An agent played the built ROM headless (mGBA core), in the order the player
reaches things. Tools: `pokefirered/tools/quiz/playtest/` (README there).
Game commit tested: `f705f77aafe883531295f09bece24de7cf2653e2` (main with save protection + the two fixes below).

## Result by area

| Area | What was checked | Result |
|---|---|---|
| Opening (Pallet to Pewter) | Real button presses only: intro, naming, starter, first rival, Route 1 wilds and catch quiz, parcel, Pokédex, catching tutorial, Viridian Forest, Pewter Gym door rules, locked exit, gym trainer, Brock, badge and TM | Pass after fix 1 |
| Saving | START > SAVE, console reset, CONTINUE; `make check-saves` (4 of 4 older saves load) | Pass |
| Losing | Time-out in a gym, whiteout to the Pokémon Center, re-entry; Full Restore after two misses | Pass |
| Lessons, all sections | 95 lessons at 105 spots: LESSON, every card, miss then pass the check, prize once, TALK/READ original text, B | 95 of 95 pass |
| Trainers, all maps | 442 trainers: one wrong answer then right answers, pool matches the section, question counts, flag set | 440 pass, 2 not reachable by the tool |
| Double battles | 14 pairs | Pass |
| Gym leaders | All 8, plus Rocket Hideout Giovanni: 3 per Pokémon, 5 on the last | Pass |
| Story bosses | 7 rival fights, Silph Giovanni | Pass |
| Pokémon League | Lorelei, Bruno, Agatha, Lance, Champion, Hall of Fame, credits | Pass |
| Wild Pokémon | 159 species: 201-U question, then the catch | 159 of 159 pass |
| One-off Pokémon | Snorlax, Electrode, Hypno, Zapdos, Articuno, Mewtwo | Pass after fix 2 |

Not reachable by the tool (no reason to think they are broken): Swimmer
Abigail (Kindle Road, open water) and Biker William (Cycling Road slope).

## Fixed

1. `DEBUG_QUICK_START` was on in `src/oak_speech.c`: a new game forced BOY and
   default names. Off now.
2. Snorlax, the Power Plant Electrode, Hypno, the birds and Mewtwo showed "No
   questions available." and ran as a plain battle. They now ask questions in
   a row (10 for legendaries and Snorlax, 5 for the others), then the catch.
   A wrong answer makes them flee, as legendaries already did.
3. Gym leaders ask every part of their scenario (Phil's call, same day). Double
   damage could faint a leader's Pokémon before the later parts were asked
   (Brock's 5-part set often ended at part c). While parts are left, a hit
   stops one half question short and the last part lands the knockout.

## Seen, not changed (Phil's call)

- Double battles: both Pokémon get the same question and the second answer
  decides the turn.
- After a miss a regular trainer asks the same question again.
- Oak still says to throw Poké Balls at wild Pokémon.
- Mewtwo, Articuno and Moltres still ask GH 101 questions (parked earlier).

## Re-running

After any game change: `make`, `make check-saves`, then `boot.py`,
`mkbase.py` and the sweep for the area that changed. Save states made by the
tools only load on the build that made them.
