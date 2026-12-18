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

**Wrong answers in multi-question fights** cost a quarter of your max HP (Step 3b; it was half) and you get a different question, but progress on the current Pokémon is kept (`QUIZ_WRONG_ANSWER_RESETS_PROGRESS` is `FALSE`). Before this step a wrong answer reset the count to zero. With no healing in gyms, HP is already the price, and scenario parts (a) to (e) should not restart from (a).

## Timed questions and real moves (Step 3b)

Battles are a race against the clock. The foe never attacks, uses items or switches: time is the opponent.

**The clock is your HP bar.**

- While a question is waiting for an answer, the active Pokémon loses HP in real time. Time spent in the bag or party screen counts. The clock stops the moment an answer is locked in and does not run while an explanation is on screen.
- A full bar lasts **105 seconds plus 1 second per 4 characters** of question and answer text, capped at 300. On the 885 questions in the ROM that is 180 seconds for the median question, about 130 for the shortest, and under 225 for nine out of ten.
- **Out of time:** "CHARMANDER ran out of time!", then it uses STRUGGLE and the recoil faints it. The next Pokémon gets a fresh clock on the same question.
- **Wrong answer:** "CHARMANDER is confused!", the confusion birds, "It hurt itself in its confusion!", and it loses a quarter of its max HP.
- **Inside a locked gym the clock runs 3 times slower** (a full bar lasts about 9 minutes). HP never comes back in a gym, so the whole team's HP is one time bank for every question in the building. At the normal rate Giovanni's gym (about 65 questions at the current counts) would allow 17 seconds a question with six healthy Pokémon; at 3x it allows about 50. Set `QUIZ_TIMER_GYM_MULTIPLIER` to 1 for the same clock everywhere. This multiplier was Claude's call.
- **Emulator speed.** The game only sees frames, so OPTION has a new row, **EMU SPEED** (1.0x to 8.0x in steps of 0.1). The clock is stretched by that factor, so it always runs in the player's own seconds. It is saved with the game; old saves read 1.0x. To make room for an eighth row the separate "OPTION" title box is gone and the title sits on the top bar.

**Real moves, quiz damage.**

- Pokémon keep the moves they learn. Nothing is replaced with Tackle, Scratch, Pound or Cut any more. (Moves already replaced on an old save stay replaced; new moves are learned normally.)
- A correct answer plays the move you picked, with its real name and animation, and the quiz sets the damage. The move's own effect, accuracy, type match-up and PP are ignored, so GROWL or ROAR can land the knockout.
- The foe's HP bar is the progress bar. One question: a knockout. Three questions: a third per correct answer. A capture quiz stops at 1 HP and then throws the ball.
- Two-turn moves (Fly, Dig, Dive, Bounce, Solar Beam, Razor Wind, Sky Attack, Skull Bash, Bide) play both halves back to back.
- Seven animations leave a sprite hidden or off screen because the real move ends the battle or swaps the sprite. They borrow another animation; the name on screen is still the real move: Roar (Growl), Whirlwind (Gust), Teleport (Confusion), Transform (Pound), Substitute (Tackle), Memento (Night Shade), Baton Pass (Swift).
- Every answer needs a move slot. A Pokémon with fewer than four moves gets the empty slots filled for the battle only, from its own level-up list (so a level 5 Pikachu shows Tail Whip and Thunder Wave early), then with plain fillers. The Pokémon itself is never changed.

Code: `src/quiz/quiz_timer.c` (clock), `QuizHooks_OverrideMoveScript` and friends in `src/quiz/quiz_hooks.c`, the `BattleScript_Quiz*` scripts at the end of `data/battle_scripts_1.s`, and `src/option_menu.c`. Tunables: `include/quiz/quiz_timer.h`.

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
- Idea: reset a gym's trainers after a blackout so every attempt is a full run.
- Idea: have the gym guide explain the rules in his own dialogue.
