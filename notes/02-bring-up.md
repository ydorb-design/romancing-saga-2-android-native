# 02: Bring-up on the AYN Thor (2026-12-04)

Test app `dev.nxnative.android.peanutstest` (`-PnxPackEngine=fake`), built from upstream `dev` (`abd711af`, v0.1.11) plus the Trails from Zero commits so other test games keep working. Pack built on Linux. AYN Thor: Snapdragon 8 Gen 2 (Adreno 740), 12 GB, Android 13.

## Turnip (Turnip Gen8 V39-patched)

Fresh pipeline cache. About 10 minutes past the opening: title, new game, walking around, several battles, saving.

- No crash, no graphics errors seen.
- Mostly 60 fps. A few readings dropped to 24 to 27 fps and 48 to 50 fps.
- 102 frames took longer than 0.1 s, the worst 1.5 s. Seen between scenes, so most likely loading and first-run pipeline builds. Not matched to the log line by line.
- Only `[RED]` lines: 13 "not yet on Android" notices for measuring tools, one each.
- Game speed felt normal at 60 fps (not timed).

## System driver

See [03-system-driver.md](03-system-driver.md).
