# Project Helix: Pokemon X in HD

Formerly Pokemon X HD.

## Credits

Built on **Stars Deluxe** by the OG team — **bigslayerrr, Goldn, HXW/Waysel07, Dowflamingow** and contributors: https://github.com/bigslayerrr/stars-deluxe

The HD menu system, assets and plugin framework are theirs (GPL-3.0). This is a fan port of their work to another game, shared with Goldn's blessing. All credit for the original work goes to them.

Pokemon is Nintendo/Game Freak/The Pokemon Company. Not affiliated. Bring your own legally dumped game — no game files included.


## ⚠️ iPhone / iPad only right now

**Sorry to everyone who tried this on PC, Mac or Android and it did not work. That is on us for not saying it clearly.**

Right now this only installs on **iPhone / iPad** in the Stars Emulator TestFlight app, using the `.starsmod` file. That file will not install on PC.

Windows / Mac / Android support is being worked on. This page will be updated when it is tested and ready.

## Download


Grab the `.starsmod` from Releases, import your own game dump in the Stars app, add the mod and enable it. Cart version only — do not install a game update.


## Roadmap

Current public release: **0.2.1** (Evening in Gold theme, Map button, HD menus and battle). Project Helix test builds are in phone testing.
A much bigger update is in phone testing now. It is not in the public download yet.

### Done, phone-proven in test builds
- Prism Gold theme on every HD screen
- EV/IV viewer in Summary (press X / tap)
- Field panel: party HP, Pokemon / Bag / Map shortcuts
- HD text boxes and Yes/No choices, no double-drawn game boxes
- HD battle bars: HP, names, levels, EXP, status, stat changes, party balls
- Battle target picker, forget-move screen, ability pop-ups
- HD Continue screen, save screen, Pokemon Center PC and boxes
- Hall of Fame screens

![What's new part 2](docs/screenshots/whats-new-part2.jpg)
*Test build previews with sample data, not phone screenshots.*

### Next
- HD map, Fly and field moves
- Trainer Card
- Keyboard / naming
- Shops

### Later
- Everything else that still falls back to the game screen (PSS, contests and similar), one screen at a time.

No dates promised. Each piece ships only after it is proven on a real phone.

## Screenshots

![Project Helix title](docs/screenshots/title-helix.jpg)

![X menu](docs/screenshots/x-menu.jpg)
![Party](docs/screenshots/party.jpg)
![Battle](docs/screenshots/battle.jpg)
![Battle moves](docs/screenshots/battle-moves.jpg)
![Bag](docs/screenshots/bag.jpg)
![PC Boxes](docs/screenshots/pc-boxes.jpg)
![Pokedex](docs/screenshots/pokedex.jpg)

---

A patch for [Stars Deluxe](https://github.com/bigslayerrr/stars-deluxe) (GPL-3.0) and the
GitHub build for it. Start with **MUSE-HANDOFF.md**.

| | |
|---|---|
| `stars-x.patch` | adds the Gen 6 builds to Stars Deluxe v0.2.4 (`0c5e45d`) |
| `.github/workflows/build-pokemon-x.yml` | builds Pokemon X's and packs it for the Stars app |

No game files are in here. Keep it that way: no ROMs, saves, game code or keys.
How the plugin works is in `plugin/docs/POKEMON-X.md` after the patch is applied.
