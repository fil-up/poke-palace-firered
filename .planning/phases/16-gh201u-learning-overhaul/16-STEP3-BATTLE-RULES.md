# Phase 16, Step 3: Battle rules

What the battle rework changed in the game code (`pokefirered` submodule). The answer flow itself is unchanged: the question shows at the command menu, the four move slots are the four answers, and confirming a move locks the answer in (see `BATTLE_SPEC.md`). What an answer does to the battle changed in Step 3b: see "Timed questions and real moves" below.

## Questions per opposing Pokémon

| Fight | Questions | Notes |
|---|---|---|
| Wild | 1 | Unchanged: mastery count per species, then the capture quiz |
| Any trainer outside a gym or the League (routes, caves, Rockets, rival) | 1 | Wrong answer: the same question comes back |
| Gym trainer | 2 | |
| Gym leader | 3, and 5 on the last Pokémon | The 5 is sized for an exam-style scenario with parts (a) to (e) |
| Elite Four | 3 | |
| Champion | 3, and 5 on the last Pokémon | |
| Ghost Marowak | 5 | Unchanged special encounter |
| Wild legendary | 10 | Unchanged: a wrong answer makes it flee |

All of these are `#define`s at the top of `include/quiz/trainer_scaling.h`. The old bonuses for evolution stage and evolution-line length are gone.

