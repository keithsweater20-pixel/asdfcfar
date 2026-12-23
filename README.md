# TPLL Cage Builder (v0.3, untested in game)

## Build
Easiest: make a GitHub repo, upload everything in this folder (including .github),
open the Actions tab, wait for Build, download the artifact.
Or with the Geode CLI and SDK installed: `geode build`.

## Install
Put the .geode file in `<Geometry Dash folder>\geode\mods`, restart GD.

## Use
1. Set layers, b and free IDs in the mod's settings.
2. Make a blank platformer level, open the editor, pause, press **Cage**.
3. Playtest and click. The counter shows last-layer collisions.

## First test (layers 1, b 3)
The moving block should hit the wall on click 1, then after 2 more, then 4 more.
If it doesn't, note which part fails: click, movement distance, collision or teleport.

## Run button
Pick System, Size or sequence, and [n] in the mod settings, then press **Run**.
Each Click expands once. This is calculated by the mod, not by triggers in the level.

Sizes (PrSS, LPrSS, HPrSS, BMS): W, W*3, W^4, W^W, W^^5, E_0 (W = omega, E_0 = epsilon naught).
Ack, Reordered Ack and Encoded Cage take a typed sequence, e.g. 2,3.
BMS takes columns, e.g. (0,0)(1,1)(2,2). Two rows is Pair, three is Trio, so it also covers PMS sizes.

## v0.3
Added Trio, PMS and Sudden (SSS). Trio and PMS take columns, e.g. (0,0,0)(1,1,1).
Iterations: when the sequence empties, M becomes n and the start runs again (our reading of the guide).
Runs also show a short sequence as one number (the Basics encoding).
Sudden: if no shifted subsequence is bigger than the first, the first one's root is used (the guide doesn't say).
