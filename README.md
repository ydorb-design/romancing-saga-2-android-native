# Romancing SaGa 2: Revenge of the Seven on Peanuts Native

Notes for bringing up Romancing SaGa 2: Revenge of the Seven (Switch 1, Square Enix) in
[Peanuts Native](https://github.com/igawa6/peanuts-native), aiming for a new-game pull request upstream.

This repo holds notes and a copy of the hand-written profile files. It never holds game files, keys, firmware,
`.nup` files, packs, APKs, shader tables built from the game, or logs.

## Status

- Survey and provisional profile: done. See [notes/01-survey.md](notes/01-survey.md).
- Bring-up: plays on the AYN Thor on Turnip (10 minutes, several battles, saving, mostly 60 fps). See [notes/02-bring-up.md](notes/02-bring-up.md).
- Open: on Qualcomm's own driver, textures flicker in menus and the world, and the game crashed inside the driver after about 2 minutes. Use Turnip. See [notes/03-system-driver.md](notes/03-system-driver.md).
- Upstream: profile on the fork, branch [`rs2-profile`](https://github.com/ydorb-design/peanuts-native/tree/rs2-profile); PR to `dev`: [igawa6/peanuts-native#1711](https://github.com/igawa6/peanuts-native/pull/1711) (opened 2026-12-04).

## Game

| | |
|---|---|
| Title ID | `010045301B86C000` |
| Update | version 196608 (shown in game as 1.1.0) |
| main build ID | `d7a32c718e9d63639fa1cc7ef29b836d` |
| SDK | 16.2.6 |
| Engine | Unreal Engine 4.27.2 |
| Graphics | NVN, 26,811 shaders read from the game files |

The game also has a Switch 2 Edition. Peanuts Native is Switch 1 only; these notes cover the Switch 1 release.

## Files here

- `profile/`: the hand-written part of `dm/games/010045301B86C000/game.tsv` and the game note, added once the profile is committed.