**Wrong answers in multi-question fights** cost a quarter of your max HP in two hits (an eighth from confusion, an eighth from the foe's move; see below) and you get a different question, but progress on the current Pokémon is kept (`QUIZ_WRONG_ANSWER_RESETS_PROGRESS` is `FALSE`). Before this step a wrong answer reset the count to zero. With no healing in gyms, HP is already the price, and scenario parts (a) to (e) should not restart from (a).

## Timed questions and real moves (Step 3b)

Battles are a race against the clock. The foe only attacks after a wrong answer (playtest round 1; before that it never attacked) and never uses items or switches: time is the opponent.

**The clock is your HP bar.**

- While a question is waiting for an answer, the active Pokémon loses HP in real time. Time spent in the bag or party screen counts. The clock stops the moment an answer is locked in and does not run while an explanation is on screen.
- A full bar lasts **70 seconds plus 1 second per 6 characters** of question and answer text, capped at 200. On the 885 questions in the ROM that is 2 minutes for the median question, about 85 seconds for the shortest, and under 150 for nine out of ten. (Playtest round 1: Phil asked for 2 minutes a question, down from 3, since the exam runs about 3.5 minutes a point and a multiple-choice question is about half a point of thinking.)
- **Out of time:** a "Time's up! The answer was:" screen shows the right answer and the explanation (A to continue, R to page). Then "CHARMANDER ran out of time!", it uses STRUGGLE and the recoil faints it. A time-out counts as a miss: in a multi-question fight it adds to the wrong-answer streak and the next Pokémon gets a different question with a fresh clock. (Playtest round 3. Before that there was no screen and the same question came back.)
- **Wrong answer:** the explanation comes up first, headed "Incorrect. The answer was:" and the right answer. Then "CHARMANDER is confused!", the confusion birds, "It hurt itself in its confusion!", and it loses an eighth of its max HP. Then the foe attacks with its own move and animation for another eighth. If the foe picked a status move, one of its damaging moves is used instead (Tackle if it knows none), so the hit always looks like a hit. If the confusion damage knocks your Pokémon out, the foe does not attack the replacement. A failed capture question still makes the wild Pokémon flee and it does not attack.
- **Right answer:** the explanation is headed "Correct!", then your move plays.
- **Two wrong answers in a row in a gym or the League** (playtest round 2, Phil's ask): on the second one the foe's trainer uses a FULL RESTORE instead of attacking ("LEADER BROCK used FULL RESTORE!"). The foe's HP bar is the progress bar, so the questions already answered on that Pokémon start over. You still take the confusion eighth. A right answer resets the streak, and so does the Full Restore. It is only used when there is progress to wipe, so two misses on a fresh Pokémon just mean two normal hits. The foe does not act on a turn where your Pokémon faints (confusion knockout or time-out), so in that case the Full Restore comes on the next miss. `QUIZ_FULL_RESTORE_WRONG_STREAK` in `include/quiz/quiz_timer.h` (0 turns it off). Fights with one question per Pokémon never trigger it.
- **The clock starts fresh on every question** (checked in round 2): it stops the moment an answer is locked in, does not run during the explanation or the animations, and restarts with nothing carried over when the next question appears. HP already lost does not come back, so a Pokémon at a quarter of its HP has a quarter of the time.
- **Inside a locked gym the clock is stretched per gym** (playtest round 3; it was a flat 3x). HP never comes back in a gym, so the whole team's HP is one time bank for every question in the building. The stretch is the number of questions the gym asks divided by 6, so a full team of six gets one normal question clock (about 2 minutes) per question on average, before misses. It is counted at run time from the gym's trainer parties and the question counts in `trainer_scaling.h`, never below 2x. Tunables: `QUIZ_TIMER_GYM_TEAM_SIZE`, `QUIZ_TIMER_GYM_MIN_STRETCH`. EMU SPEED has to match the speed the emulator is really running at during the battle: set to 2.3x but played at normal speed, every bar lasts 2.3 times longer.

| Gym | Trainers | Pokémon | Questions | Clock stretch | Full bar, typical question |
|---|---|---|---|---|---|
| Pewter | 1 + Brock | 4 | 12 | 2.0x | 4 min |
| Cerulean | 2 + Misty | 5 | 14 | 2.3x | 4.7 min |
| Vermilion | 3 + Lt. Surge | 8 | 21 | 3.5x | 7 min |
| Celadon | 7 + Erika | 21 | 47 | 7.8x | 15.7 min |
| Fuchsia | 6 + Koga | 18 | 42 | 7.0x | 14 min |
| Saffron | 7 + Sabrina | 20 | 46 | 7.7x | 15.3 min |
| Cinnabar | 7 + Blaine | 20 | 46 | 7.7x | 15.3 min |
| Viridian | 8 + Giovanni | 29 | 65 | 10.8x | 21.7 min |

With fewer than six Pokémon the average drops in proportion (four Pokémon at Pewter: 80 seconds a question). A miss still costs a quarter of a bar, so in the late gyms a miss burns several minutes of clock.
- **Emulator speed.** The game only sees frames, so OPTION has a new row, **EMU SPEED** (1.0x to 8.0x in steps of 0.1). The clock is stretched by that factor, so it always runs in the player's own seconds. It is saved with the game; old saves read 1.0x. To make room for an eighth row the separate "OPTION" title box is gone and the title sits on the top bar.

**Music at fast-forward (playtest round 1).** An emulator at 2.3x plays the music 2.3 times faster and about 14 semitones higher. With EMU SPEED set, the game plays the background music that much slower and lower, so the emulator's speed-up brings it back to the original. What to expect:

- Tempo is right to within 1 percent at 1.5x, 2.3x and 4.0x (measured on the song clock).
- Pitch is exact at low speeds. At about 2x and up the Game Boy style square and wave channels cannot go low enough, so their lowest notes play an octave up. The melody and sampled instruments are in tune; the bass can sound thinner.
- Sound effects, jingles (level up, item get, heal) and cries are not adjusted.
- If EMU SPEED is set but fast-forward is off, the music sounds slow and low. Set EMU SPEED back to 1.0x to play at normal speed.
- This assumes the emulator raises pitch when it fast-forwards (mGBA does by default). For one that keeps pitch, set `QUIZ_MUSIC_FIX_PITCH` to `FALSE` in `include/quiz/quiz_timer.h` to slow the music without lowering it.

Code: `src/quiz/music_speed.c`, called once a frame from `src/main.c`; the octave fold is in `MidiKeyToCgbFreq` in `src/m4a.c`.

**Real moves, quiz damage.**

- Pokémon keep the moves they learn. Nothing is replaced with Tackle, Scratch, Pound or Cut any more. (Moves already replaced on an old save stay replaced; new moves are learned normally.)
- A correct answer plays the move you picked, with its real name and animation, and the quiz sets the damage. The move's own effect, accuracy, type match-up and PP are ignored, so GROWL or ROAR can land the knockout.
- The foe's HP bar is the progress bar. One question: a knockout. Three questions: a third per correct answer. A capture quiz stops at 1 HP and then throws the ball. Since Step 3c a right answer can count for half, two or four questions: see "Hit strength and the GRADES screen".
- Two-turn moves (Fly, Dig, Dive, Bounce, Solar Beam, Razor Wind, Sky Attack, Skull Bash, Bide) play both halves back to back.
- Seven animations leave a sprite hidden or off screen because the real move ends the battle or swaps the sprite. They borrow another animation; the name on screen is still the real move: Roar (Growl), Whirlwind (Gust), Teleport (Confusion), Transform (Pound), Substitute (Tackle), Memento (Night Shade), Baton Pass (Swift).
- Every answer needs a move slot. A Pokémon with fewer than four moves gets the empty slots filled for the battle only, from its own level-up list (so a level 5 Pikachu shows Tail Whip and Thunder Wave early), then with plain fillers. The Pokémon itself is never changed.

Code: `src/quiz/quiz_timer.c` (clock), `QuizHooks_OverrideMoveScript` and friends in `src/quiz/quiz_hooks.c`, the `BattleScript_Quiz*` scripts at the end of `data/battle_scripts_1.s`, and `src/option_menu.c`. Tunables: `include/quiz/quiz_timer.h`.

## Hit strength and the GRADES screen (Step 3c)

Phil's ask (playtest round 4): a quick answer is a critical hit, a mastered topic is super effective, a weak topic is not very effective, and the start menu shows how he is doing.

**How hard a right answer hits (trainer battles only).**

| Answer | Message | Worth |
|---|---|---|
| Normal | none | 1 question off the foe's bar |
| Fast: locked in within the first quarter of that question's normal clock (about 30 seconds on the median question; the gym stretch does not count, EMU SPEED does) | "A critical hit!" | x2 |
| On a topic you have **mastered** | "It's super effective!" | x2 |
| On a topic you are **weak** on | "It's not very effective…" | x1/2 |

- They stack: fast and mastered is x4, fast and weak is x1.
- **Mastered** = at least 80% right over at least 5 answers on file for the topic. **Weak** = under 50% over at least 3. Anything else, and a topic with fewer than 3 answers, hits normally. The rating is taken before the current answer is added.
- The foe's bar moves in half questions. A not-very-effective answer on a one-question route trainer leaves that Pokémon at half and it asks another question. In a gym a weak topic simply takes more right answers. Extra damage past the knockout is not carried over to the next Pokémon.
- A Full Restore still wipes the progress on the current Pokémon.
- Wild battles and capture quizzes are unchanged (one right answer wins, no messages), but their answers still go on file.

**The record.** Every answer in every battle (wild, capture, trainer, time-outs as misses) is counted against the question's topic, the bank's `Broad_Category` + `Sub_Topic` pair: 37 topics in 5 categories today. Each topic stores right and total as a rolling record: once 20 answers are on file a quarter of the old record is dropped before the next one goes in, so the percentage follows roughly the last 20 answers and old mistakes fade. It is saved with the game (132 bytes at the end of SaveBlock1; older saves load fine and start empty). The record is keyed by topic id, so it is cleared when the bank's topic list changes (`QUIZ_TOPICS_VERSION`), which Step 4 will do once when the 201-U bank goes in.

**GRADES (START menu, between the trainer card and SAVE).**

- First page: percent right for all topics and for each category. The bottom lines show right-out-of-total and how many of the category's topics are mastered or weak.
- A opens a category: one row per topic with its percent, green when mastered and red when weak. The bottom lines spell the highlighted topic out: "18 right out of the last 20." and MASTERED, STEADY, WEAK or NEW with what it does in battle.
- Up/Down move and scroll, Left/Right flip between categories, B goes back, B or START leaves.
- The start menu now has eight rows, set 13 pixels apart instead of 15 so it keeps its old size and stays clear of the help bar.

Not built yet: the town-map view with a percent per section or route. It waits for Step 4, when topics line up with sections and routes.

Code: `src/quiz/quiz_stats.c` (record and ratings), `Quiz_RateHit` in `src/quiz/quiz.c`, `QuizTimer_WasAnswerFast` in `src/quiz/quiz_timer.c`, `src/quiz/grades_screen.c`, `src/start_menu.c`. Tunables: `include/quiz/quiz_stats.h` (80%, 5 answers, 50%, 3 answers, window of 20) and `QUIZ_CRIT_TIME_DIVISOR` in `include/quiz/quiz_timer.h`. Topic ids come from `tools/quiz/build_questions.py`.

## Gym challenge rules

A gym is **locked** from the moment you walk in until you earn its badge. The state is derived from the current map and the badge flag, so nothing extra is saved and a save made inside a gym stays locked on reload.

- **Door prompt.** Walking into the door of a gym you have not beaten shows the rules and asks "Start the challenge?". NO leaves you outside.
- **No leaving.** The exit mat does not warp. It says the doors are locked and asks "Keep going with the challenge?". YES (the default, so mashing A is safe) keeps you inside. NO offers a forfeit.
- **Forfeit.** Giving up at the door is a normal blackout: money loss, heal, back at the last Pokémon Center. It exists so a player can never be stuck inside (for example Celadon Gym without a Pokémon that knows Cut).
- **Losing** to the leader or any gym trainer is a normal blackout. Beaten gym trainers stay beaten, as in the original game.
- **No healing.** While locked in, the bag refuses medicine (Potions, status heals, Revives, vitamins), Ethers and Elixirs, Rare Candy and Sacred Ash, in the field and in battle. Held items that restore HP (Oran and Sitrus Berries, the confusion berries, Leftovers, Shell Bell) do nothing.
- **After the badge** the gym is an ordinary building again.
- Warps that stay inside the gym (Saffron's teleport pads) are never blocked.

Code: `src/quiz/gym_lock.c`, `data/scripts/quiz_gym.inc`, and the `QuizHooks_*` gym functions in `src/quiz/quiz_hooks.c`.

## Section map changes

Per the curriculum map (`16-CURRICULUM-MAP.md`):

- Pewter Museum 1F and 2F move from the Erika section to the **Brock** section (Flow of Funds hall).
- Sevii Islands 1 to 3 (One, Two and Three Island with their buildings, Kindle Road, Ember Spa, Treasure Beach, Mt. Ember, Cape Brink, Bond Bridge, Three Isle Port, Berry Forest, Dunsparce Tunnel) join the **Champion** section for the ACA lessons.

`section_config.c` is not read by the battle code yet (questions still come from the GH 101 per-species banks). Step 4 wires question pools to section and tier when the 201-U bank goes in.

## Known gaps and backlog

- Question content is still the GH 101 bank. Gym leaders draw from every bank until Step 4 adds gym scenario pools.
- The Elite Four keep the original rules for leaving and healing. Only the question counts changed.
- Field moves that heal (Softboiled, Milk Drink) are not blocked. Since Step 3b Pokémon keep their real moves, so this now matters for Chansey and Miltank.
- The very first rival battle and double battles use the same turn rules but were not retested in Step 3b. The first rival battle runs on the tutorial controller, which never shows the question at the command menu (it was already like that), so its clock never starts.
- The remaining time is only visible as the HP bar. Idea: show the seconds left.
- Idea (Phil): a town map that shows the percent right and the category for each section or route. Planned with Step 4.
- Idea: sort the GRADES topic list weakest first.
- Idea: adjust jingles and sound effects for fast-forward too.
- Idea: reset a gym's trainers after a blackout so every attempt is a full run.
- Idea: have the gym guide explain the rules in his own dialogue.
