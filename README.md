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


## Roadmap / progress log

Updated as test builds land. Public download is still the old build until the new one is phone-proven together.

### Public now
- **0.14.6 beta** Prism Gold theme, HD title/Continue/map/battle/text/PC/save, EV/IV. iPhone/iPad proven. PC/Mac experimental pack attached, untested.
- **0.2.1** Evening in Gold theme, Map button, HD menus/battle. iPhone/iPad only.

### In phone testing (Project Helix)
- **0.3.1** Prism Gold theme, EV/IV viewer, touch fixes. Phone-proven.
- **0.4.0-0.4.1** Field panel party HP + shortcuts. Dim overlay bug found and fixed.
- **0.5.0-0.5.1** HD text boxes/Yes-No. Double-drawn game box bug found and fixed.
- **0.6.0-0.6.1** Battle fixes. Phone green.
- **0.7.0-0.7.2** HD battle bars HP/EXP/status/stat changes, party balls. Flash/choppy HP bugs fixed.
- **0.8.0** Battle target picker, forget-move, Shift.
- **0.9.0** Pokemon Center PC menu, save screen.
- **0.10.0** HD Continue/save-select. Build-list bug found by Bart, fixed.
- **0.11.0-0.11.3** PC boxes/items/release, Hall of Fame. Test crash fixed. Phone green.
- **0.12.0** HD Fly map. Working, some bugs being fixed.
- **0.13.0** Project Helix name/title, install name `project-helix.starsmod`.
- **0.14.0-0.14.6 beta released** HD map, title splash replacing intro, startup performance fixes, Continue polish. Testing now.

### Next
- Trainer Card, keyboard/naming, shops.
- Remaining screens: PSS, contests, and anything still falling back to game screen.
- Windows/Mac/Android packs after asset path is confirmed and tested. Sorry again to PC players who tried the iOS file.
- Later: Throwback theme (OG X/Y UI style), easy Pokemon Y content merge (exclusives/encounters/Megas/items), follower Pokemon investigation.

### Known bugs / watching
- Fly map bugs in test builds.
- Startup performance after title splash, being tuned.
- PC/Mac/Android install not ready yet.

No dates promised. Each piece ships only after real phone proof.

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
