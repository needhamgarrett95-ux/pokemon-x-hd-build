# Pokemon X HD menus: build handoff

For Garrett's iPhone. The same HD menus as Alpha Sapphire and Ultra Sun, now for Pokemon X,
in the **Stars app**. This is separate from the Alpha Sapphire mod: both can be installed.

**This is 0.11.1, a test build. Branch only: no release, nothing posted.** It holds everything of the build before it, Bart's fix to the file list (TitleStyled.cpp) included, and finishes the PC and the start screen. It is the build before it (0.13.0 / 0.11.0) with its test fixed: that test stopped with `std::bad_function_call` on other compilers; the plugin itself is the same.

New since 0.12.0 / 0.10.0:

- **Organize Items in HD:** pick up an item, give it to another Pokemon, in the boxes or the party.
- **Y in the Boxes:** move, take or give an item, release, and "Old box screen" for box names, wallpapers, search and the Battle Box.
- **The Hall of Fame at the PC in HD.**
- **The question whether to delete the save** (Up + B + X on the title) in HD.

**Bart:** push this kit to a new branch called `test-0.11.1`, not to main. It takes the place of the build before it.

All tests pass on a computer, every file compiles for the 3DS, and a new check makes sure that no file is missing from the plugin's list. **Not run on a phone yet.**

**Garrett's test, save copied first:**
1. PC, Organize Items: move an item from one Pokemon to another.
2. In the Boxes press Y: take an item, then give it back.
3. Y, Old box screen: the game's own opens; B brings you back to the PC.
4. Release only one you really don't want. Say No once first.
5. Save, restart: items and boxes are as you left them.

If something is missing or stuck: L + R brings the game's own screen. Then a screenshot, please, and `stars-x.log`.

## Muse: build it

**If you built 0.1.0 already:** use the same repo. Replace `stars-x.patch` with the one from this kit,
commit, push, and go on with step 3.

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

Coming from 0.1.0: pick the new `stars-x.starsmod` the same way. Don't delete the game or its save.

**Saving in Lumiose City.** Garrett's copy is almost certainly the first version of Pokemon X, which has a bug of
its own: a save made on Lumiose City's North or South Boulevard can hang while it loads. With 0.2.1 turned
on, a save made anywhere in Lumiose City starts the way walking into the place does, which is meant to
avoid it. **Until Test 5 has passed, only save inside a building there.** With the mod turned off the bug is
back. Don't install the game update instead: the menus need the game without one.

**Test 1: the start.** At the beginning only the bottom screen in the corner may show. If you can't
see what to touch, press **L + R** to make it bigger.

**Test 2: the X menu.** When the game gives you the menu, press **X**. Names, item pictures and the
Pokemon's pictures should look right. Open everything once. Then save with **Y**.

**STOP.** Close the game and open it again. Did the save load? Are the pictures and names right?
If not, send the log and wait.

**The new look:** X, **Options**, first line, **Battle/UI Style**: go on to **Prism Gold**. Open Pokemon, Bag
and the X menu once. If it shows empty spots or missing pictures, go back to Alola Edge, send a
screenshot and keep playing.

**Test 3: one easy wild battle.** FIGHT, a move, then POKEMON, then the Bag.

**STOP.** Did each button do what it says? If not, press **L + R**: the game's own screen takes over for
that battle. Send the log.

**Test 4, once you have the PC:** move a Pokemon you don't mind losing, save, close, open again.
**STOP** if anybody is missing or there twice: go back to your copied save.

**Test 5, the first time you are in Lumiose City:** save inside the Pokemon Center, close the game and
**copy that save first**. Then walk out on South Boulevard, save there, close the game and open it again.
You should stand where you saved, and be able to walk.
**STOP** if it hangs: go back to the copied save and send the log. The line to look for starts with
`save loaded: zone`.

| Button | What it does |
|---|---|
| X | HD menu |
| Y in the menu | Save |
| Map in the menu | the game's own Town Map, B closes it |
| A in PC Boxes | pick up, put down. X is the summary, B puts it back |
| START in Pokemon, Bag or Pokedex | the game's own version of that screen |
| L + R | the game's bottom screen (the PSS) by hand: off, corner, large. In a battle: HD off or on |
| C-stick, then ZL | move the pointer on that bottom screen, then tap |

## What is HD and what isn't

The same as in Alpha Sapphire 0.4.1. HD: the X menu, Pokemon, Bag, PC Boxes, the Pokedex list, Options
with all three looks, and in battle the buttons, moves, Mega Evolution, party, Bag and questions.
Still the game's own screen: targets in double battles, which move to forget, Trainer Card, Save,
shops, text boxes, the keyboard, the Town Map (opened from the HD menu), clothes and hair, Pokemon-Amie, Super Training and
everything online. Triple and rotation battles show the moves in the game's own screen.

## Send back

- `stars-x.log` from the top of the emulator's SD folder. Good lines are `X menu hook: 0`,
  `save start hook: 0` and `gen6: names loaded`.
- A screenshot of the X menu, the Bag and a battle.
