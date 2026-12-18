# Phase 16, Step 3: Battle rules

What the battle rework changed in the game code (`pokefirered` submodule). The answer flow itself is unchanged: the question shows at the command menu, the four move slots are the four answers, and confirming a move locks the answer in (see `BATTLE_SPEC.md`).

## Questions per opposing Pokémon

| Fight | Questions | Notes |
|---|---|---|
| Wild | 1 | Unchanged: mastery count per species, then the capture quiz |
| Any trainer outside a gym or the League (routes, caves, Rockets, rival) | 1 | Wrong answer: the foe hits for half your max HP and the same question comes back |
| Gym trainer | 2 | |
| Gym leader | 3, and 5 on the last Pokémon | The 5 is sized for an exam-style scenario with parts (a) to (e) |
| Elite Four | 3 | |
| Champion | 3, and 5 on the last Pokémon | |
| Ghost Marowak | 5 | Unchanged special encounter |
| Wild legendary | 10 | Unchanged: a wrong answer makes it flee |

All of these are `#define`s at the top of `include/quiz/trainer_scaling.h`. The old bonuses for evolution stage and evolution-line length are gone.

**Wrong answers in multi-question fights** cost half your max HP and you get a different question, but progress on the current Pokémon is kept (`QUIZ_WRONG_ANSWER_RESETS_PROGRESS` is `FALSE`). Before this step a wrong answer reset the count to zero. With no healing in gyms, HP is already the price, and scenario parts (a) to (e) should not restart from (a).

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
- Field moves that heal (Softboiled, Milk Drink) are not blocked. Battles replace non-damaging moves, so they rarely survive on a team.
- Idea: reset a gym's trainers after a blackout so every attempt is a full run.
- Idea: have the gym guide explain the rules in his own dialogue.
