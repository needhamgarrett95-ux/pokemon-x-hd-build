# Pokemon X HD menus: build handoff

For Garrett's iPhone. The same HD menus as Alpha Sapphire and Ultra Sun, now for Pokemon X,
in the **Stars app**. This is separate from the Alpha Sapphire mod: both can be installed.

**State of 0.1.0:** built from Alpha Sapphire 0.3.1. Everything that touches the save was run
against Pokemon X's own code on a computer, with no errors. **It has never run on a phone.**

## Muse: build it

1. Make a **new private repo**, for example `pokemon-x-hd`. Don't put this in the Alpha Sapphire repo.
2. Put everything from this kit in it, including the hidden `.github` folder. Commit and push.
3. "Build Pokemon X HD menus" starts by itself in **Actions**. When it is green, download the
   artifact **PokemonX-HD**. Ignore `patched-source` and `plugin-only`.
4. Give Garrett the file `1-Stars/stars-x.starsmod`.

If "Install libctrpf and 3gxtool" fails, that package server was down: re-run the failed job.
For any other red step, send Opus the last 40 lines of that step.

Rules:
- No ROMs, saves, game code, keys or credentials in the repo, Actions or chat.
- Keep the repo private. No release or public post without Garrett's OK.
- Don't change the numbers in the patch. If they don't match the game, the menus just stay off.

## Garrett: put it on the phone

The mod is for the **cartridge version of Pokemon X, without a game update**. With an update
installed the menus stay off, and nothing else happens.

1. If you have an X save already, **copy it first** and keep the copy outside the app.
2. Add your own copy of Pokemon X to Stars and start it once without the mod, to see that it runs.
3. Save `stars-x.starsmod` to the Files app. In Stars: **Mods**, **+**, pick the file, turn it on.
4. Start the game.

**Saving in Lumiose City:** the first version of Pokemon X had a bug of its own: a save made on Lumiose
City's North or South Boulevard could not be loaded again. Nintendo fixed it in version 1.1. Your copy
is a later cartridge, so it may have the fix. To check, press **L + R** at the title screen: the version
number is in the lower right corner of the bottom screen. If it says 1.0, never save on those two
boulevards. Don't install the update instead: the menus need the game without one.

**Test 1: the start.** At the beginning only the bottom screen in the corner may show. If you can't
see what to touch, press **L + R** to make it bigger.

**Test 2: the X menu.** When the game gives you the menu, press **X**. Names, item pictures and the
Pokemon's pictures should look right. Open everything once. Then save with **Y**.

**STOP.** Close the game and open it again. Did the save load? Are the pictures and names right?
If not, send the log and wait.

**Test 3: one easy wild battle.** FIGHT, a move, then POKEMON, then the Bag.

**STOP.** Did each button do what it says? If not, press **L + R**: the game's own screen takes over for
that battle. Send the log.

**Test 4, once you have the PC:** move a Pokemon you don't mind losing, save, close, open again.
**STOP** if anybody is missing or there twice: go back to your copied save.

| Button | What it does |
|---|---|
| X | HD menu |
| Y in the menu | Save |
| PSS in the menu | shows the Player Search System until you press B |
| A in PC Boxes | pick up, put down. X is the summary, B puts it back |
| START in Pokemon, Bag or Pokedex | the game's own version of that screen |
| L + R | the game's bottom screen by hand: off, corner, large. In a battle: HD off or on |
| C-stick, then ZL | move the pointer on that bottom screen, then tap |

## What is HD and what isn't

The same as in Alpha Sapphire 0.3.1. HD: the X menu, Pokemon, Bag, PC Boxes, the Pokedex list, Options
with both looks, and in battle the buttons, moves, Mega Evolution, party, Bag and questions.
Still the game's own screen: targets in double battles, which move to forget, Trainer Card, Save,
shops, text boxes, the keyboard, the Town Map, clothes and hair, Pokemon-Amie, Super Training and
everything online. Triple and rotation battles show the moves in the game's own screen.

## Send back

- `stars-x.log` from the top of the emulator's SD folder. Good lines are `X menu hook: 0` and
  `gen6: names loaded`.
- A screenshot of the X menu, the Bag and a battle.
