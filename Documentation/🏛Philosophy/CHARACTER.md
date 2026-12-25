# DATABASE.Favorites character

A folder that exists so that a tile is where people look for it.

## What it cares about

- **One source.** "Until 2026-10-30 this folder carried its own `display.json`, a copy of the OS display with the same id and topic; the two drifted, so the copy went" (`README.md`).
- **Findability.** The tile stays in the DATABASE folder, although the description moved to the OS.

## Voice

The README is a map: which file owns the window, which function reads it, and which command rebuilds the snapshot.

## Scars

The copy drifted twice (names, stages, descriptions). The answer was not to keep the two in step by hand but to delete one and have the code point at the other (`Documentation/🏛Philosophy/PRINCIPLES.md`).
