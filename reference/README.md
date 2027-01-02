# Reference games

One folder per game: the original snapshot (the reference the toolkit is verified against) and the built games: `<game>.nex` (plain) and `<game>_sprites.nex` (the
modified game), exactly as `python selftest.py` (in nexclash) rebuilds them. Game notes:
nexclash/games/<folder name>.md (one per game, same name as the folder). Never copy game assets into nexclash or contribution archives.

selftest.py copies each game's inputs from the `path` its record (nexclash docs/records/<game>.json)
names under reference/ and checks their MD5s: keep file names and folders as listed here. It expects
../specnext next to the nexclash clone (or NEXCLASH_REFERENCE=path/to/reference).

**Recordings (.rzx) are not added here any more** (owner, 2026-12-19: GitHub storage is limited). They stay on the
owner's machine in a local recordings folder with the same `<folder>/<file>` layout, which selftest reads through
`NEXCLASH_RECORDINGS`; nexclash's `tools/import_reference.py` puts them there. The recordings already tracked here
stay as they are. `.gitignore` ignores new `*.rzx` files, so a `git add` skips them.

## Inferno - `inferno/` (games/inferno.md; stage-2 capture kernel, sprites absent, hardware untested)

| File | MD5 | What |
|---|---|---|
| Inferno.tzx | 335eec35a526f2044455cb87e8c77206 | supplied tape (2026-11-05) |
| Inferno1.rzx | 4f19c037b054059f47e3301037a33f37 | supplied level-1 recording, 61,721 frames |
| Inferno2.rzx | 613c8d902dd3630765ba2a6730da7bdc | level 2, 51,574 frames |
| Inferno3.rzx | f977b434bfab4a4315ce8d63c3cc51fd | level 3, 58,280 frames |
| Inferno4.rzx | 3b7d0a3d0e516329870fbc1d2b19aa76 | level 4, 78,344 frames |
| Inferno5.rzx | ab1c293ecb3aa2cc58314675cb76cbff | level 5, 61,314 frames |
| Inferno6.rzx | f5b2b116314f71f740040e01fae1e763 | level 6, 74,500 frames |
| Inferno_intro.rzx | b1af564cc64a671699057c767956d136 | intro, 59,560 frames |
| Inferno_outro.rzx | 496f8c896b0ab14ffda452b6cef2a00d | outro, 4,366 frames |
| Inferno.z80 | 338a35ccf625f820c0cd6a2a4175aab2 | first embedded snapshot extracted from Inferno1.rzx |
| Inferno2.z80 | 4c3d6347214c3f9d50e3cde79a0f644d | embedded level-2 snapshot |
| Inferno3.z80 | 7baafd16f00f112555e5e919d83b01f7 | embedded level-3 snapshot |
| Inferno4.z80 | af608ef7d0d6ce30cfd6cf73fbb12d43 | embedded level-4 snapshot |
| Inferno5.z80 | 5a3b007befd9fd0ae71d34c72214e05a | embedded level-5 snapshot |
| Inferno6.z80 | d646ce027245f1a3dbafdac9d23c98dd | embedded level-6 snapshot |
| Inferno_intro.z80 | 65c1595868cf0c1beb909116b4a0a796 | embedded intro snapshot |
| Inferno_outro.z80 | 755fc524bd78c3d6c4a0a7f448b72bbb | embedded outro snapshot |
| Inferno.nex | 0a3bde4734c5b3f15ad0f2a55cc81e19 | plain level-1 conversion, tail 0x9A80, boot check PASS |
| recording_overview.png | fe8c6d56e42906810d57c6be8d26833b | original-frame overview: intro, six levels, ending |
| Inferno1_producer_census.json | f0e5de2fd03175b2f13e18a09387fbe0 | full level-1 address census; ten sites x13,869 |
| Inferno2_producer_census.json | 46261ceb27a13580bddf0ea50d67ec5b | full level-2 address census; eight sites x11,921 |

All eight supplied recordings are present (449,659 frames total). The duplicate TZX is identical.
All full raw replays PASS (`replay_checks.txt`). Survey folders (`initial_survey` for level 1,
`Inferno2_survey` through `Inferno6_survey`, `Inferno_intro_survey`, `Inferno_outro_survey`) retain
raw reports and highlighted previews: 2,001 analysis frames each, every sampled caller gate PASS.
The unproven default-tail NEX files for the six levels are not published. Use the corrected flat
`Inferno.nex`; the intro/ending survey NEX files have passing tail and boot checks. Hardware is
untested, and the plain level-1 NEX does not supply subsequent tape loads.
`Inferno*_original.png` and `_preview.txt` hold unhighlighted samples across each full recording;
`*_end.z80` captures each complete replay's end state, and `_inspect.txt` records snapshot facts.
`Inferno1_frame1000.z80` is the runtime producer-inspection state. No sprite engine is built yet.
Stage-1 [`inferno/design/README.md`](inferno/design/README.md) indexes the six-level original/A/B
comparison, point captures, manifest and 25-tick image-reconstruction checks (all zero mismatches).
The approved design preserves original gameplay memory and collision composition; continuous
loading, sprite hooks, timing and hardware checks remain outstanding. All visual choices were
approved 2026-11-05: option B solid interiors, no outlines, figures/effects/pickups included.

Stage-2 [`inferno/build/README.md`](inferno/build/README.md) holds the bank-loader/capture kernel,
TZX pulse tests, seven Na/Nb prefixes, six 2,000-frame capture checks and diagnostic boot evidence.
Stage 2 remains incomplete. The loader/capture diagnostic NEX files are NOT hardware candidates; no sprite
NEX, continuous-game proof, full verification or stamp is claimed. Checksums: build/manifest.json.

## Cauldron - `cauldron/` (games/cauldron.md; hardware: 43c1ca49 works, Dean 2026-10-27)

| File | MD5 | What |
|---|---|---|
| Cauldron_1985_Palace_Software_a.z80 | 00ee637a4f63ffe61fc3503de42d7822 | snapshot (supplied by Dean 2026-10-26) |
| cauldron.rzx | 6974898953de6e279369a77d796407ea | recording (RZX, supplied by Dean 2026-10-26) |
| Cauldron_1985_Palace_Software_a.nex | b5b211f1fc6103ec0d42711dcc29cd0d | plain conversion (of the RZX's embedded snapshot) |
| Cauldron_1985_Palace_Software_a_sprites.nex | 43c1ca492d7c1cc68541f02aaed9cb4c | modified game (sprites, outline, attribute shadow, colour map; no painting yet) |
| cauldron_PAINTING_SPRITES.png | e0c3eb695138463cd4e548aeae470511 | colour sheet to paint (+ _layout.json) |
| cauldron_REFERENCE_ALL_SPRITES.png | 4da4e7da836f278284d2d5d1805ca465 | every image (+ _layout.json; not read back) |

## Chuckie Egg - `chuckie_egg/` (games/chuckie_egg.md; hardware: untested)

| File | MD5 | What |
|---|---|---|
| Chuckie_Egg.rzx | 7697943d44c33dbef1c073332e36dfc0 | recording (RZX) |
| Chuckie_Egg.z80 | cddc0cfea8259d0c497b50fae0acd27e | snapshot |
| chuckie_egg.nex | ec0df71e70fae35836eaed521f300777 | plain conversion |
| chuckie_egg_sprites.nex | bfad6be1e7c8a2c797a6242d7f339e35 | modified game (sprites) |

## Smash TV - `smash_tv/` (games/smash_tv.md; hardware: untested)

| File | MD5 | What |
|---|---|---|
| Smash_TV.rzx | ed4ee1a08ce14101cb7b1246dcdaf040 | recording (RZX; Fuse autosave on: 8 autosave snapshots, stripped by `auto`; title, arenas 1-2, game over; N = not invulnerable) |
| Smash_TV.z80 | 3b89344c6d7e6433bf044bef1880a2f1 | snapshot (BASIC loader at the trainer prompt "DO YOU WANT TO BE INVULNERABLE ?") |
| smash_tv.nex | c72ea298486b14036ac1a87ac89c3f0e | plain conversion (the loader as it is) |
| smash_tv_sprites.nex | 03979d5438cf55410ecec8aac76f05ec | modified game = the record's build (every figure 4-bit sprites in its cell inks, see-through outline; pattern cache; prompt front end; supplied by Dean 2026-10-14) |
| smash_tv_sprites_outline_cell_paper.nex | 6227481f8f2514faa0d9648b6bc972e8 | variant, not the record's build (every figure as sprites in its cell inks, outline in the cell paper; prompt front end) |

## Midnight Resistance (128K) - `midnight_resistance/` (games/midnight_resistance.md; hardware: e8f0ece9 runs, Dean 2026-10-13; 670f9403 tests OK, Dean 2026-10-14)

| File | MD5 | What |
|---|---|---|
| Midnight_Resistance_1990_Ocean_128K.rzx | b75ecd5f60c3ec67fe463a0aa606f6a1 | recording (RZX; 8 autosave snapshots, stripped by `auto`; title, level 1 to the tank, game over) |
| Midnight_Resistance_1990_Ocean_128K.z80 | 67bf05d356d51b2b402d88c5f0cdfb21 | snapshot (title screen) |
| midnight_resistance.nex | 17239acaaf67b0f8011478053e17829d | plain conversion |
| Midnight_Resistance_1990_Ocean_128K_V2RZX.rzx | 3e0fa52ae2fbf9fbae62cebb70b83190 | second recording (Dean 2026-10-13; autosaves stripped by `auto`; more of level 1, the shop) |
| midnight_resistance_sprites.nex | 670f94034af175ed56df97f8cdb1ef29 | modified game (every figure a sprite, also flipped and in the shop, in Dean's painted colours; sprites hidden on every loop exit) |
| midnight_resistance_PAINTING_SPRITES.png | - | sheet to paint: every graphic once, drawn in the current colours; grey = paintable, the rest of a box background (`python -m nexclash.midres sheet RZX RZX --z80 Z80`; regenerated 2026-10-14 after the autosave fix, nexclash #36) |
| midnight_resistance_PAINTING_SPRITES_layout.json | - | its layout: reads the painted sheet back (`python -m nexclash.midres colours`) |
| mr_colours_painted.png | - | Dean's first painting (2026-10-14; old single-sheet layout) -> docs/profiles/midnight_resistance_colours.json in nexclash |
| midnight_resistance_REFERENCE_ALL_SPRITES.png | - | every figure whole, as the build colours it (not read back); grey only where paintable (2026-10-14) |

## Commando (128K) - `commando/` (games/commando.md; hardware: 5ab928e9 runs; 5c1081b7 flicker/logo/dots; 541e34e2 crashed (code at 0x3D00, probably the DivMMC automap); d601385e runs)

| File | MD5 | What |
|---|---|---|
| Commando_1985_Elite_Systems_t_128K.RZX | b3350a66a14db07add43c878eb872169 | recording (RZX; 8 autosave snapshots, stripped by `auto`) |
| Commando_1985_Elite_Systems_t_128K.z80 | c9af5668191462d77c5859900268c24b | snapshot (BASIC loader, trainer version) |
| commando.nex | a206f950c12f58a8e7f26b366f5a2480 | plain conversion (starts in the front end) |
| commando_sprites.nex | d601385ee4aeb7f3d7c0771bdc27df6b | modified game (solid sprites with yellow body, solid objects by the walk-box depth rule, scenery restore, pattern cache) |

## Everyone's a Wally - `everyones_a_wally/` (inputs of everyones_a_wally_updated; the first version's builds were removed 2026-12-27)

| File | MD5 | What |
|---|---|---|
| Everyone's A Wally.tzx | 538ad0852363e32bc75cfbc7debbf702 | tape image |
| wally.z80 | a9eeb555a327e5794b0ba19bc80dccf0 | snapshot |
| wallyrzx.rzx | 72c7d1f6c99407bc21d892d423e89964 | recording (RZX) |

## Everyone's a Wally, updated - `everyones_a_wally_updated/` (games/everyones_a_wally_updated.md; hardware: untested)

Inputs: the snapshot and recording of `everyones_a_wally/` (wally.z80, wallyrzx.rzx; the record's
input paths point there), not copied.

| File | MD5 | What |
|---|---|---|
| everyones_a_wally_updated.nex | 2e615b3e7ae995e6d6a6ed9e3f586d4d | plain conversion (= the frozen version's) |
| everyones_a_wally_updated_sprites.nex | 31c3ef131330d26238b01a69b35c647e | modified game: every figure on Layer 2, one colour each, black 4-neighbour outline, default colours (nothing painted yet) |
| everyones_a_wally_updated_PAINTING_SPRITES.png | - | sheet to paint: every graphic once with its outline ring, in the build's colours; grey = paintable (`python -m nexclash.wally2 sheet wallyrzx.rzx --z80 wally.z80`) |
| everyones_a_wally_updated_PAINTING_SPRITES_layout.json | - | its layout: reads the painted sheet back (`python -m nexclash.wally2 colours`, or `nexclash.py recolour`) |
| everyones_a_wally_updated_REFERENCE_ALL_SPRITES.png | - | every figure whole, as the build colours it (not read back) |
| everyones_a_wally_updated_preview.png | - | 8 shots, 2x: the original (left) and the build (clean ULA + the Layer 2 figures the model draws) |

## Rainbow Islands (128K) - `rainbow_islands/` (inputs of rainbow_z80n; the first version's builds were removed 2026-12-27)

Superseded by `rainbow_z80n/` (below), whose record names the inputs here.

| File | MD5 | What |
|---|---|---|
| rainbow.rzx | 55046d1893bba0a4faf314ecd3a9638b | recording (RZX) |
| rainbow.z80 | 4c98b980b1726af545fccc99665ef29b | snapshot |
| rainbownew.rzx | 47bb2b163a947724c343a2bc1b039458 | recording (RZX) |
| leebee/rainbowislands_LeeBee.rzx | 92bbaa0a24102b3e5169d5c6432e4928 | whole-game playthrough (195,356 frames, all islands): do NOT replay in full - use the bookmarks |
| leebee/leebee_rNN_islandI_roundR.rzx, leebee_ending.rzx | (leebee_bookmarks.json) | BOOKMARKS: one RZX per round, starting where the round variable 0x636F changes (rzx.cut) |
| sheets/rainbow_islands_{PLAYER,ISLAND1-7,COLLECTABLES}_PAINTING_SPRITES.png + _layout.json | - | colour sheets to paint (whole figures, today's colours, collectables per colour; layout = read-back map) |
| sheets/rainbow_islands_*_REFERENCE_ALL_SPRITES.png | - | every figure / colour as the build draws it (not read back) |

## Treasure Island Dizzy - `treasure_island_dizzy/` (games/treasure_island_dizzy.md; hardware: plain runs)

| File | MD5 | What |
|---|---|---|
| dizzy2.z80 | 9443f0cc4c32415849b0419750f1bff3 | snapshot (title screen) |
| dizzy2_game.z80 | 7578947fcc8dbc4ba822e2c565499d54 | snapshot (in game) |
| dizzy2newrzx | 4d708b014db515382005dc2632244408 | recording (RZX) |
| dizzy2rzx | 973fee73fc535e48eb6b64382537c80d | recording (RZX) |
| treasure_island_title.nex | 70890aba7d821fba8a41e63636eb58be | plain conversion, from the title snapshot dizzy2.z80 |
| treasure_island_title_sprites.nex | 85e054fe4bce8e4b3a8e336aac432f58 | modified game (sprites), from the title snapshot dizzy2.z80 |
| treasure_island_dizzy.nex | 4dae1a3a15b2158642a5d5b82de92ef7 | plain conversion, from the in-game snapshot |
| treasure_island_dizzy_sprites.nex | 8b4d0847d68fce3215bd43a0e116e682 | modified game (sprites), from the in-game snapshot |

## Dizzy: The Ultimate Cartoon Adventure - `dizzy_ultimate_cartoon_adventure/` (games/dizzy_ultimate_cartoon_adventure.md; hardware: untested)

| File | MD5 | What |
|---|---|---|
| Dizzy_The_Ultimate_Cartoon_Adventure_1987_Codemasters.z80 | 0659328fd54fd446e39d1740bafd02e7 | snapshot |
| dizzy1.nex | 7892b2e0f1f3f9f19165516db307cbe0 | plain conversion |
| dizzy1_sprites.nex | fb4cb1482b3e337374ca99c3ff58edad | modified game: every figure on Layer 2 (shadow screen), Dizzy = hardware sprites in front, solid (enclosed paper black), Dean's painted colours (docs/profiles/dizzy1_colours.json); HUD and room tiles on the ULA (2026-10-14, nexclash #35: draws exactly as 38e1a491, only never-drawn paper nibbles differ; replaces 38e1a491 / 83ea050d) |
| dizzy1rzx | 99d9c4c086d06a46ba7a781e5321dc3e | recording (RZX) |
| dizzy1_PAINTING_SPRITES.png | 002c2c81d5bfc86a6e23804559e723bd | sheet to paint: every graphic once, in the current (painted, outlined) colours, enclosed paper black; grey (100,100,100) on an opaque pixel = transparent; any colour on a paper pixel inside a figure's box = an outline (paint_clear, 2026-10-14) (`python -m nexclash.dizzy1 sheet dizzy1rzx --z80 SNAPSHOT -o dizzy1`) |
| dizzy1_PAINTING_SPRITES_layout.json | 0f2e2b4aa3b5c58558438a80c3d6db59 | its layout (paint_clear: lists paper pixels too; carries the current colour map: a repaint edits only changed pixels): reads the painted sheet back (`python -m nexclash.dizzy1 colours PAINTED.png --layout ...`); an older layout drops outlines |
| dizzy1_PAINTING_SPRITES_painted.png | 15770ebab5e8a89fbd7a1604354ce6f1 | Dean's outlined painting (2026-10-14, 2,471 outline pixels), read with the paint_clear layout -> dizzy1_sprites_painted.nex 79218527 (nexclash dizzy1-layer2 c915df7) |
| dizzy1_REFERENCE_ALL_SPRITES.png | d62dc2a5d1ed515189ab5abd5d58954e | every figure whole, as the build colours it with the outlined map (not read back) |
| dizzy1_preview.png | 06fc75bb4d22a2c247af37844e0784b2 | phase-A preview: original / planned build at RZX frames 264, 1584, 2640, 3168, 4752, 5544 |
| dizzy1_preview_painted.png | 5d72432af591dda3071fb09845af262e | original / build in the painted colours at RZX frames 400, 900, 4000 |

## Fantasy World Dizzy - `fantasy_world_dizzy/` (games/fantasy_world_dizzy.md; hardware: untested)

| File | MD5 | What |
|---|---|---|
| Dizzy III - Fantasy World Dizzy (1989)(Codemasters)[a].z80 | 876f474b3441c08ed8ff25bd43d616a3 | snapshot |
| dizzy3rzx | 8005fece5a6d6f8792417b592d6b8df1 | recording (RZX) |
| fantasy_world_dizzy.nex | cd620010e2f61af0002e76718945716f | plain conversion |
| fantasy_world_dizzy_sprites.nex | 9182f2f8b4b0dc55b59a69728568b403 | modified game (sprites) |

## Magicland Dizzy - `magicland_dizzy/` (games/magicland_dizzy.md; hardware: untested)

| File | MD5 | What |
|---|---|---|
| Dizzy IV - Magicland Dizzy (1989)(Codemasters).z80 | 53078ac60141cd808b609600b85f4094 | snapshot |
| dizzy4rzx | b4620286854e67b13fb5590476fa17af | recording (RZX) |
| magicland_dizzy.nex | 09eb18496cff334ea17bfc0b0c94585d | plain conversion |
| magicland_dizzy_sprites.nex | bf137d41d3cc08221bf6fdda153c9de2 | modified game (sprites) |

## Spellbound Dizzy (Dizzy V) - `spellbound_dizzy/` (games/spellbound_dizzy.md; hardware: untested)

| File | MD5 | What |
|---|---|---|
| Dizzy_V.z80 | 703c934aa64c1c1d37d5041dd28cf9c7 | snapshot |
| Dizzy_V_auto.rzx | 9768b55b1f115db9b5989ac7f12090ec | recording (RZX) |
| dizzy5_die.rzx | 8efc98d91bd901a9d2ab5009e9902234 | machine-played walk (toolkit recorder, 8,328 frames, seed 3) on Dizzy_V_die.z80: nine lives lost, a game over, a new game; not in the record |
| Dizzy_V_die.z80 | d3c510405989a270993fa51e4ad67e66 | dizzy5_die.rzx's snapshot: Dizzy_V.z80 with the death check poked (0xC847 JR Z -> JR) so Dizzy dies at once; not the game's own state |
| dizzy5.nex | c99189f3274a4803f0b25b0217206bdb | plain conversion |
| dizzy5_sprites.nex | 1f33c467e6aa55585cea79cfbb24bcfe | modified game (sprites) |

## Prince of the Yolkfolk (Dizzy 6) - `prince_of_the_yolkfolk/` (games/prince_of_the_yolkfolk.md; hardware: untested)

| File | MD5 | What |
|---|---|---|
| Dizzy6.nex | e02faca34df9504cc1f2f162e0ef791e | plain conversion |
| Dizzy6_sprites.nex | f491e1f6621559ccc4d36de3535ff5d0 | modified game (sprites, slot1; rebuilt by selftest 2026-10-13 = the record's MD5) |
| Dizzy6.z80 | dd6cd7a3af47a520a260376c6ad4b459 | snapshot |
| try1.rzx | 60f0d2157d7da48e3e1b038455ebd9e8 | recording (RZX) |
| try2.rzx | 2bb26be393be7a1117d820513d868667 | recording (RZX) |
| try3.rzx | 285581685fd15c3e096e85999984b245 | recording (RZX) |

## Crystal Kingdom Dizzy (128K, plain only) - `crystal_kingdom_dizzy/` (games/crystal_kingdom_dizzy.md; hardware: plain runs)

| File | MD5 | What |
|---|---|---|
| Dizzy VII - Crystal Kingdom Dizzy (1992)(Codemasters).z80 | 9297ffd60d7c845166827d78f92d1636 | snapshot (48K version) |
| dizzy7128k.z80 | 0cb1cb260b2f17305ef41c30af0e1f8f | snapshot (128K) |
| dizzy7_auto.rzx | 53fd13edbbf1d77b8436cbc289b0d051 | recording (RZX) |
| ck_w1.rzx | 8e2f9945de04c75dec2d0be427113d1f | machine-played walk 1 (toolkit recorder, about 9,000 frames) |
| ck_w2.rzx | 507ee7833a1aa0aaf70c270e33ef531d | machine-played walk 2 (about 9,000 frames) |
| ck_w3.rzx | 0600bcfcf237ef2f5eeab4d2b4385892 | machine-played walk 3 (about 9,000 frames) |
| ck_w4.rzx | 20626cc7601aa71e971b630c104b702c | machine-played walk 4 (about 9,000 frames) |
| ck_die.rzx | 58960499fd914a37837ee3f8a6e5573a | machine-played walk 5 (128K walk recorder, seed 4, 6,013 frames) on dizzy7128k_die.z80: five lives lost, a game over, a new game |
| dizzy7128k_die.z80 | 467e4ab3518480c6e1fb924cd411e5fc | ck_die.rzx's snapshot: dizzy7128k.z80 with the heart-loss branch poked (0xED89 JR Z -> JR) so a heart loss takes a life; not the game's own state |
| crystal_kingdom_dizzy.nex | 99975f65172dc86ecefbac07db2c0c00 | plain conversion (= `nexclash.py convert dizzy7128k.z80`, checked 2026-10-12; named as the record's output, was dizzy7.nex) |

## El Capitan Trueno - removed from main (games/el_capitan_trueno.md)
Dean removed the reference folder from main (2026-10-14 12:28). The contributor's files (snapshot,
recording, the four sprite builds, their project; private: the contributor asked that none of it be
published) remain on branch `contrib-el-capitan-trueno` (commit 309eabf), with this section's full
file list. Restore the folder from there to work on the game.

## Adding files
Upload into the game's folder (GitHub: open the folder, Add file -> Upload files). New game:
make a folder named like its nexclash/games/ file.

## Review material
Images an agent made for review (they show game graphics) go in docs/review/<game>/.

## Target Renegade (128K) - `target_renegade/` (games/target_renegade.md; hardware: untested)

| File | MD5 | What |
|---|---|---|
| Renegade_II_Target_Renegade_1988_Imagine_Software_128K.z80 | 1895877d638a4a5f37a9402bed18f59a | snapshot (128K BASIC loader at its last PAUSE 0, loading screen) |
| Renegade_II_Target_Renegade_1988_Imagine_Software_128K.rzx | 464d4eeaa005e2d16fb1d65737325285 | recording (RZX; Fuse, its own SZX at the game menu, 9 autosaves stripped by `auto`; level 1) |
| target_renegade.nex | a0be8dc03a1be8c6d67dc3e0229abc35 | plain conversion (loader run in the toolkit, loading-screen front end) |
| target_renegade_sprites.nex | e0b246e35d028c34170e1d1c52f00f5f | modified game (every figure a sprite: ink black, body grey) |
| target_renegade_PAINTING_SPRITES.png | - | sheet to paint (+ _layout.json): every graphic once, in the build's colours (`python -m nexclash.renegade sheet RZX`) |
| target_renegade_REFERENCE_ALL_SPRITES.png | - | every figure whole, in the build's colours (not read back) |
| target_renegade_PREVIEW.png | - | four RZX frames: original, ULA layer, ULA + sprites |
| target_renegade_entry.z80 / target_renegade_plain_test.nex | - / 23647948ff22fc10e26b589cf1b83193 | phase A: the loader's state after the entry code; a plain test without front end |

## Jetpac - `jetpac/` (games/jetpac.md; hardware: round 1 faults fixed, round 2 untested)

| File | MD5 | What |
|---|---|---|
| Jetpac_1983_Ultimate_Play_The_Game_a_16K.z80 | 5875d535442974a0de82737652854f1f | snapshot (BASIC loader state, game code at PC 29026; no recording - Dean, 2026-10-19) |
| jetpac.nex | feff51b7038606d21c03c260055481e4 | plain conversion |
| jetpac_sprites.nex | 3cf8fbd2762091244c7580ccfa79d82d | modified game (sprites; every figure, game colours; round 2: rocket sections, fuel pod, flames) |
| jetpac_PAINTING_SPRITES.png | 67302e7c259c3b011798d412ab6ad598 | colour sheet to paint (game default colours) |
| jetpac_PAINTING_SPRITES_layout.json | d4b1106e3593dea13d05f6fede084442 | its layout |
| jetpac_REFERENCE_ALL_SPRITES.png | df64f7b62826bd6022256c6f0f36a7f4 | every figure whole, game default colours |
| jetpac_preview.png | 31264b7a6145ea459016ed1d8085e752 | phase A preview frames (free run) |
| jetpac_v11_sprites.nex, jetpac_v11_enhanced.nex; jetpac_loading.scr, jetpac_enhanced_colours.json (enNextZX.rom: now in _common/); jetpac_v11_PAINTING_SPRITES_enhanced.png + _layout.json | bd4a51d1, 00cce39c; 68737f5c, 0f01efde, 8c34d957 | Jon Attree's Jet Pac .nxc v1.1, the record's opt-in rework (games/jetpac.md "Rework v1.1"): builds (auto --altrom-fill whole: jetpac_sprites.nex / jetpac_enhanced.nex) and its inputs: the tape's screen, the Spec256 Enhanced map (local only), NextZXOS's ROM for its verifier; its painted sheet |

## Lode Runner - `lode_runner/` (games/lode_runner.md; hardware: untested)

| File | MD5 | What |
|---|---|---|
| LODERUNN.TAP | bf13792fddf8545e6e96d7383c05a10d | tape image (48K, cracked version; Dean 2026-10-19) |
| LODERUNN.rzx | d491e25234e137d244121ba656f310c7 | recording (Fuse RZX; 8 autosave snapshots, stripped by `rzx strip`; key definition, level 1, two lives lost) |
| lode_runner.z80 | 47c265e30f51a9b7eb5c98db6cd994c5 | snapshot = the RZX's first SZX converted (identical RAM and registers; key definition screen) |
| Lode_Runner_-_128k.tzx | 0a3275c42d414200d1bb12a3c653873a | 128K version tape (sent first; not used: the recording is of the 48K TAP) |
| lode_runner.nex | cd0c1659c8569b2fa80da74962af90d2 | plain conversion (tail 0xA400; boot check OK) |
| lode_runner_sprites.nex | 85fe6afd593679bf59c787230ba0eaca | modified game (runner + guards = 4-bit sprites in the game's colours, scenery cells keep their colour, sprites hidden at the fade; hooks in RAM 0xA460; RZX + free run IDENTICAL) |
| lode_runner_PAINTING_SPRITES.png | - | sheet to paint: runner 15 + guard 15 frames, every graphic once (`python -m nexclash.loderunner sheet RZX --z80 Z80`) |
| lode_runner_PAINTING_SPRITES_layout.json | - | its layout: reads the painted sheet back (`python -m nexclash.loderunner colours`) |
| lode_runner_REFERENCE_ALL_SPRITES.png | - | every figure whole, as the build colours it (not read back) |
| lode_runner_REFERENCE_ALL_SPRITES_layout.json | - | its layout |
| lode_runner_preview.png | - | phase A preview: original / planned build at 8 frames |

## Match Day - `match_day/` (games/match_day.md; hardware: round 1 6188bacd - printer buffer / speed / fill fixed in round 2, untested)

| File | MD5 | What |
|---|---|---|
| Match_Day_1985_Ocean.rzx | 79427a4aa442948ff7d8f6f15e178512 | recording (RZX, Dean 2026-10-20: title, menu, walk-on, ~6 match minutes, a goal, a keeper dive) |
| Match_Day_spectrumcomputing.rzx | 04fd855b05d1849c117a91ee1199b9a3 | second recording (50403 frames, 1008 s; spectrumcomputing.co.uk entry 3067, supplied by Dean 2026-10-20; its own start snapshot, same code at every plotter / line writer) |
| Match_Day_1985_Ocean.z80 | d5ea19e487141ce922d0e96c02fd9054 | snapshot (48K, title/menu) |
| match_day.nex | 612761ec2772c5a7dcd27f939588d227 | plain conversion (printer buffer put back after NEXLOAD) |
| match_day_sprites.nex | f0aecd138d1668ff057318c2545f539d | modified game: players, ball, shadow as sprites (round 2; stamped verification of both recordings) |
| match_day_PAINTING_SPRITES.png | - | sheet to paint (+ _layout.json): fewest whole figures with every graphics byte, from both recordings; swatch 1 = strip colour, 2 = socks colour, 3-15 fixed; enclosed gaps shown in the pitch green (paintable) (`python -m nexclash.matchday sheet Z80 RZX RZX`) |
| match_day_REFERENCE_ALL_SPRITES.png | - | every figure drawn (+ _layout.json), not read back |
| match_day_PREVIEW.png | - | original / planned at RZX frames 2200, 3760, 5400, 6100 |
| match_day_PREVIEW_solid.png | - | same, players solid: enclosed gaps in the pitch green (Dean 2026-10-20) |
| (enNextZX.rom: now in _common/); match_day_v2.nex, match_day_v2_sprites.nex; match_day_v2_JNEXT_trophy.png | 8c34d957; 02fd1835, ec0706e9 | Jon Attree's opt-in rework (games/match_day.md "Rework (opt-in)": whole alt ROM image + start-up tail 0xBE00; `auto --altrom-fill whole`): NextZXOS's ROM for its verifier, the builds, and the JNext capture of the trophy screen (Dean's plain / sprites corrupted, the rework's clean) |
| match_day_PREVIEW_dive.png | - | keeper dive at frames 3746-3790: top original (torn), bottom planned (halves locked) |
| match_day_PAINTING_SPRITES_layout.json | b980c2698a44e2b1bee16ab8b654fd30 | the painting sheet's layout unpacked (same bytes as the .json.gz): record input, rework v23 (2.3) reads it with the painted sheet |
| match_day_PAINTING_SPRITES_painted.png | 2fd1f9d1eaac94f6aeb6868c95acfeec | the owner's painted players: record input, rework v23 (2.3 "Enhanced colours") |
| match_day_PITCH_painted.png | 03d6a0c0d31a87a3bf7c3dd971da8cd3 | the owner's painted pitch: record input, rework v23 (2.3 "Painted scenery") |
| match_day_CROWD_TILES_painted.png | 07cd14f54da069b33b4ba804ac55f139 | the owner's painted crowd tiles: record input, rework v23 (2.3 "Painted scenery") |
| match_day_loading.scr | b8a76141de4d8bebc46f1ec173de6b0f | the loading picture of 2.3's loading builds: record input, rework v23 |

## Cyclone - `cyclone/` (games/cyclone.md; sprite build verified in software; hardware: 25c1b1e0 loads, runs and plays for a few minutes, user 2026-10-21)

| File | MD5 | What |
|---|---|---|
| Cyclone_1985_Vortex_Software_a.z80 | c69e10137827958f8d39483cdf84f159 | snapshot as sent (saved MID TAPE LOAD, PC in ROM LD-BYTES: not used) |
| Cyclone_1985_Vortex_Software_a.rzx | d17bb2f7ca6aa8afbd1ed8caa7061dca | recording as sent (Fuse, 8 autosave snapshots; 4700 frames) |
| cyclone.z80 | 745cb8f59f865db5118e6dc98d09e385 | the RZX's first snapshot (SZX -> .z80; RAM and registers identical) |
| cyclone.rzx | 77010f7b6d806fbe44bf6c5dcfc7bec8 | the recording stripped (`rzx strip`: 8 autosaves dropped); take-off, land, sea, map screen |
| cyclone.nex | 390516396ca4d385c94b7f7bd2315d31 | plain conversion (tail 0x5D24, printer buffer put back: the main loop lives at 0x5B00; boot sim with NEXLOAD OK). Replaces 6071b59c (2026-10-21 morning), which lacked the printer-buffer fix and would not run on hardware |
| cyclone_sprites.nex | 25c1b1e070b07565fe4d1a38f69e3024 | modified game = the record's build (helicopter + aircraft as sprites with a white mask, shadows dithered; default colours) |
| cyclone_scc.rzx | 6fd92e589e12fb0b3152c5cb725fbd1b | whole-game recording (spectrumcomputing.co.uk entry 1206, sent by the user 2026-10-21): 179928 frames, starts at the menu, no autosaves; never replayed in full again - use bookmarks |
| cyclone_scc_aircraft_24500.rzx | c737e6252c1a7a8457263e151b2a4448 | bookmark of cyclone_scc.rzx (rzx.cut, 2000 frames; aircraft) |
| cyclone_scc_aircraft_167000.rzx | 6044da5a8458ad042f9e0cb55bc5e38d | bookmark of cyclone_scc.rzx (rzx.cut, 2000 frames; aircraft) |
| cyclone_PAINTING_SPRITES.png (+ _layout.json) | - | sheet to paint (`python -m nexclash.cyclone sheet cyclone.rzx cyclone_scc_aircraft_24500.rzx cyclone_scc_aircraft_167000.rzx --z80 cyclone.z80`), 84 figures; helicopter + aircraft with mask |
| cyclone_REFERENCE_ALL_SPRITES.png (+ _layout.json) | - | every figure drawing (102), not read back |
| cyclone_scc_crash_17800.rzx | 1e29775cc6df7f289dd2094169a410ba | bookmark of cyclone_scc.rzx (rzx.cut, 700 frames; a crash and the next life) |
| cyclone_scc_gameover_179500.rzx | 5f792e811ed695461f950e87b30bb567 | bookmark of cyclone_scc.rzx (rzx.cut, 428 frames; last crash, game over, back to the menu) |

## The Incredible Shrinking Fireman - `incredible_shrinking_fireman-add-OPUS/` (games/incredible_shrinking_fireman-add-OPUS.md; sprite build verified in software 2026-10-25; dc65565c and 400d0d11 ran on a real Next, round 2 fixed in 53f2665e)

The "-add-OPUS" suffix is this run's naming (Dean, 2026-10-25). The record stages the snapshot as
incredible_shrinking_fireman-add-OPUS.z80.

| File | MD5 | What |
|---|---|---|
| Incredible_Shrinking_Fireman_The_1986_Mastertronic.z80 | fc8e7535fc42afb60c12625b5fdfd064 | snapshot as sent (48K, in game code, IM 2 via ROM 0x39FF) |
| incrediblefireman.rzx | 8154d148d90b0f3cc94229bc143bac68 | Dean's recording (Fuse, 32492 frames, no autosaves): title, many rooms, option / carrying screens |
| incredible_shrinking_fireman-add-OPUS.nex | feb706fcdaa29f13844a7b4982dc21fa | plain conversion (tail 0x5D00, printer buffer put back; boot sim with NEXLOAD OK) |
| incredible_shrinking_fireman-add-OPUS_sprites.nex | 53f2665e76775f3c1b404aba74e93a7b | modified game = the record's build (fireman + room figures as 18 x 26 sprites with a black mask, shown from the plotter entry; diamonds; live inks; interrupts deferred while a plot runs). Replaces 400d0d11 (hardware round 2: room 5 corruption, ISR plot inside a main-code plot) and dc65565c (round 1: flicker, no mask) |
| incredible_shrinking_fireman-add-OPUS_three_windows.png | - | frames 604 (room 2) and 1028 (room 6): original / clash removed / clash removed + mask (simulated) |
| incredible_shrinking_fireman-add-OPUS_PAINTING_SPRITES.png (+ _layout.json) | - | sheet to paint (`python -m nexclash.incredible_shrinking_fireman_add_opus sheet incrediblefireman.rzx --z80 Incredible_Shrinking_Fireman_The_1986_Mastertronic.z80 -o incredible_shrinking_fireman-add-OPUS`), 86 figures |
| incredible_shrinking_fireman-add-OPUS_REFERENCE_ALL_SPRITES.png (+ _layout.json) | - | every figure drawing (103, incl. 21 never drawn in the RZX), not read back |
| incredible_shrinking_fireman-add-OPUS_phaseA_preview.png / _phaseA_callers.png | - | phase A: original / planned frames, the plotter's callers |
| run_cspect_incredible_shrinking_fireman-add-OPUS.bat | - | double-click: runs the sprite build in CSpect (-zxnext -nextrom); drag another .nex onto it to run that |

## Hardware test: Z80N instructions - `hwtests/z80ntest/` (not a game; nexclash tools/hwtests/README.md "z80ntest")

The test .nex and the photos of its runs: every Z80N instruction's result, flags and T-states on a
real Next against nexclash/z80n.py. Results and what they settled: nexclash tools/hwtests/README.md
(board results, CSpect) and the nexclash/z80n.py docstring. Rebuild: `python tools/hwtests/build.py
z80ntest` in nexclash (same MD5 from nexclash #60).

| File | MD5 | What |
|---|---|---|
| z80ntest.nex | 28528e1035cf193227e4d6402f6b6e43 | z80ntest v2 (nexclash 4a2b4a9 / main after #60) |
| board_v1_func.webp | 5cc8f6a69ebecdecfee9353cc0dfc8bb | v1 on the board, core 3.02.00: FUNC page (LDWSF yellow -> LDWS fix; LDPIRX red) |
| board_v1_time.webp | 3fb234c4806ac9a1743e0589e6645b54 | v1 on the board: TIME page, all green (LDWS 13.9) |
| board_v2_func.webp | f26ba903d9dfc6528131f9a433e08138 | v2 on the board, core 3.02.00: all green but LDPIRX (fixed in core 3.02.02) |
| board_v2_time.webp | 03e5aecc8ce7eb6e31f3f1ee099d1634 | v2 on the board: TIME page, all green |
| cspect_3.3.1.0_func.webp | 5bb14fadf402f396d729ffd1916c68f7 | v2 in CSpect 3.3.1.0 (reports core 4.00.00): ADD rr,A, LDIX-family, LDWS, JP (C) flags differ from the board |
| cspect_3.3.1.0_time.webp | fb8264ded709082503e412f5328ae4ad | v2 in CSpect: PUSH nn 19.0 T (board 23) |

## Rainbow Islands, Z80N version - `rainbow_z80n/` (games/rainbow_z80n.md; the version going forward; hardware: 69369c89 untested, bda21ab6 works but slows down)

Inputs are the deprecated version's files in `rainbow_islands/` (rainbow.z80, rainbow.rzx, rainbownew.rzx, leebee/),
not copied: the record's paths point there. Built by `selftest.py --game rainbow_z80n --verify --stamp`
(2026-10-31, both RZX IDENTICAL; all 28 LeeBee rounds verified as well). The previous build (bda21ab6 /
diagnostic bb2058c8, 2026-10-22) is in this repo's history.

| File | MD5 | What |
|---|---|---|
| rainbow_z80n.nex | 7ac543fb51c7a3c4137778eeb3cdc175 | plain conversion |
| rainbow_z80n_sprites.nex | 69369c89035d39eac8e4211c2686503c | modified game: bda21ab6 (cf017271 + Z80N hooks + raster pair read) + overrun recovery (interrupts a long game frame misses are credited to the frame limiter) |
| rainbow_z80n_sprites_diag.nex | 24e547de8e2e28982fe155611068f039 | the same + diagnostic border (blue = commit deferred, red = tile built, yellow = overrun) |

## Hardware test: technique costs - `hwtests/nextbench/` (not a game; nexclash tools/hwtests/README.md "nextbench")

The benchmark .nex files and the photos of their board runs. Tables and conclusions: nexclash
docs/TECHNIQUES.md 1.0 (v1) and 1.0b (v2).

| File | MD5 | What |
|---|---|---|
| nextbench.nex | c78bde9c5a6a3a88cb91be72edcfbfbd | nextbench v1 (nexclash 0b51cc9) |
| board_v1_p1.webp | 2fd5d98d921a504e6d035373ac0351b0 | board, core 3.02.00: copies, fills, pattern uploads (DMA "!" at 3.5 MHz: wrong copies) |
| board_v1_p2.webp | 1451b57c68f599948d5b39adfa60fe00 | board: attributes, registers, paging, cells, scroll, palette, copper |
| nextbench_v2.nex | e3a065b49b6853f043279628b1344b28 | nextbench v2 (88 rows: sizes, DMA reuse, copper; nexclash 5b86b0f) |
| board_v2_p1.webp | 294813e742b39830f9535415d848bc00 | v2 on the board, core 3.02.00: copies LDIR / LDI / stack / DMA 1-256 |
| board_v2_p2.webp | e587788d3e0b87e871f211f08aa54e3e | DMA 1K-2K, rtg / rrun / burst, LDIRX, fills, OTIR uploads |
| board_v2_p3.webp | b45117bbb42548335cf6e239a72c1fe4 | uploads OUTI / DMA, attributes, hides, registers |
| board_v2_p4.webp | e42607a25880053a5c1827e800b0fb01 | paging, cells, flips, scroll, palette, copper load |
| board_v2_p5.webp | fdd65f7784d72bf46f9e5da417cfccda | LDIR with the copper running; CP WAIT 122 / 120, CP APART 0, CP SHARE 255 |
| nextbench_v3.nex | a188e0d560a28c59656646b05fc0bca5 | nextbench v3 (v2's 88 rows x 5 runs, "~" = varies between runs, variation page; line read fixed; nexclash 625df06); board run 2026-10-22: no value varied between the 5 runs |
| board_v3_p1.webp | a91824a514bf87edf398e609c51c2eeb | v3 on the board, core 3.02.00 (5 runs, means): copies LDIR / LDI / stack / DMA 1-256 |
| board_v3_p2.webp | b875fb660e94ef4d9b5d6dabb50f5ea7 | DMA 1K-2K, rtg / rrun / burst, LDIRX, fills, OTIR uploads |
| board_v3_p3.webp | 7fad1e7e571d1efb28d6c79df154a3ee | uploads OUTI / DMA, attributes, hides, registers |
| board_v3_p4.webp | 05a30e2b70aab960f396c73f189123b6 | paging, cells, flips, scroll, palette, copper load |
| board_v3_p5.webp | c2cdf6f12a11f05d730b05f51f3d48df | LDIR with the copper running; CP WAIT 120 / 120, CP APART 0, CP SHARE 255 (variation page 6: none, not photographed) |

## Nemesis the Warlock - `nemesis_the_warlock/` (games/nemesis_the_warlock.md; full verification PASSED 2026-11-03, hardware untested)
- nemesis_the_warlock.z80 - the snapshot embedded in the RZX (SPIN 0.6; no separate .z80 from the user)
- nemesis_the_warlock.rzx - 134,980 frames, no autosaves
- nemesis_the_warlock.nex (f1497589), nemesis_the_warlock_sprites.nex (36c8a2e8)
- nemesis_the_warlock_survey/ - stage 0 survey + design preview
## Rambo - `rambo/` (games/rambo.md; .nxc v1.0, hardware untested): rambo.z80 3eb7a65e (archive snapshot); play1.rzx 6b7160ce, north1.rzx bb38c96d, mix2.rzx ed370e68 (script recordings, verify), long1.rzx, heli.rzx (extra, hand-made heli state); rambo_loading.scr f045fa38 (the [a][a].tap screen block, a build input); rambo.nex 434a8477, rambo_sprites.nex 9ebfe9c8, rambo_enhanced.nex c2395f02; colour sheets + layouts
## Ikari Warriors - `ikari_warriors/` (games/ikari_warriors.md; .nxc v1.0, hardware untested): ikari_warriors.z80 54ad66af (archive snapshot); ik_play1, ik_cheat1, ik_bot2_1, ik_2p, ik_2pw, ik_att, ik_gameover, ik_tank .rzx (scripted, MD5s in the record); ikari_warriors.nex 2d56c304, ikari_warriors_sprites.nex e740ae71, ikari_warriors_enhanced.nex 22be808b; colour sheets + layouts
## Renegade (128K) - `renegade/` (games/renegade.md; .nxc v1.0, hardware untested): start.z80 1a931038 (the archive run on to 31814, the record's renegade.z80), renegade128.z80 9432bbad (archive file), renegade128.pok; nocheat, levels, nodeath1, run2 .rzx (bot, MD5s in the record); renegade_enhanced_colours.json 1cdd863a (Enhanced map from the MVV Spec256 conversion, local only, a build input); renegade.nex 62a06036, renegade_sprites.nex a670c5b1, renegade_enhanced.nex 82b45f46
## Nightshade - `nightshade/` (games/nightshade.md; the record builds the approved b8c3754c design; a later v1.0 with faster hooks and a hand-painted Enhanced set is published in jattree/nxc (3f5b2e37), not yet in NexClash; hardware untested): nightshade.z80 7b4e8280 (archive [a][a].z80); a1.rzx bff8d8a4, a2.rzx 564cd4d4 (script recordings from this file), rec1.rzx 1917b7f9, rec2.rzx 4a8df473 (earlier derived menu state); nightshade.tap f2ce6ca7 (archive [a][a].tap: its loading screen 758792b8 is a build input); nightshade.nex e4d954de, nightshade_sprites.nex 1cf6b276, nightshade_enhanced.nex 37f97001
## Knight Tyme (128K) - `knight_tyme/` (games/knight_tyme.md; .nxc v1.1, hardware untested): knight_tyme.z80 8e720b5c (archive (128K)[Magic Knight 3].z80); kt_t1.rzx 71bd4d94, kt_rooms.rzx c3260315, kt_over.rzx 8484e466, kt_cmds.rzx e6477aaa (script recordings, Sinclair's 48K ROM as ROM 1); knight_tyme.tzx 659d95c3 (archive (128K)[Magic Knight 3].tzx: its loading screen 82f0e3df is a build input); knight_tyme.nex 0f91cab9, knight_tyme_sprites.nex 645401e4
## Three Weeks in Paradise (128K) - `three_weeks/` (games/three_weeks.md; .nxc v1.0, hardware untested): three_weeks_128.z80 72bcb108 (the archive file stepped to USR 0x6C00, the record's snapshot), Three Weeks in Paradise (1986)(Mikro-Gen)(128K).z80 bf0eff84 (archive file); t128_tour, t128_gameover, t128_pend, t128_r6/r8-r12/r18-r21/r23/r24/r31 .rzx (16, script recordings, verify); three_weeks_128.nex 1a6f1bbe, three_weeks_128_sprites.nex 90eeeb14, three_weeks_128_enhanced.nex e6e6f6b0; three_weeks_128.pok
## Starquake - `starquake/` (games/starquake.md; .nxc v1.0, hardware untested): starquake.z80 b94691b0 (archive snapshot); t1, b1-b3, m1-m5 .rzx (script recordings, verify); starquake_loading.scr f95de364 (tape loading screen, a build input); starquake.nex f447d9b3, starquake_sprites.nex 4efee172, starquake_sprites_loading.nex 2e2f107e (the published build); starquake.pok
## Lunar Jetman - `lunar_jetman/` (games/lunar_jetman.md; .nxc v1.0, hardware untested): lunar_jetman.z80 426084d3 (the archive file at its decrypter, the record's snapshot), lunar_jetman_s0.z80 94791e32 (stepped start at 0x8000), Lunar Jetman (1983)(Ultimate Play The Game).z80 4fd3f151 (archive file); p1-p3 .rzx (verify); lunar_jetman.scr (tape screen), Jetpac.256 (Spec256 Jetpac, Enhanced suit: not in this repo, as .256 files are not published here; only the Enhanced build needs it); lunar_jetman.nex 3e5ca390, _sprites e33f68c4, _sprites_loading 46348868, _enhanced dfeb2cf9, _enhanced_loading 62f7e914; lunar_jetman_clean.pok
## Robin of the Wood (128K) - `robin_of_the_wood/` (games/robin_of_the_wood.md; .nxc e0c97d69 owner's build, not published; hardware untested): robin_of_the_wood.z80 d2fa7f2e (archive file, also under its archive name); journey, lifecycle, bishop_coverage .rzx (verify); robin_of_the_wood.scr 5535904d (tape block 4); robin_of_the_wood.nex d6e8b01e, _sprites_raw 7cedff6b, _sprites 1d07361f, _enhanced_raw 425259de, _enhanced 8cb14933
## Spellbound (128K, Magic Knight 2) - `spellbound_magic_knight/` (games/spellbound_magic_knight.md; .nxc v1.1, hardware untested): spellbound_magic_knight.z80 3bca7e72 (the build input: the archive file stepped from PAUSE 0 to 0x6803, the pilot's rzx/s0.z80); Spellbound (1985)(Mastertronic Added Dimension)(128K)[Magic Knight 2].z80 929d9e7f (archive file, the .nxc's game file); t1, t2, t3, t4, t_over, t_walk, t_rooms, t_chars, t_balls .rzx (script recordings, MD5s in the record); spellbound_magic_knight.nex 656c71c4, spellbound_magic_knight_sprites.nex 379e61b0, spellbound_magic_knight_enhanced.nex 3a824f3a
## Atic Atac - `atic_atac/` (games/atic_atac.md; Dean's build 59493b75 and Jon Attree's .nxc v1.3 rework, hardware untested): Atic_Atac_1983_Ultimate_Play_The_Game_a.z80 06b11e63 (the record's snapshot; the archive file "Atic Atac (1983)(Ultimate Play The Game)[a8][a8].z80"); walk1 7775e035, walk2 9915aed9, t c289ea58 .rzx (bot recordings, the rework's verify; Dean's AticAtac.rzx 3e3845a6 is not here: record "missing"); atic_atac_loading.scr ae29b447 (tape screen), atic_atac_enhanced_colours.json cce668d1 (Enhanced set read back from the published build; from the MVV package's .256, local only); atic_atac.nex e710fa87, atic_atac_sprites.nex 59493b75 (Dean's); atic_atac_v13_sprites b87774a2, _enhanced 47f0e72c, _sprites_qaop 19318e4f, _enhanced_qaop 1f58e936 (the rework, NEXCLASH_REWORK=atic_atac_v13 = nxc.py --bare)
## Rainbow Islands sky fix - `rainbow_z80n/` + `rainbow_islands/` (games/rainbow_z80n.md "Rework (opt-in)"; Jon Attree's .nxc v1.0, hardware untested): rainbow_islands/rainbow_z80n_loading.scr d91477c3 (tape screen, the stub in bank 32); rainbow_z80n/rainbow_z80n_sky_sprites.nex d7b2345c (= nxc.py --bare), _sky_sprites_diag.nex 305a6ed7 (NEXCLASH_REWORK=rainbow_z80n_sky); its verify uses Dean's two recordings and 13 of the leebee/ round cuts

## Castle Master (48K, Freescape) - `castle_master/` (games/castle_master.md; Layer 2 colour build M3e, .nxc v1.1, on hardware 2026-11-22)

Owner's Castlemaster1.tap 25850b04 (the .nxc's game file) and castle.rzx f426221d (5,233 screen updates); castle_master.z80 887a3b52
extracted from the recording (the build input). castle_master_loading.scr b6c2a126 = the tape's screen (offset 513).
castle_master_m3d_08.nex c16644fc (colour) and castle_master_m3d_08_original.nex e281eb67 (col_on = 0: the original's two
colours, smooth views kept): not a sprite build and not made by selftest.py; no record in nexclash yet.
`nxc/`: the patch a175b6bb and its .nfo (rebuilds c16644fc; build_screen=513 needs the loader of jattree/nxc PR 9),
cm_cheats.pok, cm_nxc_make.sh. `build/`: the sources of that build as they stood (cm12*.asm, m2_build.py, m2_lib.py, the
models, simulator and gates m0_* to m3_*, timing_map.md); they expect to run from C:/1NEXT/castle_master_work with the
files above beside them, and their binary state caches (m0_states.bin and others) are not here: the scripts rebuild them.
Hardware (owner's Next): loads from the patch with the loading screen from ENTER, played, colours on and off; the two
trainers are not played.

## R-Type (128K) - `r_type/` (games/r_type.md; feasibility in progress)

Owner's Rtype.tap 2d1e17ef, Rtype.rzx fb4a142a (90,102 frames); Rtype.z80 5a2179b4
extracted from its first snapshot. Plain Rtype.nex 657362a1: boot/R/RAM/ROM checks pass with
and without NEXLOAD, tail proven over the full recording; owner reports JNext and real hardware PASS
(2026-11-10). No sprite build yet.
`intake/` holds bounded survey, full caller/access evidence, original previews, plain builder,
sampled copier-removal experiment and independent capacity review.

## Experimental Rainbow sky DMA v0.1

Separate downloadable game builds, hashes, source PR and hardware handoff: [validation notes](../docs/rainbow_dma_v01_validation.md). Pinned files above are unchanged. The [complete bundle and separate NXC patch](rainbow_z80n/experimental_dma_v01/README.md) are now hosted here at the owner's request.


## Elite - `elite/` (games/elite.md; stage 0 intake only, no engine yet)

| File | MD5 | What |
|---|---|---|
| Elite.tap | 0d9d78ee2f8d05edaa1e2dc9e82fa2a7 | tape as sent (Russian 128K hack of Elite; not loaded or checked yet) |
| DockingElite.rzx | 1d0381333261f05b4a07bbb5c0a2562a | recording by SARD: manual dock at Lave (7501 frames; ends docked, 7186.3 Cr) |
| PoliceAnarchyElite.rzx | a0f0596e0f2ff29c2347369e0f85eb82 | Lave police fight, then anarchy system Reidquat (68635 frames; ends at Riedquat, 7342.8 Cr) |
| HavocElite.rzx | 95803475a6489c346c71104c8b1c125c | piracy at Zaonce, sun-skim, Tionisla (54517 frames; ends docked at Tionisla, 7252.3 Cr) |
| WitchElite.rzx | bc7b406d0a9b5da12a33097ca573f6ee | witchspace, Thargoids (53371 frames; starts in flight, ends on inventory with Alien Items; checked by replay, 2026-11-22) |
| ReidquatElite.rzx | 2be185834d6fa8988b9645e0dcd94ffe | warzone Reidquat (41969 frames; Lave to Riedquat, ends at Riedquat 7483.2 Cr) |
| DockingElite.z80 | 800d9e11bfd7d01d1478abfe3a7b2406 | first snapshot of DockingElite.rzx (`nexclash.py rzx extract`) |
| PoliceAnarchyElite.z80 | e4850ea099c97e19e27cb310c2cd9c4c | same, PoliceAnarchyElite.rzx |
| HavocElite.z80 | a00f6c47bcaf89364a593d924d939d26 | same, HavocElite.rzx |
| WitchElite.z80 | 5fe4ae2cc13c5b8de7aecac075683b80 | same, WitchElite.rzx (PC 0xAB64, others PC 0xFEFE) |
| ReidquatElite.z80 | c0eefc54f52bd9a7c4c580cafdbc7302 | same, ReidquatElite.rzx |
| eliteRZX.txt | 9ea3c0773628599f7f5153588df98530 | the author's notes on the recordings |
## Green Beret - `green_beret/` (games/green_beret.md; 1.3, verified on 4 recordings for both colour choices)

| File | MD5 | What |
|---|---|---|
| green_beret.z80 | c1a76349d08289810323bae0e62a9102 | the original snapshot (TOSEC Green Beret (1986)(Imagine)[a2][a2].z80) |
| gb_nocheat.rzx | 611ba6de6e0153c602c902b6364e4939 | recording, no cheats, 16,778 frames |
| gb_cheat.rzx | 0bcc05b3d80db4bceadc34612b213f59 | recording with cheats, three stage intros, 26,018 frames |
| gb_weap.rzx | 1c17398d4693cd650925a084aa085215 | recording, the weapons, 12,012 frames |
| gb_stage4.rzx | 215f89d38964f24b0d34881ad1b6469d | recording, stage 4, 30,002 frames |
| green_beret-loading.scr | 3338d3e48b286e44d151d0bbee1b9391 | the tape's loading screen as its loader leaves it (TOSEC Imagine tzx); the start screen and the _loading builds |
| green_beret.nex | 283484a93a6eda05a4ecc5c7a9d1447b | plain conversion |
| green_beret_sprites.nex | f9ee0661576e11216db9598d3d591bf4 | sprites, Spectrum colours with the dark grey ring |
| green_beret_sprites_loading.nex | 3bc3373216912fff9f31b76aaf187167 | the same with the loading screen (the published 1.3 default) |
| green_beret_enhanced.nex | efb07e67b9148eb57f6e6289e037b5e2 | Enhanced: Jon's painting on per-group palettes, black lines, coloured stage intros |
| green_beret_enhanced_loading.nex | 75b25faf2d651d2177f7effd21496354 | the same with the loading screen (the published 1.3 Enhanced) |

## The Great Escape - `great_escape/` (games/great_escape.md; 1.1 with the cooler fix, verified on 4 recordings)

| File | MD5 | What |
|---|---|---|
| great_escape.z80 | ff5eae3b61188cb5095a6177c3c34a06 | the original snapshot |
| recordings/great_escape_play1.rzx | a620b9acd1a3cb40e99d1b934a831712 | play recording |
| recordings/great_escape_play2.rzx | 671be60eff313f3bd5c2749ddea66ca0 | play recording |
| recordings/great_escape_restart.rzx | 616fb43369de50f27a1eb8dbf55a4afd | recording through a restart |
| recordings/great_escape_result.rzx | 23055077eb67b146c63c380791e891e7 | controlled native result fixture; not a natural completion |
| input/great_escape-loading.scr | 6261b45324944deeea455a48a126444c | the original loading picture; not a recording |
| input/great_escape.pok | 7f61c780cc1d94e0fc2407c4e34206a4 | the archive trainers; not a recording |
| art/period-v5-mess/colours.bin | 5a370ac41ba0a573bde0315652d66d09 | painting input: Jon's sprite edits and thinner outlines, a first scenery pass, McQueen's film look, the mess hall people (2026-11-09 to 11-27) |
| art/period-v5-mess/world.bin | 911344b8380ecd217e92669187817dda | painting input (scenery) |
| art/period-v5-mess/palette.bin | 95b816890860ca9e9f2b32804d87596e | painting input (day palette) |
| art/period-v5-mess/palette-dusk.bin | 19ff7210d18b3d263c826d6610ee078f | painting input (dusk palette) |
| great_escape.nex | 326a79986f348693816f6a7d6b6bf535 | plain conversion |
| great_escape_cpu.nex | 6d59598f8664a8256978bd2cac6497b8 | CPU copy path |
| great_escape_cpu_enhanced.nex | 0e00340b42de04b2241276b4fcc36cc3 | CPU copy path, Enhanced |
| great_escape_cpu_enhanced_loading.nex | 2625dae7297a996c26d49285c6f34fb9 | CPU copy path, Enhanced with the loading screen |
| great_escape_cpu_loading.nex | 9400b357cd6454f94f47a3cc03311d8b | CPU copy path with the loading screen |
| great_escape_enhanced.nex | cf5a145118186b702f6b56b76e696e6c | Enhanced: period colours on Layer 2 |
| great_escape_enhanced_loading.nex | b0a2eb65b2196d81ab26704b7558fb5c | Enhanced: period colours on Layer 2 with the loading screen |
| great_escape_mcqueen.nex | 8681d7ef8491c8a5c71b17ea89f88a31 | McQueen outfit |
| great_escape_mcqueen_enhanced.nex | 23981f529b0a4e6ca57ce359c203a868 | McQueen + Enhanced (the cooler ball, facing the wall) |
| great_escape_mcqueen_enhanced_loading.nex | cd20b24059632b6900aa296f71f293a5 | McQueen + Enhanced (the cooler ball, facing the wall) with the loading screen |
| great_escape_mcqueen_loading.nex | 72dd767a771dcd33690555b63f7f3fe2 | McQueen outfit with the loading screen |
| great_escape_sprites.nex | ee15439f43bc1cbbe2b87a3ca8856487 | default (the original picture) |
| great_escape_sprites_loading.nex | 3afab68205cb2cf33f9034889ed5d516 | default (the original picture) with the loading screen |
## Super Tank Simulator - `super_tank_simulator/` (games/super_tank_simulator.md; only the file below is here, the rest of the folder comes with the game's own reference PR)

| File | MD5 | What |
|---|---|---|
| super_tank_simulator-hiscore.rzx | f0e6ba57de07936261ff6fb0fcbab86e | machine-played recording, one segment, 2,946 frames, from the end of super_tank_simulator-bot.rzx segment B at the fortress with the POKEs put back and the score set to 1,500: three deaths, game over, the high-score entry, the table, the title and a new game |

## Turrican II - `turrican_2/` (games/turrican_2.md; only the files below are here, the rest of the folder comes with the game's own reference PR)

| File | MD5 | What |
|---|---|---|
| Turrican_II_PAINTING_SPRITES.png | c567e233630751b3279dc5f78beb3309 | the owner's approved painted sheet (Enhanced colours, 1.2); passed to auto as --tape, read by name |
| Turrican_II_PAINTING_SPRITES_layout.json | e3cbdba0c7de0114b1bd07e408dabe29 | the sheet's layout (which graphics byte and bit each sheet pixel is); 12.9 MB |

## Impossamole - `impossamole/` (games/impossamole.md; only the files below are here, the rest of the folder comes with the game's own reference PR)

| File | MD5 | What |
|---|---|---|
| Impossamole (1990)(Gremlin Graphics Software).tzx | 66208dd233f9b994ef743f50f97428d7 | the tape (Gremlin TZX) |
| impossamole-tape-entry.z80 | 87f938a8549d43f723bb63bfd3e9af55 | the tape entry: SkoolKit 128K LOAD of the TZX to the BASIC USR $CC25 |
| impossamole-level-1.rzx | ced14507f66bf9d6dc98df100e4a83cf | level 1 section of the archive recording (its own snapshot) |
| impossamole-level-2.rzx | dff8b1ca590185992ca43fde626f3d66 | level 2 section |
| impossamole-level-3.rzx | 8a4331d1ffcec78974f1cdb491ad67fa | level 3 section |
| impossamole-level-4.rzx | 9548fee5fa52b53d169ec641c8fa04b2 | level 4 section |
| impossamole-level-5.rzx | 8f0157c29efeb59636e98baa12245096 | level 5 section |
| impossamole-gameover.rzx | cb37c4ae69d8458d5aa39d66e93e672e | machine-played: level 1 start, no input until game over, the title with LAST SCORE |

## 3d_stock_car_championship - `3d_stock_car_championship/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| 3d_stock_car_championship.rzx | e1058a0bf7315e2afc953705683c4d8c | record input (3d_stock_car_championship) |
| 3d_stock_car_championship.z80 | 56f151581bbcada775bb9e180bf4df9d | record input (3d_stock_car_championship) |

## abu_simbel - `abu_simbel/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| abu_simbel.pok | b7b419c0beebc02d18d6fec8e2520b60 | not a recording: the three archive cheats (Immunity B0EF, Infinite lives BA44, No enemies B335), each tested alone on this release, for the .nxc |
| abu_simbel.z80 | 2909c2f0f18eca08479a74ad6dc8d193 | record input (abu_simbel) |
| attract.rzx | 3928e5ffbdeacc81d1161ba09bd3619e | record input (abu_simbel) |
| c_r1.rzx | 7f4a377fc80f09762d7631a240b72529 | record input (abu_simbel) |
| c_r16.rzx | 7fbabfb46a9aa13385daf5f190197b21 | record input (abu_simbel) |
| c_r24.rzx | c40116b8e408eec357b11bf4a2113291 | record input (abu_simbel) |
| c_r32.rzx | 11bfd0bdd6f50129f5a588d26bb1a73c | record input (abu_simbel) |
| c_r40.rzx | 44700a0525e54f94d7a2fa842b733120 | record input (abu_simbel) |
| c_r8.rzx | 82ef895cf62b88b51fb8cbe2f8071a12 | record input (abu_simbel) |
| gameover.rzx | fc18efd4ebca20d01057d685ae40c9a1 | record input (abu_simbel) |
| nocheat1.rzx | 8f65776f3040ec82e7ecbe5ecee5d15e | record input (abu_simbel) |
| rand1.rzx | 93ef3855c756bed29709ec3a267ed027 | record input (abu_simbel) |

## alien_8 - `alien_8/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| alien_8.tap | 59a600437365ada156ec9e7df54f99a2 | record input (alien_8) |
| alien_8.z80 | 91a07828482c3e9b0fb76564abe3fe87 | Alien 8 (1985)(Ultimate Play The Game).z80, the original 48K release. |

## alien_highway - `alien_highway/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Alien Highway (1986)(Vortex)[aka Encounter 2].tap | deb9dc45642681d6e218c08e2f9930f2 | record input (alien_highway) |
| Alien Highway - Encounter 2 (1986)(Vortex Software).pok | 4169c19afa59bc954c6d9dbdbf850489 | record input (alien_highway) |
| Alien Highway.POK | 6a96abedf85384a66c5a80fd4a56b227 | record input (alien_highway) |
| Alien Highway.SCR | 57f068fba73d9cca231e7753931289d8 | record input (alien_highway) |
| alienhighway.rzx | 4df84e71eea8591dfd981b734ce29a7e | record input (alien_highway) |
| overspec-classic.zip | 265294913904e64c16086e0df149ba02 | record input (alien_highway) |
| start.z80 | cd9b4a722898c9f31f959b5b2767635f | record input (alien_highway) |

## altered_beast - `altered_beast/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Altered Beast (1988)(Activision).tzx | f0aea482013194f4ec6d3f6ce24a2aa8 | record input (altered_beast) |
| ab_2p.rzx | 1f0c421180e88a59f8d65f00a79508ee | record input (altered_beast) |
| ab_first.rzx | 741757929bd0c29f2f8c1673ff2afa52 | record input (altered_beast) |
| ab_level.rzx | 2d8a91e847f7a29239abfbc377b72200 | record input (altered_beast) |
| ab_walk.rzx | 5ab87d148e1a091e784683be67c0502b | record input (altered_beast) |
| altered_beast.z80 | 9df49e056fdf38a2f6da21fc4dfbf34f | record input (altered_beast) |

## arc_of_yesod - `arc_of_yesod/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| arc_a1.rzx | f4b47a0ca10c75e89b5b731b9f6db84f | record input (arc_of_yesod) |
| arc_a2.rzx | bd662a3bb1848e35a59bb1ef9a8b4f33 | record input (arc_of_yesod) |
| arc_a3.rzx | 195dbf965ee2bf62ec46327fcbcd169d | record input (arc_of_yesod) |
| arc_a4.rzx | b371df0b56e022feef713e0062f37ec1 | record input (arc_of_yesod) |
| arc_a5.rzx | bd634955b38e4e1321bc779ffd6eb391 | record input (arc_of_yesod) |
| arc_a6.rzx | 437974ffc7af9b4b8ce37fe9b0e0159d | record input (arc_of_yesod) |
| arc_end.rzx | a3b31139f22237be72982b0e39b91956 | record input (arc_of_yesod) |
| arc_h1.rzx | fefdd9c8fe7731db11aa8904cb1f13b3 | record input (arc_of_yesod) |
| arc_of_yesod.z80 | f58236395e737aaa0fac1f8476711ad8 | record input (arc_of_yesod) |
| arc_of_yesod_loading.scr | 6bd06bf856a433460084f151fc75ebad | record input (arc_of_yesod) |
| arc_over.rzx | 0cbcb9da51f767a3d547dc86a6fac9d3 | record input (arc_of_yesod) |
| arc_s1.rzx | 4b0c817392bf743abaaadd51ba7fd5cd | record input (arc_of_yesod) |
| arc_tele.rzx | 13caed59a7255a053ea180163401f847 | record input (arc_of_yesod) |

## arkanoid - `arkanoid/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| ark_demo.rzx | 5ba0bf290c272fd55e57032e7467c50c | record input (arkanoid) |
| ark_doh.rzx | 8f7d1ae2e48fb0b975182ae3bb1f9818 | record input (arkanoid) |
| ark_play.rzx | 4c610277d707d4cfb9c05a794cd33abf | record input (arkanoid) |
| ark_r17.rzx | c997392952e94f2868165f454afce5ce | record input (arkanoid) |
| ark_r25.rzx | f708f9983888ef93d09233e0ae450071 | record input (arkanoid) |
| ark_r9.rzx | c0daeb93d809f1ab1bc146f6794da5b0 | record input (arkanoid) |
| arkanoid.z80 | 1f0faef52a701cfc9434e2745ccb7fc2 | record input (arkanoid) |

## army_moves - `army_moves/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Army Moves (Part 1) (English).256 | cff317d26df3749cc3916b3fc22ac671 | record input (army_moves) |
| Army Moves (Part 2) (English).256 | b8f4aa91ed6d84333e56dcc94c43a758 | record input (army_moves) |
| army_moves.z80 | 9c14e2564e3f9956ff6ff973dac77537 | Army Moves (1987)(Imagine)(128K)[re-release].z80, the 128K re-release: both parts in one snapshot, AY music. |
| army_moves_loading.scr | 288afbcde9dafeb403db600468753e1b | record input (army_moves) |
| p1cheat.rzx | 8cb9720d9347e5a8598bf0bfe06f94dd | record input (army_moves) |
| p1full.rzx | e14dea10cd36b6653bbcbcdcaf505774 | record input (army_moves) |
| p2cheat.rzx | 7f0cb9ad6ab67f6a0e544010625de632 | record input (army_moves) |
| p2full.rzx | 50b1928e1879dee86850f1767a520332 | record input (army_moves) |
| spec256-palette.pal | b095dc99a047bab844b87b06657b0a7a | record input (army_moves) |

## movie - `art/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| colours.bin | bff12e787feef2cef0480341cbe5f686 | record input (movie) |
| hud.bin | 938916cb9df0867d32a070379bda02ec | record input (movie) |
| painting.json | 07cf9fb2a3bb8f37301106dfb68136d6 | record input (movie) |
| palette.bin | b7309f13dfa4ea6070f8ebc1834091b0 | record input (movie) |

## atic_atac - `atic_atac/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Atic_Atac_1983_Ultimate_Play_The_Game_a.z80 | 06b11e63d60401666332a61626a5789c | record input (atic_atac) |
| t.rzx | c289ea58d3462e6f036a89217c676be1 | record input (atic_atac) |
| walk1.rzx | 7775e035f5ba77dfe1339dabe5a1fa82 | record input (atic_atac) |
| walk2.rzx | 9915aed994a27fc36e8cd37c37614d2b | record input (atic_atac) |

## atom_ant - `atom_ant/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| atom_ant.256 | 057fea528187ea2d518e77fd7b146aaa | record input (atom_ant) |
| atom_ant.tap | 404e992b4edceb10ef8fae9dfaac364b | record input (atom_ant) |
| atom_ant.z80 | 2ae624d49075367226a59766c860ea21 | Derived start state: Atom Ant (1990)(Hi-Tec)(48K-128K).tap (MD5 404e992b) loaded on a 128K machine and stopped at 9FF4, the game's own start once the AY music b |
| atom_ant_loading.scr | 9f8b3417ce05f83346309e643bb58536 | record input (atom_ant) |
| atom_ant_palette.json | cc822d044ec89ffcffbfb3a122f4d088 | record input (atom_ant) |
| atom_ant_panel.bin | b8fc47099bb732034ec47e346ad29371 | record input (atom_ant) |
| k1.rzx | df71849a88441ad93352ef77b126df8a | record input (atom_ant) |
| k2.rzx | 191fb968108fb2d690ee83341aac85a0 | record input (atom_ant) |

## auf_wiedersehen_monty - `auf_wiedersehen_monty/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| auf_wiedersehen_monty.pok | 2ac624d13fb1790dbba8b90ad03dccca | not a recording: the archive's five cheats, each checked against the 128K release's code, for the .nxc |
| auf_wiedersehen_monty.z80 | f9a864d1fec2a17e88d8e3259861182d | the snapshot in aufmonty.rzx, extracted: the verification start (the release targets TOSEC Auf Wiedersehen Monty (1987)(Gremlin Graphics Software)[128K].z80, sa |
| aufmonty.rzx | 52de68f47777eaaab706b7b547aa79a6 | record input (auf_wiedersehen_monty) |

## batman - `batman/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Batman_PAINTING_SPRITES_painted.png | 006a3d9c4e1677c81ade69fc0b922e6d | record input (batman) |
| batman-target.pictures | 762f896feb4d51f8d5567b6ab075a9ca | record input (batman) |
| batman1.pictures | 7583111419417eb072f28a5ebf6f9cca | record input (batman) |
| Batman (1986)(Ocean Software Ltd).Tap | 371a3d3745f88359e7ac2d712837b591 | record input (batman) |
| Batman (1986)(Ocean Software Ltd).z80 | af9f1a6fb79c47bdf9a3ac15a5fef9c7 | record input (batman) |
| Batman_PAINTING_SPRITES_layout.json | 66d20e72054b3d446517af3998504928 | record input (batman) |
| batman-target.rzx | dc2777673dee05ec7591157bebdbd97b | record input (batman) |
| batman1.rzx | 68b2492b14d871ea925ba989d2a88bcd | record input (batman) |

## beyond_the_ice_palace - `beyond_the_ice_palace/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| beyond_the_ice_palace.pok | 8bbdf4702cfaf4ba950e93496fb034b8 | not a recording: the five archive cheats translated to this 128K release (the archive's POK has 48K addresses), for the .nxc |
| beyond_the_ice_palace.scr | a3b227dd3655d4d4db6ad5960b9c83cb | not a recording: the matching tape's loading screen (6,912 bytes) |
| beyond_the_ice_palace.z80 | 1c1af4775bc0114f7b94edb7de2d4070 | record input (beyond_the_ice_palace) |
| death.rzx | 5384195b422d93678a7452119585efd3 | a one-life fixture: explore's state at frame 9,999 with 0x7AC0 = 1 (lives) and 0x7AD1 bit 5 cleared (start invulnerability), to reach death, game over and attra |
| explore.rzx | cfeb20c2020750571f452ca27c72c4f3 | record input (beyond_the_ice_palace) |
| intake.rzx | 13acb231b6461b7b1e45f111a631e4af | record input (beyond_the_ice_palace) |

## bomb_jack - `bomb_jack/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| bj_lvl01.rzx | 1c70aabb91c95d9de95400edd0809188 | record input (bomb_jack) |
| bj_lvl02.rzx | e9a3137cb70a52e38668516512c042b9 | record input (bomb_jack) |
| bj_lvl03.rzx | b14a78389e3b5c8b3b6a651f0114c2d2 | record input (bomb_jack) |
| bj_lvl04.rzx | 68586f24df7b911757be5e61f3a36e10 | record input (bomb_jack) |
| bj_lvl05.rzx | c8259202a1add6a124e2e4c3d9ca7cd5 | record input (bomb_jack) |
| bj_lvl06.rzx | 2ca323412665abe86600b9609ec5d0c5 | record input (bomb_jack) |
| bj_lvl07.rzx | 058fce0c65fd577c6a6c991b5d3462ef | record input (bomb_jack) |
| bj_lvl08.rzx | 40f3e7b2908ec705a6ad21cd0a0f9621 | record input (bomb_jack) |
| bj_lvl09.rzx | 1b2ef227b4aec0be107502b1192bc3a4 | record input (bomb_jack) |
| bj_lvl10.rzx | 726792a8b9bd8f8d3a28130ee0bbc935 | record input (bomb_jack) |
| bj_lvl11.rzx | 88d63efc01671d1245e979ae6386fea2 | record input (bomb_jack) |
| bj_lvl12.rzx | b52ada8629070d827983a1e9002d16b4 | record input (bomb_jack) |
| bj_play.rzx | 94292dd440ba9177d6447bd0e5f00d4e | record input (bomb_jack) |
| bj_pow1.rzx | d381e9ced9ec5e3c6138528380f8c186 | record input (bomb_jack) |
| bj_pow3.rzx | bfe11851d69f027b5c6b84bca7fa68db | record input (bomb_jack) |
| bj_random.rzx | c56ac01ea55a393b3fbc9d621cb10d95 | record input (bomb_jack) |
| bomb_jack.z80 | 08e760e82721540898b57b8a1f277659 | record input (bomb_jack) |

## booty - `booty/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| a1.rzx | 78afb53af394c607ce855ce291227f7f | record input (booty) |
| booty.256 | 62ccf9b7af0e5d58e3186388107fd70b | record input (booty) |
| booty.z80 | 0b2cb0c5a033e853d62c3a5e492f8bc0 | Booty (1984)(Firebird).z80, the main dump at its title (48K, beeper). |
| booty_loading.scr | d09b4390902bd3d61a35554eb4f06e6e | record input (booty) |
| die.rzx | b11f5d670217fc435256a179f5f347bb | record input (booty) |
| hid.rzx | ae23a51543b9478d5ae9f82e970b966c | record input (booty) |
| over.rzx | 9b94c738232d24fcc4c8e956afe2337b | record input (booty) |
| rooms.rzx | cef0d72dfb456e41b47aeb95966a601d | record input (booty) |
| spec256-palette.pal | b095dc99a047bab844b87b06657b0a7a | record input (booty) |

## bravestarr - `bravestarr/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| BraveStarr (1987)(Go!).pok | 700632cb65ce3155ad89d5d68875c30b | record input (bravestarr) |
| BraveStarr (1987)(Go!).tzx | e390b47e8d6ef140b6536baf862deb95 | record input (bravestarr) |
| BraveStarr (1987)(Go!)[128K].z80 | 54806bd3eb71452ae2342a5d034ac015 | record input (bravestarr) |
| bravestarr.rzx | ec73d291688ded0ff9545d02a37548da | record input (bravestarr) |
| loading.scr | 4362c0b070148efa29c4019d4a4a0d78 | record input (bravestarr) |
| overspec-classic.zip | a16c6d201023531d33164727edf8d80b | record input (bravestarr) |
| start.z80 | 86cb9986114e24cd1f2d4e47d0a467c8 | record input (bravestarr) |

## bruce_lee - `bruce_lee/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| BRUCE.scr | fd3cce1f2481373716de0fed62335674 | record input (bruce_lee) |
| bruce_continuous.rzx | e6e9311f0b88531ab725d47020bc89b7 | record input (bruce_lee) |
| bruce_death_gameover.rzx | dc4516eb4947a4de95d0ffd8016100ba | record input (bruce_lee) |
| bruce_lee.z80 | 6e088cc665d1cdbcd32effa061ad6e8e | record input (bruce_lee) |
| colour-source.256 | eba01279d6c7bf307a28b25782aa2083 | record input (bruce_lee) |
| source-palette.pal | b095dc99a047bab844b87b06657b0a7a | record input (bruce_lee) |

## bubbler - `bubbler/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| bubbler.z80 | 85d7841306333321838d372ea8797ff2 | record input (bubbler) |
| continuous-play.rzx | 284fab24e97cc2e3b7665cf7379a7c34 | record input (bubbler) |
| next-level-complete-coverage.rzx | 6b77f6cf7d446e9370300e4b2302a885 | record input (bubbler) |

## cabal - `cabal/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Cabal (1988)(Ocean Software)(128k).pok | 5379d423bb306570999a49c0eb1705ad | record input (cabal) |
| Cabal (1988)(Ocean)[128K].tap | 76c5e8a03ff562d2c89908b0586e6247 | record input (cabal) |
| Cabal (1988)(Ocean)[128K].z80 | 567b14cb6be3b9cd0c30bdacbb2be0c0 | record input (cabal) |
| Cabal - 128k.pok | e4ea9b362792c81c83f2a1e4d8991165 | record input (cabal) |
| boss-silhouettes.json | d1d934377535098e052ef783688f7f24 | record input (cabal) |
| cabal-gameover.rzx | ef4b4f7e7a971b6737f0963a33c88f08 | record input (cabal) |
| cabal.rzx | 5811924f8836d9cb5d4f8ac758a10b4d | record input (cabal) |
| cabal.z80 | c6a59faf1619e08b2ae621b04c6b8642 | record input (cabal) |
| cabal_checked.pok | fb80679f35d217dcca7acf9b82d3e2f4 | record input (cabal) |
| cabal_loading.scr | 5c1221b6c4d63bf9fa87f0695d159010 | record input (cabal) |
| Cabal (1988)(Ocean)[128K].tzx | a7b463bd597e602fca98ade51a9e3f3b | record input (cabal) |
| Cabal_PAINTING_SPRITES.png | 2611c4f66cbb89137d1039dbd60607b3 | the owner's approved Enhanced painting |
| Cabal_PAINTING_SPRITES_layout.json | 5d34a1d968cb3fa092925a59ae9276fd | layout of the painting sheet |

## cauldron - `cauldron/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Cauldron (1985)(Palace).z80 | d0788bcf0f43328508bba9d1a1d7370d | record input (cauldron) |
| cauldron.rzx | 6974898953de6e279369a77d796407ea | record input (cauldron) |
| cauldron_loading.scr | bcf80ab6873551cbf934e7610eed6c3a | record input (cauldron v11/v14 reworks): the tape's loading screen, bytes 158-7069 of TOSEC Cauldron (1985)(Palace)(Side A)[m tzxtools].tap |

## cauldron_2 - `cauldron_2/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Cauldron II - The Pumpkin Strikes Back (1986)(Palace Software).pok | e25bbd120977edc7129a14731990aa7b | record input (cauldron_2) |
| Cauldron II - The Pumpkin Strikes Back (1986)(Palace Software).tap | 96a4417aac819d1c40b4ee70280fc506 | record input (cauldron_2) |
| cauldron2-gameover.rzx | 35c33c1943893580700807fbdfbd1eef | record input (cauldron_2) |
| cauldron2-play.rzx | 2f95c1656fa5f1af6f10657ec263d7d0 | record input (cauldron_2) |
| cauldron2-start.z80 | 8c6aaadb35bb9811ea5ecf0a4d4325bf | cauldron2.rzx's start state (the title, IM 2): the game body equals the TOSEC Palace TAP's headerless block; 42 game bytes are run-time state, carried by the .n |
| cauldron2.rzx | af6ab07c3967fd824266bb497c59ad94 | record input (cauldron_2) |

## chase_hq - `chase_hq/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| chase_hq.z80 | cedb31d5860815ef7e871ee249744de5 | Chase H.Q. (1989)(Ocean)(128K).z80, the archive's 128K snapshot at the menu. |
| chase_hq_art.bin | 83797b5c34542c17b23d610722d54283 | record input (chase_hq) |
| chase_hq_loading.scr | aed0ca7e0dc3b00f1a0a55c12f5359f6 | record input (chase_hq) |

## chuckie_egg - `chuckie_egg/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Chuckie_Egg.rzx | 7697943d44c33dbef1c073332e36dfc0 | record input (chuckie_egg) |

## cobra - `cobra/` (files the toolkit record names, added 2026-11-30; games/cobra.md; the painted set for Enhanced colours 1.4 added 2026-12-02)

| File | MD5 | What |
|---|---|---|
| cobra.z80 | 0268fb4d76200708849269c9747b65ff | record input (cobra) |
| cobra_colour_all.rzx | 03fd4a0c9201a852cec29cf71f2d6553 | record input (cobra) |
| cobra_colour_lives.rzx | fc88a7c3a48ca12986a21665c01c67dc | record input (cobra) |
| cobra_colour_nocheat.rzx | 9fca29663b99a44dd2422312d58a6ae1 | record input (cobra) |
| cobra_mono_all.rzx | 91a9635ae07cfcda15f69c22e476cd78 | record input (cobra) |
| cobra_city_painted.png | 3f11f9c0c1b6e6db8c688cdf9d16261a | the painted set, Enhanced colours 1.4: City scenery over its ground, 2048 x 144 (build input) |
| cobra_city_ground_painted.png | 7024f8704e28cf80b1107b3da5995a57 | the painted set, Enhanced colours 1.4: City scrolling ground, 48 x 16 (build input) |
| cobra_city_tiles_painted.png | 78c146f5d4f933b6c29fbf1fdbe1b024 | the painted set, Enhanced colours 1.4: City tiles the stage was painted from (reference only) |
| cobra_city_sky_painted.png | 8499928700f38c3c7a05586b2d73953d | the painted set, Enhanced colours 1.4: City sky (reference only) |
| cobra_country_painted.png | 7c6f27708eca5466264dc68997444163 | the painted set, Enhanced colours 1.4: Country scenery over its ground, 2048 x 144 (build input) |
| cobra_country_ground_painted.png | 67497fe47ed60e71f2ed09e42228798c | the painted set, Enhanced colours 1.4: Country scrolling ground, 48 x 16 (build input) |
| cobra_country_tiles_painted.png | 5bdcb65898c3aec241b36a3e835c33fc | the painted set, Enhanced colours 1.4: Country tiles the stage was painted from (reference only) |
| cobra_country_sky_painted.png | fa111f88a4b87fc7ffb604a7fc7cfc75 | the painted set, Enhanced colours 1.4: Country sky (reference only) |
| cobra_factory_painted.png | 9512b02e920ede917fb355f3bf21a1c6 | the painted set, Enhanced colours 1.4: Factory scenery over its ground, 2048 x 144 (build input) |
| cobra_factory_ground_painted.png | 5e52a1d5559722be6420e59fb77800ad | the painted set, Enhanced colours 1.4: Factory scrolling ground, 48 x 16 (build input) |
| cobra_factory_tiles_painted.png | 3265cde121e51d4cc494cfb41b5ae889 | the painted set, Enhanced colours 1.4: Factory tiles the stage was painted from (reference only) |
| cobra_sprites_palette.json | aafb83bb5914a9fe3ae48c184a083d61 | the painted set, Enhanced colours 1.4: the sprite palette, 16 RGB333 colours (build input) |
| cobra_sprites_painted_layout.json | fedd9eb60f082b2dd3e001ac2c508ed8 | the painted set, Enhanced colours 1.4: which frame paints which image (build input) |
| cobra_sprites_paint_brief.txt | ac52277e4320804b67e212602b45260d | the painted set, Enhanced colours 1.4: the sprite painting brief (reference only) |
| cobra_sprite_b5d0_burger_0_painted.png | 6fc6ca5e970919889ef0dba223d4dfb2 | the painted set, Enhanced colours 1.4: painted sprite frame 0xb5d0 (build input) |
| cobra_sprite_b630_burger_1_painted.png | 8fdd06ab0c5428ca19d27cbacb0df1ef | the painted set, Enhanced colours 1.4: painted sprite frame 0xb630 (build input) |
| cobra_sprite_b690_burger_2_painted.png | 58edf1dc8c4327e8e0e5a2473b20f1d8 | the painted set, Enhanced colours 1.4: painted sprite frame 0xb690 (build input) |
| cobra_sprite_b6f0_burger_3_painted.png | cea3a0747521e3a7e0c925c578754a46 | the painted set, Enhanced colours 1.4: painted sprite frame 0xb6f0 (build input) |
| cobra_sprite_b8d0_night_slasher_left_0_painted.png | 6d78ec0f52034a557aaa817e40254cb8 | the painted set, Enhanced colours 1.4: painted sprite frame 0xb8d0 (build input) |
| cobra_sprite_b960_night_slasher_left_1_painted.png | efd017e0e50c6b84c5cff24087f5a4b7 | the painted set, Enhanced colours 1.4: painted sprite frame 0xb960 (build input) |
| cobra_sprite_b9f0_night_slasher_left_2_painted.png | 023d4211b1285a4dc0fa71d689207bcc | the painted set, Enhanced colours 1.4: painted sprite frame 0xb9f0 (build input) |
| cobra_sprite_ba80_night_slasher_left_3_painted.png | 895a348747528bb6fad97debc95b7452 | the painted set, Enhanced colours 1.4: painted sprite frame 0xba80 (build input) |
| cobra_sprite_bb10_night_slasher_right_0_painted.png | b8b2ca828ccb26d034d4b14514612cc9 | the painted set, Enhanced colours 1.4: painted sprite frame 0xbb10 (build input) |
| cobra_sprite_bba0_night_slasher_right_1_painted.png | b6bc011c592ffee8e162099b6fda9830 | the painted set, Enhanced colours 1.4: painted sprite frame 0xbba0 (build input) |
| cobra_sprite_bc30_night_slasher_right_2_painted.png | d40547958270915c02ded68e70eccd04 | the painted set, Enhanced colours 1.4: painted sprite frame 0xbc30 (build input) |
| cobra_sprite_bcc0_night_slasher_right_3_painted.png | d23d42f187c0c384167fd2c65a4c2332 | the painted set, Enhanced colours 1.4: painted sprite frame 0xbcc0 (build input) |
| cobra_sprite_bd50_bazooka_lady_left_0_painted.png | b3da41227eab5b68c179b456129af1e9 | the painted set, Enhanced colours 1.4: painted sprite frame 0xbd50 (build input) |
| cobra_sprite_be10_bazooka_lady_left_1_painted.png | bf0ace3ad375ff82c5aee60b2729b367 | the painted set, Enhanced colours 1.4: painted sprite frame 0xbe10 (build input) |
| cobra_sprite_bed0_bazooka_lady_left_2_painted.png | 2f7583ed2c3f9a1446ab452d53d793f2 | the painted set, Enhanced colours 1.4: painted sprite frame 0xbed0 (build input) |
| cobra_sprite_bf90_bazooka_lady_left_3_painted.png | 94984a5d4cbf7a2fa0cbbab950250cf5 | the painted set, Enhanced colours 1.4: painted sprite frame 0xbf90 (build input) |
| cobra_sprite_c050_bazooka_lady_right_0_painted.png | ca34c04fbb33de9aa8cbf9c6b4b8b00f | the painted set, Enhanced colours 1.4: painted sprite frame 0xc050 (build input) |
| cobra_sprite_c110_bazooka_lady_right_1_painted.png | 8c08c363397c29bdd087f609ec045d19 | the painted set, Enhanced colours 1.4: painted sprite frame 0xc110 (build input) |
| cobra_sprite_c1d0_bazooka_lady_right_2_painted.png | 0f5b9dda83cefb66c019a0c5af5aa7a1 | the painted set, Enhanced colours 1.4: painted sprite frame 0xc1d0 (build input) |
| cobra_sprite_c290_bazooka_lady_right_3_painted.png | 3cfa4376e8737ae8b7a1db1b5b72ebf9 | the painted set, Enhanced colours 1.4: painted sprite frame 0xc290 (build input) |
| cobra_sprite_c350_cobra_walk_left_0_painted.png | a7438887e0c978e6938d999fd4f6cf6e | the painted set, Enhanced colours 1.4: painted sprite frame 0xc350 (build input) |
| cobra_sprite_c410_cobra_walk_left_1_painted.png | 2d79a2c2e37e225e04c43088c8d096ee | the painted set, Enhanced colours 1.4: painted sprite frame 0xc410 (build input) |
| cobra_sprite_c4d0_cobra_walk_left_2_painted.png | 7394e35aaff0b90d056651c105a6a64b | the painted set, Enhanced colours 1.4: painted sprite frame 0xc4d0 (build input) |
| cobra_sprite_c590_cobra_walk_left_3_painted.png | 0435570749000cfa437b68a39a0532c9 | the painted set, Enhanced colours 1.4: painted sprite frame 0xc590 (build input) |
| cobra_sprite_c650_cobra_walk_right_0_painted.png | 93357f106b17ccfcf991404084c299b2 | the painted set, Enhanced colours 1.4: painted sprite frame 0xc650 (build input) |
| cobra_sprite_c710_cobra_walk_right_1_painted.png | d474527765c9d6baaa6947090964d825 | the painted set, Enhanced colours 1.4: painted sprite frame 0xc710 (build input) |
| cobra_sprite_c7d0_cobra_walk_right_2_painted.png | f4de1f304323d1da3e9c90ad16c571f0 | the painted set, Enhanced colours 1.4: painted sprite frame 0xc7d0 (build input) |
| cobra_sprite_c890_cobra_walk_right_3_painted.png | c614c51554ed647d62969faae42f1cdd | the painted set, Enhanced colours 1.4: painted sprite frame 0xc890 (build input) |
| cobra_sprite_c950_cobra_headbutt_left_0_painted.png | 0075314c38ce4f099ffbf40dfa23bd23 | the painted set, Enhanced colours 1.4: painted sprite frame 0xc950 (build input) |
| cobra_sprite_ca10_cobra_headbutt_right_0_painted.png | ff99b18f275686d4dedb5432a9a7bf58 | the painted set, Enhanced colours 1.4: painted sprite frame 0xca10 (build input) |
| cobra_sprite_cad0_cobra_jump_left_0_painted.png | fc3df33695e99679ddb950e5385c7c2d | the painted set, Enhanced colours 1.4: painted sprite frame 0xcad0 (build input) |
| cobra_sprite_cb90_cobra_jump_right_0_painted.png | 6b38797af9050f6c5629d379f4451f7a | the painted set, Enhanced colours 1.4: painted sprite frame 0xcb90 (build input) |
| cobra_sprite_cc50_cobra_duck_left_0_painted.png | e33ada762d5cce43c783106840757b01 | the painted set, Enhanced colours 1.4: painted sprite frame 0xcc50 (build input) |
| cobra_sprite_cce0_cobra_duck_right_0_painted.png | 65a45c64db54b3f938e72f78af119ff7 | the painted set, Enhanced colours 1.4: painted sprite frame 0xcce0 (build input) |
| cobra_sprite_cd70_girlfriend_left_0_painted.png | 467d77d2ca6930023870f141127db4ca | the painted set, Enhanced colours 1.4: painted sprite frame 0xcd70 (build input) |
| cobra_sprite_ce30_girlfriend_left_1_painted.png | a375e4bf2646632c3f4d9f64f9d6e36c | the painted set, Enhanced colours 1.4: painted sprite frame 0xce30 (build input) |
| cobra_sprite_cef0_girlfriend_left_2_painted.png | 7bd162a2ee650e34facca157cbffb719 | the painted set, Enhanced colours 1.4: painted sprite frame 0xcef0 (build input) |
| cobra_sprite_cfb0_girlfriend_left_3_painted.png | 10125d2587195ea7a7ab5792f83fe235 | the painted set, Enhanced colours 1.4: painted sprite frame 0xcfb0 (build input) |
| cobra_sprite_d070_girlfriend_right_0_painted.png | 6dc1dc14253f4494372485d5c4926ff7 | the painted set, Enhanced colours 1.4: painted sprite frame 0xd070 (build input) |
| cobra_sprite_d130_girlfriend_right_1_painted.png | ee296f546ab218f0d206cf1c4f03ceb0 | the painted set, Enhanced colours 1.4: painted sprite frame 0xd130 (build input) |
| cobra_sprite_d1f0_girlfriend_right_2_painted.png | 52ca4779c88eaf140389bbb4a79bb636 | the painted set, Enhanced colours 1.4: painted sprite frame 0xd1f0 (build input) |
| cobra_sprite_d2b0_girlfriend_right_3_painted.png | eb7a94f8d1c13ff6a5367a5143426f1b | the painted set, Enhanced colours 1.4: painted sprite frame 0xd2b0 (build input) |
| cobra_sprite_d370_knife_right_0_painted.png | 5b9dfc02079cbfd16c698c5b6fc64d0b | the painted set, Enhanced colours 1.4: painted sprite frame 0xd370 (build input) |
| cobra_sprite_d3a0_knife_right_1_painted.png | eafbd661f1b1a000cb64e6e2c061e8fe | the painted set, Enhanced colours 1.4: painted sprite frame 0xd3a0 (build input) |
| cobra_sprite_d3d0_knife_right_2_painted.png | ca69de55ff1268e40cfaca163be66e9f | the painted set, Enhanced colours 1.4: painted sprite frame 0xd3d0 (build input) |
| cobra_sprite_d400_knife_right_3_painted.png | bccd60050682609171f1adb6b8383e28 | the painted set, Enhanced colours 1.4: painted sprite frame 0xd400 (build input) |
| cobra_sprite_d430_knife_left_0_painted.png | 2a657525776e2f3c84824afb476f17fa | the painted set, Enhanced colours 1.4: painted sprite frame 0xd430 (build input) |
| cobra_sprite_d460_knife_left_1_painted.png | 70944117b82364c403faf9daf12a0bcb | the painted set, Enhanced colours 1.4: painted sprite frame 0xd460 (build input) |
| cobra_sprite_d490_knife_left_2_painted.png | 198e3853834f90cc2025545532983ace | the painted set, Enhanced colours 1.4: painted sprite frame 0xd490 (build input) |
| cobra_sprite_d4c0_knife_left_3_painted.png | 14e72b6227214b3e788b4237f6d47f7d | the painted set, Enhanced colours 1.4: painted sprite frame 0xd4c0 (build input) |
| cobra_sprite_d4f0_pistol_left_0_painted.png | b0e5b721936b3cb60240c07c7c2535da | the painted set, Enhanced colours 1.4: painted sprite frame 0xd4f0 (build input) |
| cobra_sprite_d520_pistol_right_0_painted.png | bc10ee3755faef188df4eee6d0579e9e | the painted set, Enhanced colours 1.4: painted sprite frame 0xd520 (build input) |
| cobra_sprite_d550_machine_gun_left_0_painted.png | 32575cc805511669bcef0e1da94ed49e | the painted set, Enhanced colours 1.4: painted sprite frame 0xd550 (build input) |
| cobra_sprite_d5b0_machine_gun_right_0_painted.png | 626ae03a5146519d2c65ea5db6cccddd | the painted set, Enhanced colours 1.4: painted sprite frame 0xd5b0 (build input) |
| cobra_sprite_d6d8_explosion_0_painted.png | 8ce16ca6b89ae481db2f753be3757570 | the painted set, Enhanced colours 1.4: painted sprite frame 0xd6d8 (build input) |
| cobra_sprite_d768_explosion_1_painted.png | 8e253991142922574f865ebc8012762d | the painted set, Enhanced colours 1.4: painted sprite frame 0xd768 (build input) |
| cobra_sprite_d7f8_explosion_2_painted.png | 2b8352c1b5050e80c953e23522fbf547 | the painted set, Enhanced colours 1.4: painted sprite frame 0xd7f8 (build input) |
| cobra_sprite_d888_explosion_3_painted.png | e170ac8ac5d810659598497f80a32ec4 | the painted set, Enhanced colours 1.4: painted sprite frame 0xd888 (build input) |
| cobra_sprite_d918_pirate_guy_left_0_painted.png | 6f9f3b25114f12cf99b1b160b923aeb7 | the painted set, Enhanced colours 1.4: painted sprite frame 0xd918 (build input) |
| cobra_sprite_d9d8_pirate_guy_left_1_painted.png | 3d16ca1b1731d61f5ad49fa0d54f8a98 | the painted set, Enhanced colours 1.4: painted sprite frame 0xd9d8 (build input) |
| cobra_sprite_da98_pirate_guy_left_2_painted.png | 23ba8fdea7db7ad9b758b22432881c1f | the painted set, Enhanced colours 1.4: painted sprite frame 0xda98 (build input) |
| cobra_sprite_db58_pirate_guy_left_3_painted.png | 25885b23066d3e9021ec3d3bf90fd19b | the painted set, Enhanced colours 1.4: painted sprite frame 0xdb58 (build input) |
| cobra_sprite_dc18_pirate_guy_right_0_painted.png | 87088d92f804deab633267d031dc8c0e | the painted set, Enhanced colours 1.4: painted sprite frame 0xdc18 (build input) |
| cobra_sprite_dcd8_pirate_guy_right_1_painted.png | a2aef2d3e97d9fa154400ed7ff7d4dd2 | the painted set, Enhanced colours 1.4: painted sprite frame 0xdcd8 (build input) |
| cobra_sprite_dd98_pirate_guy_right_2_painted.png | 391a720e611bbdebd2e47db5efa1f8c6 | the painted set, Enhanced colours 1.4: painted sprite frame 0xdd98 (build input) |
| cobra_sprite_de58_pirate_guy_right_3_painted.png | 193a6c88646563008f0c2438d93ecedc | the painted set, Enhanced colours 1.4: painted sprite frame 0xde58 (build input) |
| cobra_sprite_df18_knife_guy_left_0_painted.png | 621425aef32cb39cac4f19645cc33a64 | the painted set, Enhanced colours 1.4: painted sprite frame 0xdf18 (build input) |
| cobra_sprite_dfd8_knife_guy_left_1_painted.png | d9d9efe1888137d6e4bb3b03b9aaa132 | the painted set, Enhanced colours 1.4: painted sprite frame 0xdfd8 (build input) |
| cobra_sprite_e098_knife_guy_left_2_painted.png | 84845cbe1131f611d7033c52ec0ca012 | the painted set, Enhanced colours 1.4: painted sprite frame 0xe098 (build input) |
| cobra_sprite_e158_knife_guy_left_3_painted.png | d17d067eb8bc1becb3363ada40acc2f8 | the painted set, Enhanced colours 1.4: painted sprite frame 0xe158 (build input) |
| cobra_sprite_e218_knife_guy_right_0_painted.png | ce0b991287f931536bca217d347b5e84 | the painted set, Enhanced colours 1.4: painted sprite frame 0xe218 (build input) |
| cobra_sprite_e2d8_knife_guy_right_1_painted.png | f68ebdae367709e6847b5d933fbe10b2 | the painted set, Enhanced colours 1.4: painted sprite frame 0xe2d8 (build input) |
| cobra_sprite_e398_knife_guy_right_2_painted.png | 84d5b7987aaa305cccf06baf53012dfa | the painted set, Enhanced colours 1.4: painted sprite frame 0xe398 (build input) |
| cobra_sprite_e458_knife_guy_right_3_painted.png | c52570c6565724487da63385b48f98af | the painted set, Enhanced colours 1.4: painted sprite frame 0xe458 (build input) |
| cobra_sprite_e928_pram_left_0_painted.png | 6de0d7c1247bbac13ca4139d26a1a773 | the painted set, Enhanced colours 1.4: painted sprite frame 0xe928 (build input) |
| cobra_sprite_e9b8_pram_left_1_painted.png | c19e4c09a622bf910d7bb8cb7b6af39a | the painted set, Enhanced colours 1.4: painted sprite frame 0xe9b8 (build input) |
| cobra_sprite_ea48_pram_left_2_painted.png | bf4e3519526cea6f471e6dcbe58e16bb | the painted set, Enhanced colours 1.4: painted sprite frame 0xea48 (build input) |
| cobra_sprite_ead8_pram_left_3_painted.png | de0e18ac8135351e3b674877f0ea0042 | the painted set, Enhanced colours 1.4: painted sprite frame 0xead8 (build input) |
| cobra_sprite_eb68_burger2_0_painted.png | 247ddd61edf6f5d0caae93bce234c7bb | the painted set, Enhanced colours 1.4: painted sprite frame 0xeb68 (build input) |
| cobra_sprite_ebc8_burger2_1_painted.png | 8623f780cb6de4caa0259a3effd3c192 | the painted set, Enhanced colours 1.4: painted sprite frame 0xebc8 (build input) |
| cobra_sprite_ec28_burger2_2_painted.png | 45cc72073d2e07bb2836a5182aa7719f | the painted set, Enhanced colours 1.4: painted sprite frame 0xec28 (build input) |
| cobra_sprite_ec88_burger2_3_painted.png | 0df8ed53b6ed3adc608a60b776593939 | the painted set, Enhanced colours 1.4: painted sprite frame 0xec88 (build input) |
| cobra_sprite_ece8_missile_left_0_painted.png | 9e706ca491e68131d239417b7c189077 | the painted set, Enhanced colours 1.4: painted sprite frame 0xece8 (build input) |
| cobra_sprite_ed18_missile_left_1_painted.png | 8cd3555d7ed08f06e141ac60f22747a6 | the painted set, Enhanced colours 1.4: painted sprite frame 0xed18 (build input) |
| cobra_sprite_ed48_missile_left_2_painted.png | e2412334a4e29f13bda59e96790c7f0c | the painted set, Enhanced colours 1.4: painted sprite frame 0xed48 (build input) |
| cobra_sprite_ed78_missile_left_3_painted.png | c5e1708c4d66c5a4e9114ceb7834bded | the painted set, Enhanced colours 1.4: painted sprite frame 0xed78 (build input) |
| cobra_sprite_eda8_missile_right_0_painted.png | 1659c5dd2691cd892146c2c68b9f75f1 | the painted set, Enhanced colours 1.4: painted sprite frame 0xeda8 (build input) |
| cobra_sprite_edd8_missile_right_1_painted.png | 7f6e6d3692399dac4e78b322db3d4b34 | the painted set, Enhanced colours 1.4: painted sprite frame 0xedd8 (build input) |
| cobra_sprite_ee08_missile_right_2_painted.png | 2285fbd994c738023756805c2f46a8b5 | the painted set, Enhanced colours 1.4: painted sprite frame 0xee08 (build input) |
| cobra_sprite_ee38_missile_right_3_painted.png | 3ef7925ae408c04f8d734e127cdbcef3 | the painted set, Enhanced colours 1.4: painted sprite frame 0xee38 (build input) |
| cobra_sprite_8c20_bullet_painted.png | f965e9077971f2aec8fdaf7e5a5c923f | the painted set, Enhanced colours 1.4: painted sprite frame 0x8c20 (build input) |
| cobra_sprite_8c22_bullet_painted.png | 928d217027710e8da86213c95b363fd7 | the painted set, Enhanced colours 1.4: painted sprite frame 0x8c22 (build input) |

## comando_quatro - `comando_quatro/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| a1.rzx | 14fb1848abad9e9b03e3742350ec9397 | record input (comando_quatro) |
| a2.rzx | b6c3b91d7f6a27c87baa8a3347a6bb15 | record input (comando_quatro) |
| a3.rzx | 74f732e1946ae22de18da86dad157ad1 | record input (comando_quatro) |
| comando_quatro.z80 | 47ff99afedc9f0af0030b63d1fa4d098 | Comando Quatro (1989)(Zigurat)(ES).z80, the 48K beeper game; Spanish menu, no English release in the archive. |
| comando_quatro_loading.scr | d5f1b3bd3e27d3920f8d253883fc6b26 | record input (comando_quatro) |

## comando_tracer - `comando_tracer/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Comando Tracer (1989)(Dinamic Software)(es).pok | e16754a88d233332f1116c34178b9570 | record input (comando_tracer) |
| Comando Tracer (1989)(Dinamic Software)(es).z80 | 61c124653c2c389fe483992517441933 | record input (comando_tracer) |
| Comando Tracer (1989)(Dinamic Software)(es)[48-128K].tap | e510b52d529c96dfd9ea2a79e7ab1162 | record input (comando_tracer) |
| Comando Tracer (1989)(Dinamic Software)(es)[48-128K].tzx | 589028f15b3966805e5881d38c1a84cb | record input (comando_tracer) |
| Last Commando, The (1992)(Summit Software)[48-128K][aka Comando Tracer].tzx | 404b5708b5e24f60784239dd051cd3ba | record input (comando_tracer) |
| comtracer.rzx | 7fc715a9e960892d5fbc90e01accaccf | record input (comando_tracer) |
| gameover-play.rzx | c63f4a4319ac091ce0a7a4102dfae454 | record input (comando_tracer) |
| loading.scr | d9b47a59cff1eadc95a76034464bd8a3 | record input (comando_tracer) |
| overspec-comando-core.zip | 63b482733d607ab022dad59b2e54c720 | record input (comando_tracer) |
| recording-start.z80 | 2c5f5b7c991fe2fb6b8db3c652216153 | record input (comando_tracer) |
| target-play.rzx | 1ea21e29f2c01eaf0b5f6dfcb74cc1af | record input (comando_tracer) |

## cookie - `cookie/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| cookie.z80 | be8173da315689ba0aa6e9e1643a0f23 | TOSEC "Cookie (1983)(Ultimate Play The Game)[a][16K].z80": the 16K game at its menu. The tape: "Cookie (1983)(Ultimate Play The Game)[16K].tzx". |
| cookie_colours.json | cbf33af1f5040ba17617c7272f604a19 | record input (cookie) |
| cookie_loading.scr | c155a924e406c59e90cf9f75ba87ccb1 | record input (cookie) |
| cookie_m2.rzx | 4835522afbec6a1f37ac66e9a493fe2e | record input (cookie) |
| cookie_m3.rzx | 8afe9a8ccd225722fb6a6190e73792b7 | record input (cookie) |
| enNextZX.rom | 8c34d957fb2cbbd0be423cea3b370fd5 | record input (cookie) |

## crystal_kingdom_dizzy - `crystal_kingdom_dizzy/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| crystal_kingdom_dizzy.pok | f937815ebbbe2e0baeabfa99a959235b | not a recording: the cheats in the .nxc, each checked against this release's code |

## cybernoid - `cybernoid/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Cybernoid - The Fighting Machine (1988)(Hewson Consultants)(128K).z80 | 92ad5a23acfe06f0756ae2d503ab31cc | record input (cybernoid) |
| death-restart-128.rzx | 656f7319057a13e7e2dc1abfcfc9d81c | record input (cybernoid) |
| level0-128.rzx | b05a7755c8c4d028a6637f441a345148 | record input (cybernoid) |
| level1-128.rzx | ecf355bb31773207e3a2f2356d0214b0 | record input (cybernoid) |
| level2-128.rzx | 7b3b4629b7ccd457566e405d3d985816 | record input (cybernoid) |

## cyberun - `cyberun/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Cyberun (1985)(Ultimate Play The Game).pok | b2b8347b2753160db92c45ed28d2ad7c | record input (cyberun) |
| Cyberun (1985)(Ultimate Play The Game).tap | 980c804685c585bb16348551869ba891 | record input (cyberun) |
| Cyberun (1985)(Ultimate Play The Game)[a].z80 | 7df9852d573a1430b305e52d186af87d | record input (cyberun) |
| cyberun_cheats.z80 | dd069c06a1326d42eb13c6480b39a727 | record input (cyberun) |
| cyberun_cheats_fullship.z80 | 5a56ea88a0ec636c31189d9f5d27709c | record input (cyberun) |
| cyberun_cheats_fullship_no3.z80 | 7e31c42334cf766c06d6ed91cb3000cf | record input (cyberun) |
| cyberun_directed_cargo_delivery.rzx | f8a2b62e6bef5b25044596081fcc2bd9 | record input (cyberun) |
| cyberun_directed_cargo_pickup.rzx | 87a274dac4aefdb95e973d67534be064 | record input (cyberun) |
| cyberun_jon1.rzx | 4e29a623996ccb8a1fc70c10a50d6e54 | record input (cyberun) |
| cyberun_jon3_cheats.rzx | 7965cb61ca409bbd461eb189707d5c43 | record input (cyberun) |
| cyberun_jon4_fullship.rzx | d92f4a81446369ab974e1dadd59502f9 | record input (cyberun) |
| cyberun_jon5_fullship_no3.rzx | e6e81529f8dffa4b53f0f1bdcfc6b2a3 | record input (cyberun) |
| cyberun_loading.scr | db1abf9689189880fbc7b7bd01f85525 | record input (cyberun) |
| cyberun_m1.rzx | 3f306f58fc09bb70f939dd50a758f6c1 | record input (cyberun) |
| cyberun_trainers_checked.pok | 0ba4a9c1b2e239336c44fb0c116094d0 | record input (cyberun) |

## cyclone - `cyclone/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| cyclone.rzx | 77010f7b6d806fbe44bf6c5dcfc7bec8 | record input (cyclone) |
| cyclone_scc_aircraft_167000.rzx | 6044da5a8458ad042f9e0cb55bc5e38d | record input (cyclone) |
| cyclone_scc_aircraft_24500.rzx | c737e6252c1a7a8457263e151b2a4448 | record input (cyclone) |
| cyclone_scc_crash_17800.rzx | 1e29775cc6df7f289dd2094169a410ba | record input (cyclone) |
| cyclone_scc_gameover_179500.rzx | 5f792e811ed695461f950e87b30bb567 | record input (cyclone) |

## darkman - `darkman/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| DARKMAN1.RZX | 8080888a7eafb62affbc686ee4d10bb9 | record input (darkman) |
| DARKMAN1_start.z80 | 506154677af3a61237ce3cfc10bdefe5 | record input (darkman) |
| DARKMAN2.RZX | e9566f76bcb5921ed3219d383353994c | record input (darkman) |
| DARKMAN2_start.z80 | abf8eae5139664a3efd1a2217a904131 | record input (darkman) |
| Darkman (1991)(Ocean Software)(128k).pok | 330efabe6806734e3dcf2e31a9904420 | record input (darkman) |
| Darkman (1991)(Ocean)[128K].tzx | df83ed0c07669720b9a98ec73e0ca2fd | record input (darkman) |
| Darkman (1991)(Ocean)[128K].z80 | 1d778f5a9691fcf4dbec960078a76d91 | record input (darkman) |
| Darkman.scr | 41362d2840e91c42a1440549fea3ce4e | record input (darkman) |
| darkman_tape_start.z80 | 5b736ef022a435976edf069b5cd4e736 | Zero-filled 128K start with the relocated BOOT bytes from the original Ocean tape, produced by darkman.tape_start. |
| darkman_type10.rzx | e29e3ff3489e08f6af0a98d806d38092 | Level 5 directed type-10 figure recording. Sprite experiment only. |
| level3_reset_contact.rzx | 25ecf5ef3635beb4e6aae6a0733cd499 | record input (darkman) |
| target_level2_contact.rzx | c43e53f112f7072202e695d809da71a8 | record input (darkman) |

## dizzy1 - `dizzy_ultimate_cartoon_adventure/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| dizzy1-enhanced-art.json | 2ff3c3c3333cc3590f70f37945114c9b | record input (dizzy1) |

## double_dragon - `double_dragon/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Double Dragon (1988)(Mastertronic Plus).tap | 11bdbca5dedd65688699b1a646ccd36c | record input (double_dragon) |
| double_dragon_start.z80 | 4d0e210215d820b31a5d9f4d2809585f | record input (double_dragon) |
| doubledragon.rzx | 21993330c5b800a068d06c6cda185ef3 | record input (double_dragon) |

## dynamite_dan - `dynamite_dan/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| dynamite_dan.z80 | 3470d12b21edb24d6b665dfac5e8d84d | record input (dynamite_dan) |
| n1.rzx | 55dd68308812cf2490e6e15330e81b79 | record input (dynamite_dan) |
| t1.rzx | f11c4b5902bfd78eb20b7515db1d9d29 | record input (dynamite_dan) |

## dynamite_dan_2 - `dynamite_dan_2/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Dynamite Dan II - Dr. Blitzen and the Islands of Arcanum (1986)(Mirrorsoft).tzx | c9485e5da096085181c8a7b77e6c0d39 | not a recording: the TOSEC tape, the .nxc target (TAP1 from it with dynamite_dan_2.z80 as the start; the loading picture at offset 652) |
| dynamite_dan_2.pok | a24210c43bf12f2f11b835b4146825a9 | the archive .pok (12 entries), each checked against this release's code (games/dynamite_dan_2.md Cheats) |
| dynamite_dan_2.rzx | 5843f6b67ce96762d15b4420d0136506 | record input (dynamite_dan_2) |
| dynamite_dan_2.z80 | f2e0362acd3fc5df433c4de7c80ece22 | dynamitedan2-start.z80: the title, PC in the ROM BEEPER called by the game's sound player; the TOSEC TZX's code block in 38,893 of 38,910 bytes (the other 17 ar |
| dynamite_dan_2_nxc.pok | 921557f0d3ef03d99af894684d57edcb | not a recording: the 8 menu cheats with their original bytes (5 archive entries as published, 2 replaced by targeted jumps, Super jump new) |

## everyones_a_wally_updated - `everyones_a_wally/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| wallyrzx.rzx | 72c7d1f6c99407bc21d892d423e89964 | record input (everyones_a_wally_updated) |

## exolon - `exolon/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| EXOLON.scr | e57f1a46fed24dfb566ff09f95e64a38 | record input (exolon) |
| colour-source.256 | 7c7348250d324c2a4211236414e1dbd4 | record input (exolon) |
| exolon.z80 | 87515df87645c4179a9ef90663774c7f | record input (exolon) |
| exolon_lifecycle.rzx | d1781eec03758e9eb889492761594545 | record input (exolon) |
| exolon_moving.rzx | 1d0d19f70a770ecf7da7cdb76631f97d | record input (exolon) |
| source-palette.pal | b095dc99a047bab844b87b06657b0a7a | record input (exolon) |

## fantasy_world_dizzy - `fantasy_world_dizzy/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Dizzy 3 - Fantasy World Dizzy (1989)(Code Masters)(128K)[a2][a2].z80 | 2f84d85c52046a8b7a2ec6f2ebd415bc | record input (fantasy_world_dizzy) |
| fwd128_walk1.rzx | 2ea8320807e3cf4be249466615a71b70 | record input (fantasy_world_dizzy) |
| fwd128_walk2.rzx | 0569e9599e83d7d6dfc935e798b88771 | record input (fantasy_world_dizzy) |
| fwd128_walk3.rzx | 9ac08c47f585a31db23d38964a41057b | record input (fantasy_world_dizzy) |

## father_christmas - `father_christmas/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| deep1.rzx | 6dc6434bc006cb0a9e1f71393e164500 | record input (father_christmas) |
| father_christmas.z80 | 71dd57b2ece2787dfff915bf3ba50d3f | Official Father Christmas Game, The (1989)(Alternative).z80, the 48K game stopped at its options menu with the tune playing; the archive has no 128K release. |
| full1.rzx | a26887ce8127e88b95dbc35953feda02 | record input (father_christmas) |
| full2.rzx | cca35c29a9ef5a1a33ee70bc6248bcb1 | record input (father_christmas) |
| s1.rzx | 63b831f2689f719a26e0c1e6ca59fe93 | record input (father_christmas) |

## finders_keepers - `finders_keepers/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| finders_keepers.pok | cb3a55627bde8b2732089797e8ecf0cf | not a recording: the cheats in the .nxc, each checked against this release's code |
| finders_keepers.z80 | 0244e9b61aa18d6a9f1e77d102da1ea9 | TOSEC Finders Keepers (1985)(Mastertronic)[Magic Knight 1].z80, the 48K game (same file) |
| fk_rooms.rzx | 77b308d34cd1027d4f95f825abd3caba | record input (finders_keepers) |
| fk_s1.rzx | 25f65d59dbc2da108f436471ae8a4651 | record input (finders_keepers) |
| fk_s2.rzx | eee69339117239f63d25eed54cdc8b31 | record input (finders_keepers) |
| fk_s3.rzx | 221cac9f20119f7f401b8fee6e911599 | record input (finders_keepers) |

## firelord - `firelord/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| FIRELORDENDING1.RZX | e9518e7ceafdaecf5d638f2b0001648b | record input (firelord) |
| FIRELORDENDING2.RZX | 5a4b805b81f727961beb5856029f37b7 | record input (firelord) |
| FIRELORD_FIRST.RZX | a7c8487af6472e9c8d2839203e94acd5 | record input (firelord) |
| Firelord (1986)(Hewson Consultants).pok | 28bfad581eab1a5480308926daff50b6 | record input (firelord) |
| Firelord (1986)(Hewson Consultants).tap | b4a945e13e2f86e29bc523428820fc66 | record input (firelord) |
| Firelord (1986)(Hewson Consultants).z80 | 2c034bd9fe180798fb26fcfca3da0c18 | record input (firelord) |
| firelord-candidates.pok | aefe04e6c3622704cdfceb90311c1827 | record input (firelord) |
| firelord-charm-hint.rzx | 96809b6122c3d7a40c4b0a978ae6cd7e | record input (firelord) |
| firelord-magic-place.rzx | 7b9e91124bcd4ea7d270d344c4c3686f | record input (firelord) |
| firelord-tape-play.rzx | f6b3d4febce3061ba52bc3cccf5cc17d | record input (firelord) |
| firelord-tape-start.z80 | e5d6ace5bf589a84ad8af4fce195302a | record input (firelord) |
| firelord-trial-play.rzx | 9709eabdb3f68c480ebf4b0d483155ba | record input (firelord) |
| firelord-trial.rzx | 8a9e1d1544f468fa60a0712fce8eb587 | record input (firelord) |
| firelord.scr | 1250ad77d50b6ba1f601d4d431b438aa | record input (firelord) |
| firelord.z80 | f0286cf8a9ff67e1cf6dbfbfea5a35ac | record input (firelord) |

## flying_shark - `flying_shark/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| deep1.rzx | de807e87a8ebac5b2fb29163894b4b98 | record input (flying_shark) |
| flying_shark.z80 | c545645a8688f24428492937125fbfcd | Flying Shark (1987)(Firebird).z80, the 48K loader snapshot at its PAUSE 0 with the game packed and the real loading screen shown; the archive has no 128K releas |
| full1.rzx | 14d881f9e88e7ffc730b0267008fb71c | record input (flying_shark) |
| s1.rzx | 4a09a43c5417063f204a9fd74c2a7f25 | record input (flying_shark) |

## game_over - `game_over/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Game Over (Part 1) (English).256 | a09c38625d29b755c1234700943bf703 | record input (game_over) |
| Game Over (Part 2) (English).256 | e15865a5b8ea0fab3c56ddc43effc1af | record input (game_over) |
| game_over.z80 | e1c2ff3cfbd4f6f5a84034d57b666acf | Game Over (1987)(Imagine)(128K)[re-release].z80, the 128K re-release: both worlds in one snapshot, AY music. |
| game_over_loading.scr | 3cdb0cbbd8b15c7eae4c3d52b7f6b4b5 | record input (game_over) |
| play.rzx | 357694c819a45c29cca70a957d9ffb7a | record input (game_over) |
| unlock.rzx | 8cad9cc1ca0e9718679b8df8874f5f2b | record input (game_over) |
| w1b.rzx | 03f2ef0dad9137d1d90c091742b966de | record input (game_over) |
| w1full.rzx | 79fa16a66c92698910c0b99130538917 | record input (game_over) |
| w2full.rzx | 2f664cc96b00ddf3dac224aaa6016d84 | record input (game_over) |
| walk.rzx | 7c319ec6ee3650814f7500ebd44c009a | record input (game_over) |

## gauntlet, gauntlet_tape - `gauntlet/` (files the toolkit records name, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Gauntlet (1986)(US Gold)(Side A).tzx | 51cc150a2cf4db091f61764d1156110e | record input (gauntlet_tape) |
| Gauntlet (1986)(US Gold)(Side B).tzx | 2c64dd178f2dab735f002f066cdba2ca | record input (gauntlet_tape) |
| gauntlet_colours.json | fde153bd0cc9b6f875b6e9fabc2f45a1 | record input (gauntlet) |
| gauntlet_p1.rzx | d233f99220810698919fea1125b3c21f | record input (gauntlet) |
| gauntlet_p1.z80 | b665f16dee469ee766a4ebccdccc03f6 | The rzxarchive's recording of the tape's first level block (Gauntlet RZX/Loading Blocks/1.rzx, SPIN 0.5, a 128K snapshot inside), cut at frame 1501: level 1 in  |
| gauntlet_start.rzx | cdc7deee85d5d1f91042c2ddf2e76600 | record input (gauntlet_tape) |
| gauntlet_start.z80 | 596acf039452f18c2b052671886279bf | The rzxarchive's Main Title.rzx (a 128K snapshot inside: the tape's front end loaded, the main game not yet), cut at frame 72: its "stop tape and press space" a |

## ghosts_n_goblins - `ghosts_n_goblins/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| c0.rzx | d084850ff6f30fb556ea20e98fd1fd4d | record input (ghosts_n_goblins) |
| c10.rzx | 42d602dadef75d3bf5cbd622a965828d | record input (ghosts_n_goblins) |
| c2.rzx | 68327e074a999bd6743931cbd8300b4d | record input (ghosts_n_goblins) |
| c4.rzx | 01e8345a498a3d04010da94fe3f727fe | record input (ghosts_n_goblins) |
| c6.rzx | 73f4c9ac745a18b4cb01757e8368800a | record input (ghosts_n_goblins) |
| c8.rzx | 8215dbe936fa91f5e4a3d5a07e3e2a20 | record input (ghosts_n_goblins) |
| ghosts_n_goblins.z80 | 23d69f517506104c36ba429cb2148fa5 | record input (ghosts_n_goblins) |
| ghosts_n_goblins_loading.scr | 1877b4a11a3d964fc2df2e76bebf8c42 | record input (ghosts_n_goblins) |
| n1.rzx | 5736dfb21cc73cb00679447f6526094f | record input (ghosts_n_goblins) |
| n2.rzx | 37fa00cab6a4c003b0ae65f1794e0d91 | record input (ghosts_n_goblins) |

## gryzor - `gryzor/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Gryzor (1987)(Ocean)[128K].tap | e106c1e64aaf60efbcfec40e35617f21 | record input (gryzor) |
| Gryzor_1987_Ocean_Software.dsk | 4a27e83a02039014fda1552c3c53e932 | record input (gryzor) |
| c1.rzx | d0108afb83091d38879e88035c02a7da | record input (gryzor) |
| c2.rzx | 6b28d0e61c7dc9d98657d8534026b7c1 | record input (gryzor) |
| c3.rzx | 0397361333782305c0d856d54817c262 | record input (gryzor) |
| gryzor.z80 | fdab5fb61b2cb01ce38edcfa85ea9e80 | record input (gryzor) |
| n2.rzx | a0458e0b8cefd70f9f42ccd69eaf7b6e | record input (gryzor) |
| n3.rzx | 27dd03cde109598268e0698aae17d789 | record input (gryzor) |

## gunfright - `gunfright/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| duel-trigger.rzx | bf4a5999c6132d683d74dc37fecc6215 | record input (gunfright) |
| gunfright.tap | 374e052c7b423e12e3d68f701fa2f5e7 | record input (gunfright) |
| gunfright.z80 | 0cd9e86a2c6c7afa22025f8d593af093 | Gunfright (1985)(Ultimate Play The Game).z80, the original 48K release (stopped in its BASIC loader). |
| town.rzx | 0846333e993b8d8bc837dc9d4b499a06 | record input (gunfright) |

## gunrunner - `gunrunner/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| a1.rzx | 5ad71428de913c81856e291b68f0f96e | record input (gunrunner) |
| gunrunner.256 | 63866a2bdf48934940a486c7d5996c9d | record input (gunrunner) |
| gunrunner.z80 | c9d8ff6b87d413df486a42c988c7079e | Gunrunner (1987)(Hewson Consultants).z80, the 48K game; the published patch's target. |
| gunrunner_loading.scr | 0e91e97044f364484428d4db07b3db98 | record input (gunrunner) |
| gunrunner_palette.json | cc822d044ec89ffcffbfb3a122f4d088 | record input (gunrunner) |
| lv9.rzx | 911a2d343caedcf3bdbc3313f255f1d1 | record input (gunrunner) |

## head_over_heels - `head_over_heels/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| colours.bin | 8ea81c8ac06f2d4369e230760449f5ab | record input (head_over_heels), new for 2.0: a colour for each dot of the drawings |
| dark_dots.txt | a24df3f1ef14ef48efb9753449e3699b | record input (head_over_heels), 2.0: the dark dots that take a colour |
| head_over_heels.scr | 9ce8b2d53cd49ed8341a39a8de6c2e1c | record input (head_over_heels) |
| head_over_heels.z80 | 757bbabf443a643cbe376ebfb11baa79 | record input (head_over_heels) |
| head_over_heels_death.rzx | c7f8d7457c8adbf0a27af9b558b64298 | record input (head_over_heels) |
| head_over_heels_game_over.rzx | 1e4c07e1a6083f9cda747d97aeffd85f | record input (head_over_heels) |
| head_over_heels_walk.rzx | 08552b0445b2658eb16e50a99e4e0bce | record input (head_over_heels) |
| head_over_heels_st.ymt | f691ea8238eab9939441ae7cedd2af71 | record input (head_over_heels), 2.0: the Atari ST version's two tunes (Keith Tinman) |
| palette.bin | c316e0db4283eb3f004454c7a1126de2 | record input (head_over_heels), new for 2.0: ten palettes, eight for rooms and two for pages |

## heartbroken - `heartbroken/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Heartbroken (1989)(Atlantis Software).tap | 7d3b5f6c8fefaa84eba29cfb6b1cc2b5 | record input (heartbroken) |
| contact-start.z80 | 5f07db198d052f30a94915e96872125d | record input (heartbroken) |
| contact.rzx | 3770ffc116a7d2a5a63e04277e2036cc | record input (heartbroken) |
| heartbroken-checked.pok | a8ab6b29593c5079bd0cfd6620ad8a13 | record input (heartbroken) |
| heartbroken.rzx | f211b806481ce52d8acc31d99ea8fb2c | record input (heartbroken) |
| heartbroken.z80 | eabd89a2fd007bccfd3dddb7aecf558b | record input (heartbroken) |
| overspec-classic.zip | a16c6d201023531d33164727edf8d80b | record input (heartbroken) |

## heartland - `heartland/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| heartR_1.rzx | 9ed29f0cccd2dd137e5c22f6a0cdcb33 | record input (heartland) |
| heartR_2.rzx | 841ae9ba10437f2ba24838d80f01d422 | record input (heartland) |
| heartR_3.rzx | 6772e251d73d2a2a38f915adf7f07dab | record input (heartland) |
| heartR_4.rzx | a315cb3f4f140f1b4a4954a0275b1605 | record input (heartland) |
| heartR_5.rzx | edec13dbf45bf4075e3629c3c8afa056 | record input (heartland) |
| heartR_6.rzx | 43916e9acc1857033ca5b0418ac7871c | record input (heartland) |
| heart_h1.rzx | 0a9d5e28d8f7981521fdbf5952eab281 | record input (heartland) |
| heartland.z80 | 07bfa8f74d60a53ab64e5b092ffd6cca | record input (heartland) |

## highway_encounter - `highway_encounter/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| HIGHWAY.scr | be406c30814d5149a1b9053be25a8d58 | record input (highway_encounter) |
| colour-source.256 | f2fb116ed79269c2412f210edc45675f | record input (highway_encounter) |
| highway_collision_route.rzx | ed4388a5a36721310f21a2b78a8b15b4 | record input (highway_encounter) |
| highway_continuous1.rzx | e80c9b1f6a3492e62290342e445cebb1 | record input (highway_encounter) |
| highway_demo.rzx | af345bc576fdd54d4c740a190cdc2c98 | record input (highway_encounter) |
| highway_encounter.z80 | ecfe7da10ba9aa395ae54c44301be1af | record input (highway_encounter) |
| source-palette.pal | b095dc99a047bab844b87b06657b0a7a | record input (highway_encounter) |

## hysteria - `hysteria/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Hysteria (1987)(Software Projects).pok | e2ba5d1340766664a68088062ae3a08f | record input (hysteria) |
| Hysteria (1987)(Software Projects).tap | 7356a290783e96a906d0b6df9e1880bb | record input (hysteria) |
| Hysteria (1987)(Software Projects).z80 | 744a9304515fb959cc2cc2abdef7eb80 | record input (hysteria) |
| hysteria-loading.scr | 4bb503bcb4a1c1f5ee5b2492524fd7e8 | record input (hysteria) |
| hysteria-start.z80 | d498c9919a8350d1f47d7034c0b829fc | record input (hysteria) |
| hysteria.rzx | 25be58fa3a156f510777efab7cfddba2 | record input (hysteria) |

## ikari_warriors - `ikari_warriors/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| ik_2p.rzx | ae13f910692376158e218a6623ccaf3b | record input (ikari_warriors) |
| ik_2pw.rzx | 08f44dc34a3407b9ce5beb103b4de5c8 | record input (ikari_warriors) |
| ik_att.rzx | b946a703910347ec2751de4d99f2a26c | record input (ikari_warriors) |
| ik_bot2_1.rzx | d7161332ec81549162a5895f13d071d5 | record input (ikari_warriors) |
| ik_cheat1.rzx | 856299605798df587b18624efd579a09 | record input (ikari_warriors) |
| ik_gameover.rzx | 00ed15d1e411c4d98d4ce1b47afdf594 | record input (ikari_warriors) |
| ik_play1.rzx | aa9446c86c779acce7069ce72f60ede7 | record input (ikari_warriors) |
| ik_tank.rzx | f8d67aa1a577e5eb87db89cc51dc737c | record input (ikari_warriors) |

## incredible_shrinking_fireman-add-OPUS - `incredible_shrinking_fireman-add-OPUS/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| incrediblefireman.rzx | 8154d148d90b0f3cc94229bc143bac68 | record input (incredible_shrinking_fireman-add-OPUS) |

## movie - `input/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| movie-loading.scr | b7677ca3f0e7b857d0f95a30feb3a4f5 | record input (movie) |
| movie.z80 | facf9b90032759b7012abd91602b4b45 | record input (movie) |

## into_the_eagles_nest - `into_the_eagles_nest/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| c1.rzx | ebe7acb74310153bace228b2ba57f9c9 | record input (into_the_eagles_nest) |
| f0.rzx | 85c582fcc5bd2419b2b95bf791fca98d | record input (into_the_eagles_nest) |
| f2.rzx | fe60ab0568c516a9ffa3bd2bf0fef982 | record input (into_the_eagles_nest) |
| f4.rzx | a7dd65fc73cc3317094da6c0c1d5bfbf | record input (into_the_eagles_nest) |
| f6.rzx | 1cc4bcb8d72d1e64554356419b72577a | record input (into_the_eagles_nest) |
| into_the_eagles_nest.z80 | 0566e3b37d49c6fa6f62e81eb883ad0c | Into the Eagle's Nest (1987)(Pandora)(128K)[a][a].z80, the 128K dump already at its menu (the plain (128K) dump stops in 128K BASIC). |
| into_the_eagles_nest_colours.bin | ebb3a64e09f87a700584b7981a8c2f3d | record input (into_the_eagles_nest) |
| into_the_eagles_nest_loading.scr | e06b6a4d45527eeddf7d53a10ce825d6 | record input (into_the_eagles_nest) |
| p1.rzx | d0984e56652467f1a7607a44ba518546 | record input (into_the_eagles_nest) |

## jack_the_nipper - `jack_the_nipper/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| jack_the_nipper.pok | 0ab81024d52ec7f4c108c6788d9239b8 | the cheats checked against the code: Immunity 44285 = 58 (the archive's); Infinite lives 43516 = 24, 43517 = 35 (ours: JR over the decrement and the lives redra |
| jack_the_nipper.z80 | 4c5398b8bcfd88ebd83656f01c3aca21 | TOSEC Jack the Nipper (1986)(Gremlin Graphics Software)[a].z80: 48K, in game |
| jacknipper.rzx | 82d55e2ddfb90e988fccc3cfbd94611d | record input (jack_the_nipper) |

## jack_the_nipper_2 - `jack_the_nipper_2/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| jack_the_nipper_2.pok | 3fa5c8d8a023a216fc5f89a93fdb680f | the cheats checked against the code: Infinite lives 43251 = 0, Infinite ammo 38306 = 0 (the archive's); Immunity 43219 = 201 (ours: RET after the death routine  |
| jack_the_nipper_2.z80 | 6f5d708c439f3356a930ea4f176a0c8f | TOSEC Jack the Nipper II - In Coconut Capers (1987)(Gremlin Graphics Software)[a].z80: 48K, in game |
| jacknipper2.rzx | 5b8cd64db568ec3bccd77e7efbacd6b9 | record input (jack_the_nipper_2) |

## jet_set_willy - `jet_set_willy/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| jet_set_willy.z80 | a4963e747af1145fe0f2710da592abc6 | record input (jet_set_willy) |
| jsw_idle.rzx | 35c93f0bfb094dcead7eda7a5374cb05 | record input (jet_set_willy) |
| jsw_play1.rzx | cb89e62430891efa2291e2cc3ef37d0c | record input (jet_set_willy) |
| jsw_rope.rzx | e60ac37dd32da84ba2cacef7aa5100db | record input (jet_set_willy) |

## jillys_farm - `jillys_farm/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| a1.rzx | 1726ce9df506ad1b589ac574951ecfac | record input (jillys_farm) |
| editor.rzx | 542a7b86b88cf0304d4bcc2cff39462a | record input (jillys_farm) |
| editor2.rzx | 694c4de9313371bc46b99a85aa266a13 | record input (jillys_farm) |
| jillys_farm.256 | 34a22ecc05c805464303e7e0f49db611 | record input (jillys_farm) |
| jillys_farm.tap | 86a5e1dc43e4cfe45582e91eb7cd1cf3 | record input (jillys_farm) |
| jillys_farm.z80 | 34e23d4a382e4187de49eb77a33a4758 | Derived start state: Jilly's Farm Volume 1 - SokoBAArn! (2017)(Bob's Stuff).tap (MD5 86a5e1dc) loaded by SkoolKit's tap2sna to the game's USR 33280 (games/jilly |
| jillys_farm_loading.scr | 8a2b35914b9d038f27443578bb999475 | record input (jillys_farm) |
| jillys_farm_palette.json | cc822d044ec89ffcffbfb3a122f4d088 | record input (jillys_farm) |
| levels.rzx | dd7c9e3e8cce92d03396bb1008f4b6b4 | record input (jillys_farm) |

## knight_lore - `knight_lore/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| knight_lore.z80 | af32432ce87b3b094fadfe379f3abe1d | Archive bootstrap of Knight Lore (1984)(Ultimate Play The Game).z80 (MD5 0f2006bf897b786f48e8dd3d68924046); the pilot's work/bootstrap.py reproduces it. |

## knight_tyme - `knight_tyme/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| kt_cmds.rzx | e6477aaaca1122d281ae6b5b24b73c36 | record input (knight_tyme) |
| kt_over.rzx | 8484e46662805162d6b34a2d2094702a | record input (knight_tyme) |
| kt_rooms.rzx | c326031537b36a0999f853ea74a59c8f | record input (knight_tyme) |
| kt_t1.rzx | 71bd4d94e1f66b6c05901e5757e77713 | record input (knight_tyme) |

## kosmos - `kosmos/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Kosmos (1989)(Atlantis Software).pok | 124d9626a7d2fcd398f330ecd395cff2 | record input (kosmos) |
| Kosmos (1989)(Atlantis Software).tap | 233daab99713289f0edd132c36a74481 | record input (kosmos) |
| Kosmos (1989)(Atlantis Software).tzx | 7a0d70c3f3800685944e4ba1fab0603c | record input (kosmos) |
| Kosmos (1989)(Atlantis Software).z80 | 6a31ea3298d9bd29b14220e631e60811 | record input (kosmos) |
| checked-trainers.pok | ad23e174924d7c0a6996b6becef0c7c6 | record input (kosmos) |
| flash.rzx | 19dad2f81957447e717bd31879463dd0 | record input (kosmos) |
| flash.z80 | 324a587a488e680c57298e7cbe577dd8 | record input (kosmos) |
| keyboard.rzx | 75995f987c7530b4d5cdc684013e7873 | record input (kosmos) |
| keyboard.z80 | 0ce0aba1862d673ecc0dd20fea2f442d | record input (kosmos) |
| kosmos.rzx | add63143106412390bc7d3de3328620e | record input (kosmos) |
| kosmos.z80 | 1f0cfabc02d5dbc6d6be1a79c54ca442 | record input (kosmos) |
| loading.scr | 308453ff92b8636d8dd02730d8f364b0 | record input (kosmos) |
| overspec-classic.zip | a16c6d201023531d33164727edf8d80b | record input (kosmos) |

## lode_runner - `lode_runner/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| LODERUNN.B00 | e1d2e9e10741069bdc91dd3e8fdf84b5 | record input (lode_runner) |
| LODERUNN.rzx | d491e25234e137d244121ba656f310c7 | record input (lode_runner) |
| Lode Runner (1984)(Software Projects)(128K).tzx | 0a3275c42d414200d1bb12a3c653873a | record input (lode_runner) |
| Lode Runner (1984)(Software Projects)(128K).z80 | 41360f6c33e7a02ca6450881cb385ade | record input (lode_runner) |
| lr128_lc1.rzx | 79a3a927cc0fc3012e83f53f77d5101d | record input (lode_runner) |
| lr128_paths1.rzx | 68c2e38d16390e073643b9c5e77637cc | record input (lode_runner) |
| lr128_trap12.rzx | d2f3b75f743f236a5096ea616b96aea2 | record input (lode_runner) |
| lr128_trap14.rzx | b77522111ee1ca126d23fffa87bc53b0 | record input (lode_runner) |
| lr128_trap16.rzx | 50647481fe0ef1ff25a3e80c29dfdc01 | record input (lode_runner) |
| spec256-palette.pal | b095dc99a047bab844b87b06657b0a7a | record input (lode_runner) |

## lunar_jetman - `lunar_jetman/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Jetpac.256 | 95d29dd6fb1cbbb5c04e734ced59f73a | not a recording: the Spec256 Jetpac conversion, source of Jetman's Enhanced suit |
| p1.rzx | 11d459e3c9bf5c5903e46cce9faaf412 | record input (lunar_jetman) |
| p2.rzx | 771af9512d0f03138e8abec05440502f | record input (lunar_jetman) |
| p3.rzx | f2046105a166fe0cfdf8fbc12cc3b681 | record input (lunar_jetman) |

## mad_mix_2 - `mad_mix_2/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| a1.rzx | 8b631bfc098fad13291dae5f2bd351df | record input (mad_mix_2) |
| a2.rzx | ac54b017f88493b810156b31dcdd0a1f | record input (mad_mix_2) |
| fx1.rzx | 900625afa8063d78dbe2899b4a412ea0 | record input (mad_mix_2) |
| mad_mix_2.z80 | f5f5262f7a41d3c55408b45878c31d00 | Mad Mix 2 - en el Castillo de los Fantasmas (1990)(Topo Soft)(128K)(ES).z80, the 128K release, AY music. |
| mad_mix_2_enhanced.bin | d37c129e6ec91774f93ce6a7cfc4f804 | record input (mad_mix_2) |
| mad_mix_2_loading.scr | c551765e986c0fa8c51b967bee022e58 | record input (mad_mix_2) |
| stg.rzx | 5313b06c286b8f115e7e871f77d73dcf | record input (mad_mix_2) |

## magicland_dizzy - `magicland_dizzy/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Dizzy 4 - Magicland Dizzy (1990)(Code Masters)(128K).z80 | 7ebfab28186697409f9026b552ccbf84 | record input (magicland_dizzy) |
| ml128_walk1.rzx | 6b75099b4b6c682d8a5af7008741c751 | record input (magicland_dizzy) |
| ml128_walk2.rzx | e1b46f7a48c424a87739f834ace862ee | record input (magicland_dizzy) |
| ml128_walk3.rzx | 577ac3970ed3e1249e299e04969955f8 | record input (magicland_dizzy) |

## manic_miner - `manic_miner/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| manic_miner.z80 | d8face31a18a9543b093443b6f115f84 | record input (manic_miner) |
| mm_bot.rzx | 3bef95414dc109e99e6699e8c184a1b9 | record input (manic_miner) |
| mm_demo.rzx | 42bb30ecb3cd3392eccdd0ef868eb5aa | record input (manic_miner) |
| mm_kong.rzx | a65d04f1b015eba729fe3c196f587b80 | record input (manic_miner) |
| mm_play1.rzx | 3b7d23ae550ec0186c328703d2dc7492 | record input (manic_miner) |

## martianoids - `martianoids/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| martianoids.tap | 136c04825eab6559ea001dadfcf6b832 | record input (martianoids) |
| martianoids.z80 | 5df07fbd5dabdcb9a909b86cf690a4e8 | record input (martianoids) |
| original-continuous.rzx | 83ea476571bebcf1aa4be185a8b66e96 | record input (martianoids) |

## match_day - `match_day/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Match_Day_1985_Ocean.rzx | 79427a4aa442948ff7d8f6f15e178512 | record input (match_day) |
| Match_Day_spectrumcomputing.rzx | 04fd855b05d1849c117a91ee1199b9a3 | record input (match_day) |

## match_day_2 - `match_day_2/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Match Day II (1987)(Ocean).tap | 5bc9cf45db398bbaaf94425bad836668 | not a recording: the Ocean original (= the 2011 Super Collection .Tap), the .nxc target; the SCREEN$ data at offset 194 |
| match_day_2.pok | 54c144772c4c35b2e88f1e31ad10321b | the archive .pok (2 entries), both wrong as published: fixed in match_day_2_nxc.pok (games/match_day_2.md Cheats) |
| match_day_2.z80 | 632999640fb999ab04a9326708117487 | tap2sna.py --start 41052 of the Ocean .tap: the tape loaded, PC at RANDOMIZE USR 41052 (the game builds its player graphics after the joystick menu); the .nxc s |
| match_day_2_boot.rzx | 0de92feaca154b1a805fe7b66a585444 | record input (match_day_2) |
| match_day_2_cup_league.rzx | 88e6d05083913ac5b7d3fa7c2b6d16e7 | record input (match_day_2) |
| match_day_2_nxc.pok | b589934c58703402dd01595b4f7bee0e | not a recording: the menu's 3 cheats with their original bytes (2 archive entries fixed, Clock stopped new) |
| match_day_2_twin_pause.rzx | a5ea6331f0c93da57422287240369a5e | record input (match_day_2) |
| matchdy2-start.z80 | 6d127f31304ee4cc720fbcdbc64c873a | not a recording: the stage 0 start (the options menu), the other recordings' start and the atlas source (graphics built, keepers facing as at flag 0xB0AF = 0xFF |
| matchdy2.rzx | 0a5f59468ee3e15ddebf7259bb3a9a8d | record input (match_day_2) |

## midnight_resistance - `midnight_resistance/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Midnight_Resistance_1990_Ocean_128K.rzx | b75ecd5f60c3ec67fe463a0aa606f6a1 | record input (midnight_resistance) |
| Midnight_Resistance_1990_Ocean_128K_V2RZX.rzx | 3e0fa52ae2fbf9fbae62cebb70b83190 | record input (midnight_resistance) |

## moley_christmas - `moley_christmas/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Moley Christmas (1987)(Gremlin Graphics Software - Your Sinclair).z80 | 3a40c5f27fb88a7f36553d75e059d732 | TOSEC covertape snapshot (clean: DEC (HL) at 38302 and 38352). The earlier copy was a poked tape ("pokebyrudy", NOP at 38302). |
| Moley Christmas.pok | f4826f24d48f3844275f3522735d873f | record input (moley_christmas) |
| moley-clean.rzx | e8d8c72bee4d869561bb63ef8d8e09af | record input (moley_christmas) |
| moley_loading.scr | b4b6127c7c6a9bdf8a57ad81ff5d686d | record input (moley_christmas) |
| ordinary-trainer-0-clean.rzx | 2954db387a88ccb170a17cf105aff726 | record input (moley_christmas) |
| ordinary-trainer-1.rzx | fdef6415126b1d710719dbe234fc942f | record input (moley_christmas) |
| trap-trainer-0-clean.rzx | 20b19e49ba27f8902ee33e6e32e7d6f4 | record input (moley_christmas) |
| trap-trainer-1.rzx | 7f70d1b69ed31bc687b9ab5452bf8d54 | record input (moley_christmas) |

## monty_is_innocent - `monty_is_innocent/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| monty_is_innocent.pok | 3a1026226b409b15ddcc2f53bf5e454a | not a recording: the archive's two cheats (Infinite lives 56473, Immunity 56440), each checked against the code, for the .nxc |
| monty_is_innocent.z80 | cc90fbe7e7b6568e5f9d00c3226f215b | TOSEC Monty is Innocent (1985)(Gremlin Graphics Software).z80: the 48K game running (PC in ROM BEEPER, its tune) |
| montyinnocent.rzx | 6aa90ef3bfe1c294c816ca83aa62d1ec | record input (monty_is_innocent) |

## monty_on_the_run - `monty_on_the_run/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| monty_on_the_run.pok | a27db54a2224cf75a8e39405120799f1 | not a recording: the archive's cheats; four in the .nxc, each checked against this release's code |
| monty_on_the_run.z80 | 0acdc707ef4cf3b4aaf94316bd0f285c | TOSEC Monty on the Run (1985)(Gremlin Graphics Software).z80, the 48K game, as the published patch targets |
| montyontherun.rzx | 0e5f4e0a37671702741dce80edac3dd5 | record input (monty_on_the_run) |

## nemesis_the_warlock - `nemesis_the_warlock/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| nemesis_the_warlock.rzx | c46e94525128df6f98993f0ebde5c49c | record input (nemesis_the_warlock) |

## new_zealand_story - `new_zealand_story/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| New Zealand Story, The (1989)(Ocean)(48K-128K)(Side B).tzx | f1c1ee16beacf5c9b4ef19c5b539765e | record input (new_zealand_story) |
| New Zealand Story, The (1989)(Ocean)(48K-128K).tap | d5f47d90cbfbed45a4da7bf86637dfd3 | record input (new_zealand_story) |
| New Zealand Story, The (1989)(Ocean)(48K-128K).tzx | b0711e0daa7e1906e641ecfe513a0c7e | record input (new_zealand_story) |
| new_zealand_story.z80 | 737d576c8cd067fbeded45de1dbc208f | record input (new_zealand_story) |
| nzs_boss_lv11.sna | 048051f561f7997b4ca07cc3bc91be50 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, the boss level 11 |
| nzs_boss_lv15.sna | 3a88f62367044ed767fdb92da70d8dca | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, the boss level 15 |
| nzs_boss_lv16.sna | 96d6a6cc2fca74ed0c11f4073caf2ed5 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, the boss level 16 |
| nzs_boss_lv20.sna | 96137abaa382d24cd4db124b41eb491c | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, the boss level 20 |
| nzs_boss_lv3.sna | 6827dd057cb46f05a712be7468e4e3fe | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, the boss level 3 |
| nzs_boss_lv7.sna | b49ca8247e2ccb2680915c5cbef4fe80 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, the boss level 7 |
| nzs_n1_s03000.sna | 0cb314fa6bc57f77f6ae33d13d73a879 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 1 in play |
| nzs_n1_s04200.sna | 739c0390272c2834066c29bb50d20515 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 1 in play |
| nzs_n1_s06000.sna | 6356b34c39dcb75445b451b1fe9cb17e | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 1 in play |
| nzs_n2_s02700.sna | 1cce0827b3ab519e9935154bb8ba32e7 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 2 in play |
| nzs_n2_s05400.sna | d0516a17b734a3c1309932d22b1107d4 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 2 in play |
| nzs_n3_s03300.sna | 6d514402fcd62125b805c261e532b162 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 3 in play |
| nzs_n3_s06300.sna | df75e01f0adabdb1e4e6485d34b992a2 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 3 in play |
| nzs_n4_s02700.sna | 46e13cdf8db64fd97c8bd287be2aad5a | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 4 in play |
| nzs_n4_s06000.sna | 4e066eee49372f7fd4d76c5125f1b11a | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 4 in play |
| nzs_n5_s02700.sna | 6f8fcf0318d82e75bd898a328f643fdc | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 5 in play |
| nzs_n5_s06000.sna | 6c22648b992bc2139dce57cfc61ee613 | verify input (new_zealand_story), added 2026-12-16 for 1.7: a start state of the replay proof, world 5 in play |

## nightshade - `nightshade/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| a1.rzx | bff8d8a4c819f9714a68c6213d7df88b | record input (nightshade) |
| a2.rzx | 564cd4d483a8fc4e318a5f55fbc5123e | record input (nightshade) |
| rec1.rzx | 1917b7f9e3de5f56b96c84d7b216a9c6 | record input (nightshade) |
| rec2.rzx | 4a8df473b12443ef0a01b6db39fe987e | record input (nightshade) |

## nodes_of_yesod - `nodes_of_yesod/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| nodes_of_yesod.z80 | 4dd5e967592f0eabd20f113cb64f740e | record input (nodes_of_yesod) |
| nodes_of_yesod_loading.scr | 3afc516842c5c51bc082ac7eb1847221 | record input (nodes_of_yesod) |

## north_star - `north_star/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| North Star (1988)(Gremlin Graphics Software).z80 | d3b9ee33a44caecfdbd50334b7d3bfda | record input (north_star) |
| north_star.scr | c65a36e6de854e30e0f454e1723cacda | record input (north_star) |
| northstar-idle-start.z80 | ef68ab378bdbbb7ff454ac006355f60e | record input (north_star) |
| northstar-idle.rzx | c700f851d66d880adeb6874f3c3c5dd1 | record input (north_star) |
| northstar.rzx | d5bed9b4f4539833ef2d5c110601d94d | record input (north_star) |
| overspec-classic.zip | 5adea428b827b5caaea31e498a64571b | record input (north_star) |

## olli_and_lissa - `olli_and_lissa/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| olli_and_lissa.z80 | 5967a2ea00bd0ff5cea81778fb72eb0e | The 128K snapshot inside the rzxarchive's "Olli and Lissa no rollback" recording: the 48K game at its title. The tape: Olli & Lissa - The Ghost of Shilmoore Cas |
| olli_and_lissa_colours.json | f1109b8b68531fe0a147dd82056711cd | record input (olli_and_lissa) |
| olli_b.rzx | 857d39bc31e399802f621899de3fe4d4 | record input (olli_and_lissa) |
| olli_nr.rzx | 0818d6537491133ee3dd59fa2f7961a3 | record input (olli_and_lissa) |

## olli_and_lissa_2 - `olli_and_lissa_2/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| olli2.rzx | f765882a8dc52ce0c360d8df354f1a6b | record input (olli_and_lissa_2) |
| olli_and_lissa_2.z80 | 27523b55f786a871ba4bf7fae1be255a | The recording's own snapshot: the 48K game at its title menu, two bytes (no code) from TOSEC "Olli & Lissa II - Halloween (1987)(Silverbird Software).z80". The  |
| olli_and_lissa_2_colours.json | 9b5c1ac329cf4761fe4296f48b4b5b77 | record input (olli_and_lissa_2) |

## olli_and_lissa_3 - `olli_and_lissa_3/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| olli3_car1.rzx | b9e89b92d462963268531bbe6ecc13e2 | record input (olli_and_lissa_3) |
| olli3_car2.rzx | 96dd763d42677115cbdc320675c9e3b9 | record input (olli_and_lissa_3) |
| olli_and_lissa_3.z80 | ae77b4f151932e0228b99f6a257ea4de | TOSEC "Olli & Lissa III - The Candlelight Adventure (1989)(Codemasters).z80": the 48K game at its title menu. The tape: the same name .tap, MD5 d720d69b. |
| olli_and_lissa_3_colours.json | 239733df9a921753cd2e137c2c8cfeb1 | record input (olli_and_lissa_3) |

## pac_mania - `pac_mania/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| pac_mania.pok | 6cdf764c7aae80aee48fecfe5f7310e9 | not a recording: the five archive cheats, each tested alone on this release, values fixed, for the .nxc |
| pac_mania.z80 | e9cb908bc86661ff81732665741393cc | record input (pac_mania) |
| pm_b11.rzx | 8bc6d4b11ea67f4284a0818e35244656 | record input (pac_mania) |
| pm_b12.rzx | 5d182d4cecc0d468e69052287f872773 | record input (pac_mania) |
| pm_first.rzx | d1085f0bba37802a4b1209df81fa1801 | record input (pac_mania) |
| pm_idle.rzx | 3ad2e8684720618ebb49c9a55a703da6 | record input (pac_mania) |
| pm_l4.rzx | f6ca1e8e257f99a53fdde2da09e4ead9 | record input (pac_mania) |
| pm_l5.rzx | 2ec3290fe8eee523604b39450ad51ccf | record input (pac_mania) |
| pm_lives.rzx | 0112720b53aadc53b750780e96278137 | record input (pac_mania) |
| pm_rounds.rzx | 47dca4b8476cb9338246abc710c416f7 | record input (pac_mania) |

## page_pharaoh - `page_pharaoh/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| a1.rzx | d4bb7e7a3d22930aafcfecc3f0035d17 | record input (page_pharaoh) |
| page_pharaoh.256 | b1961046825ce0fd1ed45624d58845b7 | record input (page_pharaoh) |
| page_pharaoh.tap | 5237d25deb5ff67f461c7de61e5d2df3 | record input (page_pharaoh) |
| page_pharaoh.z80 | 5d884aa2608879727e43589dfba44bb7 | Derived start state: Page and the Curse of the Pharaoh (2015-01-23)(T.D.F. micro-visions)(48K-128K).tap (MD5 5237d25d) loaded by SkoolKit's tap2sna to the game' |
| page_pharaoh_loading.scr | 93efbf5304ce3397d0cf0c684c16ea37 | record input (page_pharaoh) |
| page_pharaoh_palette.json | cc822d044ec89ffcffbfb3a122f4d088 | record input (page_pharaoh) |
| rooms.rzx | 3687d0a1a810a7a453a29fe04df4eee0 | record input (page_pharaoh) |

## pentagram - `pentagram/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| pentagram.tap | 25a607235780039bd2133f2801a1501a | record input (pentagram) |
| pentagram.z80 | 75b969b9da612b72c7780e11a862dbdd | record input (pentagram) |
| play-26.rzx | de93ba0cff3012c1f09dc279ace8589b | record input (pentagram) |

## phantis, phantis2 - `phantis/` (files the toolkit records name, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| p1a.rzx | 5327d93143e67bb2fe8cd63ac52058d4 | record input (phantis) |
| p1b.rzx | f066cc469e9062037d09a9694b39aa0f | record input (phantis) |
| p1li.rzx | 3feb542683c37a5b49559ae4b4e93330 | record input (phantis) |
| p2a.rzx | fee72c85065f45ccb0f7ef61fdd5eda4 | record input (phantis2) |
| p2b.rzx | f3d6e34089aa03c5626a7c81be00f6f0 | record input (phantis2) |
| p2c.rzx | 3914786daf87b4da45b17d2df1a64a71 | record input (phantis2) |
| p2li.rzx | 4f2bddb7c99cd0c70a3456710a78fa16 | record input (phantis2) |
| phantis1.z80 | c39caed696ba547f693546b707c9cee8 | Game Over 2 (1988)(Dinamic)(ES)(en)(Part 1 of 2)[aka Phantis][re-release].z80, the 48K re-release, part 1. |
| phantis1_enhanced.bin | c52e55b765ce0187bd38523f3863b633 | record input (phantis) |
| phantis2.z80 | 55c89bb16ffde2f58a43ed3be7b95bcf | Game Over 2 (1988)(Dinamic)(ES)(en)(Part 2 of 2)[aka Phantis][re-release].z80, the 48K re-release, part 2. |
| phantis_loading.scr | a5ce3ee058956e3cfcdd885cb3f485af | record input (phantis) |

## platoon - `platoon/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Platoon (1988)(Ocean Software).pok | 4b8c1edad70dc362d0b4cf981ab38f2a | record input (platoon) |
| Platoon (1988)(Ocean)[128K].z80 | d797e389ac1885bda1fda3998fbacf6e | record input (platoon) |
| Platoon (1988)(Ocean)[48-128K].tzx | 83c7fc43dc36c8df4d9fd1c9fe11b716 | record input (platoon) |
| Platoon - 128k.pok | ef35ff3af726eb6121c3796adb66f900 | record input (platoon) |
| final_7c62.rzx | cc9c708dcee2d2cfbf703ec23332cf35 | record input (platoon) |
| final_7c85.rzx | 89485a5bba6b3c88f9180c56c77c5f36 | record input (platoon) |
| final_7d9a.rzx | d1485c54377446639abe2411263fbec9 | record input (platoon) |
| final_7e59.rzx | ce866f946e403fd890625e6684f761fd | record input (platoon) |
| final_7e90.rzx | fbe6df01309680b5d4898312d8236e82 | record input (platoon) |
| final_7ec7.rzx | 7138d8888265b592c64365dc35fb9f70 | record input (platoon) |
| jungle_8258.rzx | cf5680eaff4ebdb439d52d2ab2bc7ecd | record input (platoon) |
| loading.scr | fbd7815d275e476af3afa86d275f8060 | record input (platoon) |
| platoon.rzx | fa8265948008552111434ce50443e336 | record input (platoon) |
| platoon_start.z80 | 6c5cf69d1872d27b62e00b6e5d778eaf | record input (platoon) |
| status_panel.rzx | 508815428e67c95859a11818373f6f72 | record input (platoon) |
| tunnel_7c19.rzx | 2982afd3d039e3afc63be836824aa31c | record input (platoon) |

## dizzy6 - `prince_of_the_yolkfolk/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Dizzy 6 - Dizzy, Prince of the YolkFolk (1991)(Code Masters)(128K)[a][a][aka Dizzy VI - Prince of the Yolkfolk].z80 | 292c1b1ca9f78dac32045533c9ba5361 | record input (dizzy6) |
| try1.rzx | 60f0d2157d7da48e3e1b038455ebd9e8 | record input (dizzy6) |
| try2.rzx | 2bb26be393be7a1117d820513d868667 | record input (dizzy6) |
| try3.rzx | 285581685fd15c3e096e85999984b245 | record input (dizzy6) |
| yolk128_mirror1.rzx | 799703ff63220929af245dbbcf75aeea | record input (dizzy6) |
| yolk128_mirror2.rzx | 08eed9332c80ee1a05c65a9222a33195 | record input (dizzy6) |
| yolk128_walk1.rzx | c9fbe93155bdbcdd8985057c88638e12 | record input (dizzy6) |
| yolk128_walk2.rzx | 2310ad59c3765fb38bbeb2fb17705ed2 | record input (dizzy6) |
| yolk128_walk3.rzx | 2cf991742abda5d53090066658407881 | record input (dizzy6) |

## pssst - `pssst/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| enNextZX.rom | 8c34d957fb2cbbd0be423cea3b370fd5 | record input (pssst) |
| pssst.z80 | 6515eb52c5216370de6f1ef2bbcaad4c | TOSEC "Pssst (1983)(Ultimate Play The Game)[a][16K].z80": the 16K game at its menu. The tape: "Pssst (1983)(Ultimate Play The Game)[16K].tzx". |
| pssst_colours.json | 1c06a618d582446ad15cadb05471f652 | record input (pssst) |
| pssst_loading.scr | 6a50e4972029d63cea0ebbaf0b287ea0 | record input (pssst) |
| pssst_m2.rzx | 082ca95560d51b9bf46aa393aae3054c | record input (pssst) |
| pssst_m3.rzx | 29b61290f011aaa6069378d056f8955f | record input (pssst) |

## pyjamarama - `pyjamarama/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| p_o1.rzx | 0e3386311123a506eb8e94d1d65db1a8 | record input (pyjamarama) |
| p_o2.rzx | 1d913e85b3fce9bffa874d2a2505f1b3 | record input (pyjamarama) |
| p_r00.rzx | df28869e4204aa77ddfc73e8f7879951 | record input (pyjamarama) |
| p_r01.rzx | 839e37dd4a4ae223c37a9a808d81a054 | record input (pyjamarama) |
| p_r02.rzx | 7f2f0b5f72320a0fd90425b116093bb1 | record input (pyjamarama) |
| p_r03.rzx | f6820ca036475925867e9c21dd0b63b6 | record input (pyjamarama) |
| p_r04.rzx | 0fbad0e4c20301b0cd20003665d61d9d | record input (pyjamarama) |
| p_r05.rzx | 1122adf17a4f5d21b0e3312b7317f2be | record input (pyjamarama) |
| p_r06.rzx | 1215db92b885dc8eff804a6ae0266b96 | record input (pyjamarama) |
| p_r07.rzx | 69873b48939be2ee68a175c71a09c1d2 | record input (pyjamarama) |
| p_r08.rzx | 0d51ed49b40719e9b290b4a63ba9de40 | record input (pyjamarama) |
| p_r09.rzx | 70d7ddec3431e7c86fc46aba25647197 | record input (pyjamarama) |
| p_r10.rzx | e4416513833d7dda8f214ee95f200e8b | record input (pyjamarama) |
| p_r11.rzx | b1c1bb9f5232f6bfff7e3d285042100d | record input (pyjamarama) |
| p_r12.rzx | f35b497256bbf4b73b67b59daa3de733 | record input (pyjamarama) |
| p_r13.rzx | 6a333349e939a50f1792b0a6f88c8d62 | record input (pyjamarama) |
| p_r14.rzx | da7829379d8139b4d3634ecc30e2b7be | record input (pyjamarama) |
| p_r15.rzx | ddb8f14433687924568d71a5499ba396 | record input (pyjamarama) |
| p_r16.rzx | f451365a8831a3164f4e82265db044be | record input (pyjamarama) |
| p_r17.rzx | 84609ef7afd664a431e33c9979ad4fd2 | record input (pyjamarama) |
| p_r18.rzx | 17417453a6ea0a74374bc909dbaf5096 | record input (pyjamarama) |
| p_r19.rzx | 092106ac64f73fafd80e51d81a123d8d | record input (pyjamarama) |
| p_r20.rzx | 733ed47caf3e9aaaa052865d7837985f | record input (pyjamarama) |
| p_r21.rzx | e7550e4311de847292c9d4cdf8b57857 | record input (pyjamarama) |
| p_r22.rzx | 9a608d71d80a5cd828a89d7206d71c25 | record input (pyjamarama) |
| p_r23.rzx | e20df474b322deb3297573b3a3ec1115 | record input (pyjamarama) |
| p_r24.rzx | f983727ee301986fddf543f9d006ef3a | record input (pyjamarama) |
| p_r25.rzx | 4064aa8898c3ff462814b274a0fc01e9 | record input (pyjamarama) |
| p_r26.rzx | 3397bf2d0a53a365922277978846b074 | record input (pyjamarama) |
| p_r27.rzx | d255573582405ffdfc40c4c1224fc4f6 | record input (pyjamarama) |
| p_r28.rzx | 48ed8c343d2851109b6db07bf69e337f | record input (pyjamarama) |
| p_r29.rzx | e5297273a027475cb90a504c48d89c84 | record input (pyjamarama) |
| p_s0.rzx | 7f399f6f193c188304b6fa03f8224325 | record input (pyjamarama) |
| p_s1.rzx | 45c9358142fa03b15912719828369056 | record input (pyjamarama) |
| p_s10.rzx | 996526e211f39eac73b2b5e22f0090f1 | record input (pyjamarama) |
| p_s11.rzx | 11cf1580c3260548e0d0ca4d0f0189dc | record input (pyjamarama) |
| p_s12.rzx | 90e9fe76ec757a0480575a31189bca95 | record input (pyjamarama) |
| p_s13.rzx | 422976f0a4274bc16c1d5c78c155c56a | record input (pyjamarama) |
| p_s14.rzx | c3abd7bd5b66c996e095a83616d8466d | record input (pyjamarama) |
| p_s15.rzx | cd423ee5bcacf4d3c8dfde9b8dabdf7d | record input (pyjamarama) |
| p_s16.rzx | 6c783df504d50a20d8851868de662379 | record input (pyjamarama) |
| p_s17.rzx | b650508e65c3144db79f9807066f32c6 | record input (pyjamarama) |
| p_s18.rzx | de32d6425589416b4a1a8b08b3fe6d96 | record input (pyjamarama) |
| p_s19.rzx | e4c37b6c45f0efca5095919115df4329 | record input (pyjamarama) |
| p_s2.rzx | a0d4759f28a7cfdeeb27dd9061659812 | record input (pyjamarama) |
| p_s20.rzx | aad1ed9a00d22eb4c7cf518faeed8b22 | record input (pyjamarama) |
| p_s21.rzx | 9d90a9d283ce6c1bab8c4329ea9db944 | record input (pyjamarama) |
| p_s22.rzx | 40067e7417bf76d48b2c5319b4e06e7c | record input (pyjamarama) |
| p_s23.rzx | 983e3e3c206c0551b98fe2030a5c8999 | record input (pyjamarama) |
| p_s24.rzx | 3ca45f5c29b2477e52a6da7d285365f3 | record input (pyjamarama) |
| p_s25.rzx | 154c8d060aad9462bbcf8582ee15e30d | record input (pyjamarama) |
| p_s26.rzx | 724a50f6630bf58ac1b12f2c06dbcae0 | record input (pyjamarama) |
| p_s27.rzx | adfcadb849a9d8b5f454fa525e2edf47 | record input (pyjamarama) |
| p_s28.rzx | 28e8b1b9bea613cfb7ee80abcf4ccac5 | record input (pyjamarama) |
| p_s29.rzx | 9a436a51313965403df4ff5e6612a8a8 | record input (pyjamarama) |
| p_s3.rzx | ddaaec5d63a9a9f294dc9ac08c402492 | record input (pyjamarama) |
| p_s4.rzx | d1612a5c28bc927f0716db5f6a8205d8 | record input (pyjamarama) |
| p_s5.rzx | 53918e772244a9cb6a52987937ecd070 | record input (pyjamarama) |
| p_s6.rzx | ea3bc9d674c278ac7184e88ebc623be9 | record input (pyjamarama) |
| p_s7.rzx | 7709ce3f202857db456bb203b1ea3142 | record input (pyjamarama) |
| p_s8.rzx | 11089d51c6573016b1778817cda3e049 | record input (pyjamarama) |
| p_s9.rzx | 4094988c248bc6364692721111ecf05f | record input (pyjamarama) |
| pyjamarama.z80 | 1ff279754d0730e503816199ac6976f3 | record input (pyjamarama) |
| p_vg_won.rzx | 71d6cc4e47140bc02d3f5de95941906b | record input (pyjamarama), added 2026-12-03 for 1.3 (jattree/nxc#37): machine-played in the video games room behind room 21's door with Immunity and Infinite energy, all seven waves, out to room 21 (31,489 frames) |
| p_vg_lost.rzx | 9554db663fa28c13a9c696d3e8ce3574 | record input (pyjamarama), added 2026-12-03 for 1.3: the same room with no cheat, every life lost, game over, the paces screen and the title (3,232 frames) |

## rainbow, rainbow_z80n - `rainbow_islands/` (files the toolkit records name, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| leebee_ending.rzx | 85ef7d40191c957abfc7eb473acbb985 | record input (rainbow_z80n) |
| leebee_r01_island1_round1.rzx | 01b6cca0cbd9f1de98e0193adfa7e46c | record input (rainbow_z80n) |
| leebee_r04_island1_round4.rzx | 86439299b7d4cb646b8d5cda35c0227f | record input (rainbow_z80n) |
| leebee_r05_island2_round1.rzx | 84c7f6a887ed2bce611270b71be5f797 | record input (rainbow_z80n) |
| leebee_r08_island2_round4.rzx | 96694a8f7cb8a361c8de7a35e4111456 | record input (rainbow_z80n) |
| leebee_r09_island3_round1.rzx | 14ce2388bbe7f8aa6242cbe844e19215 | record input (rainbow_z80n) |
| leebee_r12_island3_round4.rzx | 1028abfe7b2161ba1b0b1c43d5d448fa | record input (rainbow_z80n) |
| leebee_r13_island4_round1.rzx | 62a14f85569e8e57b322442b8cf4518f | record input (rainbow_z80n) |
| leebee_r17_island5_round1.rzx | 87a29f5190cc7b476bc18e1b837102e4 | record input (rainbow_z80n) |
| leebee_r21_island6_round1.rzx | c3b372bb5c40cf18bae8ed2c7a266b5b | record input (rainbow_z80n) |
| leebee_r24_island6_round4.rzx | 8cbefcf72c101cf3be7cfad5e052a68b | record input (rainbow_z80n) |
| leebee_r25_island7_round1.rzx | 63c8919ef45b10edec1fc5e5a748f066 | record input (rainbow_z80n) |
| leebee_r28_island7_round4.rzx | 06db1242613dd3415ff480b36cf6ea11 | record input (rainbow_z80n) |
| rainbow.rzx | 55046d1893bba0a4faf314ecd3a9638b | record input (rainbow) |
| rainbownew.rzx | 47bb2b163a947724c343a2bc1b039458 | record input (rainbow) |

## rambo - `rambo/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| mix2.rzx | ed370e68f21dd067092c784ae9781611 | record input (rambo) |
| north1.rzx | bb38c96d3c3abb7578efb8e02cd58dad | record input (rambo) |
| play1.rzx | 6b7160ce81c84b44698c33f44dfadd71 | record input (rambo) |

## movie - `recordings/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| movie_end_reset.rzx | c364b51382f395871a8aa403ce11d8a1 | record input (movie) |
| movie_reference.rzx | ed296bab637743381deecaf3c900be1f | record input (movie) |
| movie_source_start.rzx | a2ad075dc2f5a527e9010433615b7145 | record input (movie) |

## renegade - `renegade/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| levels.rzx | ee8b83e19b6cba4676df5ffa8f6d8bfb | record input (renegade) |
| nocheat.rzx | 8c9784064feee5b0d1db23c215c9f3ce | record input (renegade) |
| nodeath1.rzx | 38bca63dd3e6bc3c4f8fea7c39b750c4 | record input (renegade) |
| renegade_enhanced_colours.json | 1cdd863a0f86d96b8c7f08492b8298b8 | record input (renegade) |
| run2.rzx | 005970e558a2623abb33ccdfc9de73c3 | record input (renegade) |

## renegade_3 - `renegade_3/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| renegade3-gameover.rzx | af511c489158450fdb78c021f8dd1840 | record input (renegade_3) |
| renegade3-timeup.rzx | 6b00e2146e2967b69a6b8d87ecb77d38 | record input (renegade_3) |
| renegade3.rzx | 738a8107fca790ffe274b54fe074caf1 | record input (renegade_3) |
| renegade_3.z80 | c74603710b5b034e7b1529249b37c2fe | The recording's own start (renegade3.rzx's embedded snapshot): the menu, PC $6064 inside the interrupt routine; game code and data equal to the SpeedLock 4 and  |

## rick_dangerous - `rick_dangerous/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Rick Dangerous (1989)(Firebird Software).scr | c378fbc295882f391a28936795d34157 | record input (rick_dangerous) |
| Rick Dangerous (1989)(Firebird Software)[48-128K].tap | 84ec8a54ad8c36fcb2017d007662f769 | record input (rick_dangerous) |
| rick1-start.z80 | 9499cb6ba34aae4f4657dd1372f314b7 | the RZX archive recording's own start: 128K, ROM 0, PC 0xFF00 in the IM 2 handler, at the control menu (the code of the TOSEC Firebird release) |
| rick1.rzx | 49479f2db12f4772e4c8e5f3e919470c | record input (rick_dangerous) |
| rick_dangerous-checked.pok | dc831cf503270603fa688d827ac1b194 | record input (rick_dangerous) |
| Rick Dangerous (1989)(Firebird Software).pok | 180d06fcd7ee1d2513ae257819ace01a | record input (rick_dangerous) |
| Rick Dangerous (1989)(Firebird Software).z80 | 0b8d708f4400441cbdc9827ed1e258b0 | record input (rick_dangerous) |
| Rick Dangerous (1989)(Firebird Software)[48-128K].tzx | 0975e1ad69f58b70b899c1cf5ca6a8a1 | record input (rick_dangerous) |
| Rick_Dangerous_PAINTING_SPRITES.png | 3c593a64c859f37696f46a7e98c31924 | the owner's approved Enhanced painting |
| Rick_Dangerous_PAINTING_SPRITES_layout.json | 5dee651f61bbcdba3b0e1c3bfb0c1579 | layout of the painting sheet |

## road_runner - `road_runner/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Road Runner and Wile E. Coyote (1991)(Hi-Tec Software)[48-128K].tzx | 06239d172b509dce5c78598a7c63ccd6 | record input (road_runner) |
| roadrunner.rzx | 1bf2616b97949464c54be40a989b929c | record input (road_runner) |
| rzx-start-128.z80 | bda2300cc779e088be051c2f51f63500 | record input (road_runner) |

## robin_of_the_wood - `robin_of_the_wood/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| bishop_coverage.rzx | 3b921e8e5ab438ab69ec93098892026f | record input (robin_of_the_wood) |
| journey.rzx | 93d58083a376957125e91e79bccc4f34 | record input (robin_of_the_wood) |
| lifecycle.rzx | 75f96b83b74dc4843ebea025ab121ab8 | record input (robin_of_the_wood) |

## ruff_and_reddy - `ruff_and_reddy/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| q1.rzx | 19fd8f5f4e8afa8fd0c052d92abea935 | record input (ruff_and_reddy) |
| ruff_and_reddy.256 | 44155d7090a44a6a142181fa37cad834 | record input (ruff_and_reddy) |
| ruff_and_reddy.z80 | 4b6c490438881cb23d0993d4b32788a2 | Ruff and Reddy in the Space Adventure (1990)(Hi-Tec)(128K).z80, the 128K release (bank 3 holds the AY music); the published patch's target. |
| ruff_and_reddy_loading.scr | 312507e5921cd11e4ec4faefe0743dbc | record input (ruff_and_reddy) |
| ruff_and_reddy_palette.json | cc822d044ec89ffcffbfb3a122f4d088 | record input (ruff_and_reddy) |
| ruff_and_reddy_panel.bin | 1b64b3c29f8525023d0ef52e9495ce20 | record input (ruff_and_reddy) |
| s1.rzx | 17b0fd3c12d6258871a9dd1dc0b47676 | record input (ruff_and_reddy) |
| s2.rzx | 10c098e87803069e3db7c76f8504c84d | record input (ruff_and_reddy) |
| s3.rzx | aae44b620368d5d6d92dd68904ea1375 | record input (ruff_and_reddy) |

## nodes_of_yesod - `rzx/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| b1.rzx | 7991fa22cfff8c41960027674e584208 | record input (nodes_of_yesod) |
| n1.rzx | abee5411e9ffb29340a023d465c6c294 | record input (nodes_of_yesod) |
| n2.rzx | 31d68b21eaaba5b3cb324e32300586cb | record input (nodes_of_yesod) |
| n3.rzx | d42f943e9de95a5880623f36308c6c89 | record input (nodes_of_yesod) |
| r100.rzx | cac6f482b3bd292eb7984a52a3061a4a | record input (nodes_of_yesod) |
| r106.rzx | 6c731067e4998f37acc320d4caef4e6a | record input (nodes_of_yesod) |
| r112.rzx | dd99072732fd540b3e540e47c96b7554 | record input (nodes_of_yesod) |
| r118.rzx | be761dacf9a91d179126af6cad195ecd | record input (nodes_of_yesod) |
| r124.rzx | 3bfc714572fba4ad991c672a74730d42 | record input (nodes_of_yesod) |
| r130.rzx | 6fcaaf4867813f2f3852add87d799496 | record input (nodes_of_yesod) |
| r136.rzx | b08196bbf1ac256ea9fe862c811ad73c | record input (nodes_of_yesod) |
| r142.rzx | debb7ac14dc3e7ff225252ff10c5abd9 | record input (nodes_of_yesod) |
| r148.rzx | 54ddc54c9c68f145456d78c398401dd0 | record input (nodes_of_yesod) |
| r154.rzx | 144f43f37ac4419b3a0a2bd53c526a55 | record input (nodes_of_yesod) |
| r16.rzx | 4cf5146bcc2085354c3cc8300e37d82a | record input (nodes_of_yesod) |
| r160.rzx | 670f794e8da8fe8171aba067384a74fd | record input (nodes_of_yesod) |
| r166.rzx | 0536a14fd29ac76457fb021ba13a84db | record input (nodes_of_yesod) |
| r172.rzx | 02e057c624a3ccde16c352ef90d7a11d | record input (nodes_of_yesod) |
| r178.rzx | 28e59f7dab40aa75b4507b087a27df11 | record input (nodes_of_yesod) |
| r18.rzx | c08d26446ecdb9e8adff8f46c163b1e7 | record input (nodes_of_yesod) |
| r184.rzx | b16bfda338606b96f278c85934bd6510 | record input (nodes_of_yesod) |
| r190.rzx | 3352ead95d3c59c6267a775861c86bff | record input (nodes_of_yesod) |
| r196.rzx | 5290aec39b983cc6850beba5829783cb | record input (nodes_of_yesod) |
| r202.rzx | f65a12b023abe1d51f1c101b855094b8 | record input (nodes_of_yesod) |
| r208.rzx | 9f40cabe4b17e6bc06d76adf41a5e387 | record input (nodes_of_yesod) |
| r214.rzx | 70a361795df698adacf0f6022cb6886f | record input (nodes_of_yesod) |
| r22.rzx | 8678099319a2f253eb605a5da9a73402 | record input (nodes_of_yesod) |
| r220.rzx | 02220d6c3ddf72641aa6c25c0827dedf | record input (nodes_of_yesod) |
| r226.rzx | 7402a8e5405f771650945c2b5f180d64 | record input (nodes_of_yesod) |
| r232.rzx | 6aa1308efa4bcf3e6b0424c4606d35ca | record input (nodes_of_yesod) |
| r238.rzx | d181f11d4f8f97b7e8e06a89f0f1d2ef | record input (nodes_of_yesod) |
| r244.rzx | 953ebc78ef160432839988df1ab790e1 | record input (nodes_of_yesod) |
| r250.rzx | 2bc6658894feee00ef21c72deb9d9690 | record input (nodes_of_yesod) |
| r28.rzx | 2d9341338f2835da59b57791bb180c7f | record input (nodes_of_yesod) |
| r34.rzx | 73463cb572c299f182fb9a1d64795065 | record input (nodes_of_yesod) |
| r40.rzx | e28e7c91cefe2d07f37d329a93db03d0 | record input (nodes_of_yesod) |
| r46.rzx | 7d64602ef343087d51403a525eac7641 | record input (nodes_of_yesod) |
| r52.rzx | f614e2c5bb16d36d8f44f43a7c7d866e | record input (nodes_of_yesod) |
| r58.rzx | def4f8a5ba62b730414cdd4c997a42b8 | record input (nodes_of_yesod) |
| r60.rzx | 47f444bc53e161b16821499f10aa99ef | record input (nodes_of_yesod) |
| r64.rzx | 48ad8513ff980a4826631e241ea577ae | record input (nodes_of_yesod) |
| r70.rzx | 01199af2353b5cac929492bd5a9234c1 | record input (nodes_of_yesod) |
| r76.rzx | 237590006fa1d5f9f712f271851775ac | record input (nodes_of_yesod) |
| r82.rzx | fbdfd800e76693cf6d9ab18ba66cf0d3 | record input (nodes_of_yesod) |
| r88.rzx | b2ac9afab2fdc5ab7bd58b486099ffe0 | record input (nodes_of_yesod) |
| r90.rzx | 9dcefc56f7f649cda35fdde22e0e784b | record input (nodes_of_yesod) |
| r94.rzx | 0ff22e5df4e4af60ae59c6ed6fdab982 | record input (nodes_of_yesod) |
| w1.rzx | 0e759ba68c9c6d1f4304e4ac8ae8234a | record input (nodes_of_yesod) |

## sabre_wulf - `sabre_wulf/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| sabre_wulf.z80 | d8fb649ba5d8fa086cac43d0cd1c497e | record input (sabre_wulf) |
| sw_ending.rzx | d1f764a839eb30f6550fa45a1f409518 | record input (sabre_wulf) |
| sw_nocheat.rzx | 61160ddc364b44c924a4549f4e471f56 | record input (sabre_wulf) |
| sw_roam1.rzx | b6854ee3d38138bb9464b908b0b42684 | record input (sabre_wulf) |
| sw_roam2.rzx | 0bd6e245010f778d21e1584fb5e800cd | record input (sabre_wulf) |
| sw_two.rzx | c9bda75a5ef909f4582774b2ca3a29ca | record input (sabre_wulf) |

## scooby_doo - `scooby_doo/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Scooby-Doo.256 | e22c336b026a51d6b2249d993f7c12a7 | record input (scooby_doo) |
| a1.rzx | f898a71188aeaa32ee36c712b2dc1deb | record input (scooby_doo) |
| clean.rzx | c4b172121d01b00b8c43329223070532 | record input (scooby_doo) |
| emu256_datos.js | 30a8edfad2ef060e107ed20f5a0c3079 | record input (scooby_doo) |
| lv1.rzx | 44c5f4850404cdd6f729827b23fc276c | record input (scooby_doo) |
| lv2.rzx | c4784e3a788484b08b2865321aec219b | record input (scooby_doo) |
| lv3.rzx | c97bd5fbee42e1656cbe87f7b2ffda38 | record input (scooby_doo) |
| lv4.rzx | 72c10936ee3055a800e5f0c97978be5e | record input (scooby_doo) |
| lv5.rzx | 0b3d557ee58b3c7b53a82818c8b442cb | record input (scooby_doo) |
| lv6.rzx | 4e8a68152c9eed57e5a4903591707670 | record input (scooby_doo) |
| lv7.rzx | 3b0289b7b32dba0251cc29844e4da2d4 | record input (scooby_doo) |
| lv8.rzx | 5d7faae23ee9ebcba943a0b20769d924 | record input (scooby_doo) |
| lv9.rzx | 39f4ea7268709a8c7bfcf8581473dac7 | record input (scooby_doo) |
| scooby_doo.z80 | 8a82e06f6829a2a1c30781491cfbc42e | Scooby Doo in the Castle Mystery (1986)(Elite Systems).z80, the 48K release, stopped in its BASIC loader. |
| scooby_doo_loading.scr | 56499a0d35fc5113fe24445457d59290 | record input (scooby_doo) |

## seymour - `seymour/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Seymour at the Movies (1991)(Code Masters Ltd).pok | 02a609589660b30be52995c10b5ed735 | record input (seymour) |
| Seymour at the Movies (1991)(Codemasters)[128K].tzx | c1d1e7fea23bc9543064d17ee3ecc917 | record input (seymour) |
| seymour-bot.rzx | cde19574f1eb67a767252b1cf8f8b3a9 | record input (seymour) |
| seymour-loaded.z80 | 4e632265fb3bd35f43f7d5adef3166fb | record input (seymour) |
| seymour-start.z80 | 92e6b93668187ff91320c291aa154151 | the patch's start state: tap2sna.py -c machine=128 --start 32932 on the TOSEC TZX (the tape loader's entry 0x80A4) |
| seymour_loading.scr | a8e188e85ca400bd35e8c07e0ae7c06d | record input (seymour) |

## silkworm - `silkworm/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| p1.rzx | 52de5245a73b59063b82e7747c2b0461 | record input (silkworm) |
| silkworm.256 | a5ab9ff083075971add0d4d16aa80dfa | record input (silkworm) |
| silkworm.z80 | 8fad50cd8c218ade32bf3c2332c8ee03 | Silkworm (1989)(Virgin Games)(128K).z80, the 128K release at its title: AY music, paging locked at bank 0. |
| silkworm_colours.bin | 8eaea241f660d8b9616aa35a6b19bf5c | record input (silkworm) |
| silkworm_loading.scr | ff8f4e3e7648eca89d4bff22ed3ac9f6 | record input (silkworm) |
| spec256-palette.pal | b095dc99a047bab844b87b06657b0a7a | record input (silkworm) |
| w0.rzx | 512d20a22365917bee70a9558943f027 | record input (silkworm) |
| w10.rzx | 8677072a2b4821504793e870cbe0d9e6 | record input (silkworm) |
| w2.rzx | 4049c146e0cfb9ecb157f01321359622 | record input (silkworm) |
| w5.rzx | e099139e6de17dfe1adf98ca5ffcf77d | record input (silkworm) |
| w7.rzx | 8190503b4d272f1b99b2ab57d07c9959 | record input (silkworm) |
| wend.rzx | bd832e125624f5ab87ed2f2304565452 | record input (silkworm) |

## simpsons_l1, simpsons_l2, simpsons_l3, simpsons_l4, simpsons_l5, simpsons_single - `simpsons/` (files the toolkit records name, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| simpsons.tap | 8e08c32c3265f6c4a65cf7e5f72b9913 | record input (simpsons_single) |
| simpsons_colours.json | 7e02d6bd31e57ed5a853eda1341f7738 | record input (simpsons_l1) |
| simpsons_colours_1_2.json | f1155f494539dea17d6262181e7b6067 | record input (simpsons_single) |
| simpsons_l1.rzx | 4a00fbb3c2d1a9a9fd4431dec2831d17 | record input (simpsons_l1) |
| simpsons_l1.z80 | 14ee8b0b105fbf8b58bfeaed03e97a13 | The 128K snapshot inside the rzxarchive's recording of level 1 (SPIN 0.5): the tape's load of that level, the level about to start. The tape: Simpsons - Bart vs |
| simpsons_l2.rzx | 9d1846297f43207dbad891068f0bdbbb | record input (simpsons_l2) |
| simpsons_l2.z80 | 158c2124965358c39522f131d680ca55 | The 128K snapshot inside the rzxarchive's recording of level 2 (SPIN 0.5): the tape's load of that level, the level about to start. The tape: Simpsons - Bart vs |
| simpsons_l3.rzx | 43b1d2f011a34b9cdad4a7321f808d58 | record input (simpsons_l3) |
| simpsons_l3.z80 | 86666cbdb6b702b83454dd1fb7d041b4 | The 128K snapshot inside the rzxarchive's recording of level 3 (SPIN 0.5): the tape's load of that level, the level about to start. The tape: Simpsons - Bart vs |
| simpsons_l4.rzx | f1ffac722d96d843926db345e143e811 | record input (simpsons_l4) |
| simpsons_l4.z80 | e5e2f2ef480f31f602f6574015a27bd8 | The 128K snapshot inside the rzxarchive's recording of level 4 (SPIN 0.5): the tape's load of that level, the level about to start. The tape: Simpsons - Bart vs |
| simpsons_l5.rzx | e6cf1a493bf999eae6b78324eff1ad8c | record input (simpsons_l5) |
| simpsons_l5.z80 | 7702fa208c2096445f0372c3ad37e833 | The 128K snapshot inside the rzxarchive's recording of level 5 (SPIN 0.5): the tape's load of that level, the level about to start. The tape: Simpsons - Bart vs |

## smash_tv - `smash_tv/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Smash_TV.rzx | ed4ee1a08ce14101cb7b1246dcdaf040 | record input (smash_tv) |

## solomons_key - `solomons_key/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| sk_d1.rzx | 785be81e3687d020cdc1a19459745729 | record input (solomons_key) |
| sk_h1.rzx | 1f9641efabdfdd94f46d671ac35e0a70 | record input (solomons_key) |
| sk_l0.rzx | 39cdc4b5799519a44864bae08f5f70e2 | record input (solomons_key) |
| sk_l1.rzx | 8c7ff6d9839bdaf55ee00f7e735d4366 | record input (solomons_key) |
| sk_o1.rzx | f676e9060e332eb628c44c25fb4ebac7 | record input (solomons_key) |
| sk_x1.rzx | ff23a6db99c0add81afcc68d1a1692b5 | record input (solomons_key) |
| solomons_key.z80 | 23ee5b2123dbc8a9a5daccbd51db4db0 | record input (solomons_key) |

## space_harrier - `space_harrier/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Space Harrier (1986)(Elite Systems).pok | 590387091d89c33f3c63b14c1761e574 | record input (space_harrier) |
| Space Harrier (1986)(Elite Systems).tzx | ce9361970e6a05db043656a5baf34022 | record input (space_harrier) |
| Space Harrier (1986)(Elite Systems).z80 | 016f0165b184de742cd25977efa06bfe | record input (space_harrier) |
| loading.scr | 61b6ff375cc648d4b36236437597ba1d | record input (space_harrier) |
| redefine.rzx | 48bcc152959358489a55893b16238623 | record input (space_harrier) |
| space_harrier.z80 | b4314905f2d391b4a9ffa965a543062d | record input (space_harrier) |
| spaceharrier.rzx | fdea3c56426094b94c3d259a3c1c3421 | record input (space_harrier) |

## dizzy5 - `spellbound_dizzy/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Dizzy_V_auto.rzx | 9768b55b1f115db9b5989ac7f12090ec | record input (dizzy5) |

## spellbound_magic_knight - `spellbound_magic_knight/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| t1.rzx | cffcfedb21ec24ed8f1b73e0770f72c3 | record input (spellbound_magic_knight) |
| t2.rzx | 2a3e914408590fbc20dd1869f7d1874c | record input (spellbound_magic_knight) |
| t3.rzx | fa2fc4736732ecdc4dd34ba48fa5c98e | record input (spellbound_magic_knight) |
| t4.rzx | 69d49f418626f928cd42eedc07df990f | record input (spellbound_magic_knight) |
| t_balls.rzx | 7d129df10d7d0bc4a3ef2427ca3fb19e | record input (spellbound_magic_knight) |
| t_chars.rzx | 7df3f5fa22f71ebcde4cc4091605b028 | record input (spellbound_magic_knight) |
| t_over.rzx | 9c64ad064c3ec7e652fe2cc2c5f43272 | record input (spellbound_magic_knight) |
| t_rooms.rzx | eb35179bb10cf85c84c876d6f7bec7f3 | record input (spellbound_magic_knight) |
| t_walk.rzx | a973d466126cd7c8cc82ac62afa8e13c | record input (spellbound_magic_knight) |

## starquake - `starquake/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| b1.rzx | f97002a92782a9bc3878f4827778b2db | record input (starquake) |
| b2.rzx | ec808caa0cb5935c51051949d908b5bf | record input (starquake) |
| b3.rzx | 2c341560a2903edf4cb6e6aef95f94d0 | record input (starquake) |
| m1.rzx | 3ce343cd05406ca27d827f4e2ea73038 | record input (starquake) |
| m2.rzx | 3c920c963bdd102f096c2019c8d7d925 | record input (starquake) |
| m3.rzx | 483901c4dbebd1c4395eb315c8815f8c | record input (starquake) |
| m4.rzx | d40bf1abe2ddc8274ff226fc338184b3 | record input (starquake) |
| m5.rzx | 121d358946ced6caab126a9e76510a08 | record input (starquake) |
| t1.rzx | f65b348e7df3df65685547dff6730351 | record input (starquake) |

## stormbringer - `stormbringer/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| sb_cmds.rzx | 525096004f25556e2f49893121c432b2 | record input (stormbringer) |
| sb_cmds2.rzx | 48e3a7b130bab341524a0497f3d0a508 | record input (stormbringer) |
| sb_rooms.rzx | d310eab6833d29d1fe365b375e6c759c | record input (stormbringer) |
| sb_walk.rzx | 7e44da58174ed219553e701ffe78d4c1 | record input (stormbringer) |
| stormbringer.z80 | d462589b7b7e63cb7e958323d00d165a | Stormbringer (1987)(Mastertronic Added Dimension)[128K][Magic Knight 4].z80 from the archive: title menu, 7FFD 0x10. |

## super_tank_simulator - `super_tank_simulator/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Super Tank Simulator (1989)(Code Masters Ltd).pok | 77638ddbf4fbe3d6c925b8c83e95ce9f | record input (super_tank_simulator) |
| Super Tank Simulator (1989)(Codemasters).tap | 3ae7b167f53fc2e0e2bd45bb48cbd5d0 | record input (super_tank_simulator) |
| super_tank_simulator-bot.rzx | 6ae0d00c92975fce993f29ff00adb65e | record input (super_tank_simulator) |
| super_tank_simulator-loaded.z80 | 99470652edf60d1fa4afcec9cd02bd82 | record input (super_tank_simulator) |
| super_tank_simulator-start.z80 | 4043b03c0cd83a6efc95f597393f4873 | the patch's start state: tap2sna.py --tape-stop 5 --start 24576 on the TOSEC TZX (the tape's 62-byte loader at 0x6000; BASIC and system variables, no game code) |
| super_tank_simulator_loading.scr | 6148a66b5d9c16a4087d4ee69ad1a279 | record input (super_tank_simulator) |
| Super_Tank_Simulator_SCENERY_TILES_PAINTED.png | 790b00833aaa08585b5ddb09354a417d | the owner's painted scenery tiles (1.1 Painted scenery) |
| Super_Tank_Simulator_HUD_PAINTED.png | 4e597b0393394469fec0fbb1043afe38 | the owner's painted panel (1.1 Painted scenery) |
| Super_Tank_Simulator_HUD_FONT_PAINTED.png | b11758175b69a493c0bb3483544d47be | the painted score strip font (1.1) |
| Super_Tank_Simulator_SCENERY_TILES_layout.json | cc27a4fc3633dab156346379a3896b14 | layout of the scenery tile sheet |
| Super_Tank_Simulator_HUD_layout.json | 21f3fae0746b0de3c08f118e8b37df6b | layout of the panel sheet |

## target_renegade - `target_renegade/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Renegade_II_Target_Renegade_1988_Imagine_Software_128K.rzx | 464d4eeaa005e2d16fb1d65737325285 | record input (target_renegade) |
| target_renegade_enhanced.json | 95c08b333064b3321f518ad2c111fb54 | record input (target_renegade) |
| target_renegade_loading.scr | 18681406b9972e6adb5abca58dd42f6c | record input (target_renegade) |

## that_sinking_feeling - `that_sinking_feeling/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| a1.rzx | 5cea5f035eeea5450522bc6f236047fd | record input (that_sinking_feeling) |
| over.rzx | adc104184ef88cd2d9d81bac9c4e8c19 | record input (that_sinking_feeling) |
| room0.rzx | f4e6768990a1b13f7acd768d1d33e4df | record input (that_sinking_feeling) |
| room1.rzx | fd18a61fca81fdce9bc17b2dd5c78c7b | record input (that_sinking_feeling) |
| room10.rzx | 945e2e8365b094662e3920e0b46cfe58 | record input (that_sinking_feeling) |
| room11.rzx | e06240266ad457f224d2f099f9dcc780 | record input (that_sinking_feeling) |
| room12.rzx | b3e32bc2e0d776246921cdc8db768981 | record input (that_sinking_feeling) |
| room13.rzx | c7ff2a5e118c8156149a88314f70ff91 | record input (that_sinking_feeling) |
| room14.rzx | f5b7c1e79b1338bc9c0cef55fc7bfb81 | record input (that_sinking_feeling) |
| room15.rzx | 89d4656f27d7b80b78be4048e3cfd1df | record input (that_sinking_feeling) |
| room16.rzx | cb5d09a982787395a42c60ef287983a1 | record input (that_sinking_feeling) |
| room17.rzx | fed09cba6943135650bee9853890ded4 | record input (that_sinking_feeling) |
| room18.rzx | c938a17f09fdb76a5b9e6244550bd03f | record input (that_sinking_feeling) |
| room19.rzx | f2445baace9f007f02d1abf731d53a6e | record input (that_sinking_feeling) |
| room2.rzx | 82b14abc8ba6b5068424761721c3cb1d | record input (that_sinking_feeling) |
| room20.rzx | b7f96e778f6ce093adbae100e1e5576a | record input (that_sinking_feeling) |
| room21.rzx | bf3162a3fe456531832b2715047c22c9 | record input (that_sinking_feeling) |
| room22.rzx | 400395a15acba26dcbc332a590e89530 | record input (that_sinking_feeling) |
| room23.rzx | 4b1d65ecbbff7403c8c1b460142338df | record input (that_sinking_feeling) |
| room24.rzx | 9169b867a185731f3a9dded4ecfc383b | record input (that_sinking_feeling) |
| room25.rzx | 6b2d7066ce40a741ec0547f53ff4f067 | record input (that_sinking_feeling) |
| room3.rzx | eb0e9d3ffcaa52be66a6110c72f12080 | record input (that_sinking_feeling) |
| room4.rzx | d806c008e83d669b41f7c84e68ddead6 | record input (that_sinking_feeling) |
| room5.rzx | 3a0f66f026757ddc6486ff0a8535e8ed | record input (that_sinking_feeling) |
| room6.rzx | d4fcb36ec15867cc5a82d2fa9beb9e60 | record input (that_sinking_feeling) |
| room7.rzx | b6c7c1f8792ff429f11bfb16e6d43ba8 | record input (that_sinking_feeling) |
| room8.rzx | 7a25d11ead86cb47a72a542f98763b52 | record input (that_sinking_feeling) |
| room9.rzx | 09d60b79103edb75e4fc1eaeea5928b2 | record input (that_sinking_feeling) |
| that_sinking_feeling.256 | a10321c6576f04cf8afc4c90618ed4e6 | record input (that_sinking_feeling) |
| that_sinking_feeling.B00 | 9e8a82c1a2e210fa3a4868b1a47d6b49 | record input (that_sinking_feeling) |
| that_sinking_feeling.B01 | af853fee9da3ce952f3f757987de6dba | record input (that_sinking_feeling) |
| that_sinking_feeling.B02 | ac927d60ac44b84a4eda13e9b3180e09 | record input (that_sinking_feeling) |
| that_sinking_feeling.B03 | 6629b92e57a6c076dc322c9e41457f16 | record input (that_sinking_feeling) |
| that_sinking_feeling.B04 | cf55f8deb9cafc35b1256e20f125eac8 | record input (that_sinking_feeling) |
| that_sinking_feeling.B05 | 3ec9e8371b22ccf2090413e4085e76c9 | record input (that_sinking_feeling) |
| that_sinking_feeling.B06 | edea278ab1cdf8a8e4a312466eac6934 | record input (that_sinking_feeling) |
| that_sinking_feeling.tap | 5123adf2c0e828a380b9e260942def4a | record input (that_sinking_feeling) |
| that_sinking_feeling.z80 | ff400566fee18b14e2b52647ae64eaae | Derived start state: That Sinking Feeling (2017-08-02)(Sunteam)(48K-128K).tap (MD5 5123adf2) loaded by SkoolKit's tap2sna on a 128K machine to USR 25511, so the |
| that_sinking_feeling_loading.scr | 56e2886a9e1c74956b96db96fd9f0bb4 | record input (that_sinking_feeling) |
| tour.rzx | 3095adc1a4de48bc33593befb1e79121 | record input (that_sinking_feeling) |

## three_weeks - `three_weeks/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| t128_gameover.rzx | 22ed255e693cd39e1a84f1e2608171e8 | record input (three_weeks) |
| t128_pend.rzx | 3b8f4683e13141c62c19f48a2f72b72f | record input (three_weeks) |
| t128_r10.rzx | 0041375479a49faf6a36751fee8103c9 | record input (three_weeks) |
| t128_r11.rzx | 8c373185e227895438a191c81fa4b3fa | record input (three_weeks) |
| t128_r12.rzx | 06b30e5e253075cac8a2bbcf39656b30 | record input (three_weeks) |
| t128_r18.rzx | f635d0534c4551403c9f1929bfde9d62 | record input (three_weeks) |
| t128_r19.rzx | dc5cbcb8c2f3d6cbac4cb846972e3fc2 | record input (three_weeks) |
| t128_r20.rzx | 6b1513cbaa9a8bd137f62388bbda4056 | record input (three_weeks) |
| t128_r21.rzx | d31d1f40b0566bf83e29b17bc9076a53 | record input (three_weeks) |
| t128_r23.rzx | f7b4bdaa21acec23c4cf571f492ac99a | record input (three_weeks) |
| t128_r24.rzx | 1601dd27fd05bbe6a17846ecfae35aa5 | record input (three_weeks) |
| t128_r31.rzx | d7bcd5c156f298c174e40ac6374e6bac | record input (three_weeks) |
| t128_r6.rzx | 9ea08b1411f65683c3275266f0d46040 | record input (three_weeks) |
| t128_r8.rzx | bbc31538d37f6ed4b8de1f78ccec488e | record input (three_weeks) |
| t128_r9.rzx | 76fcc2e50a738f5d57e81ef825fdea56 | record input (three_weeks) |
| t128_tour.rzx | 6689a6c612186e7fce3f8f051d303441 | record input (three_weeks) |

## trantor - `trantor/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Trantor - The Last Stormtrooper (1987)(Go!).pok | e2ba3f87a39093cea0919aa11b4e1072 | record input (trantor) |
| Trantor - The Last Stormtrooper (1987)(Go!).tap | 30b91cf0db341b8ae95a00aa0f42df68 | record input (trantor) |
| Trantor - The Last Stormtrooper (1987)(Go!).z80 | 50c665e674e5831125889f5e89ff2eec | record input (trantor) |
| overspec-classic-00f286f.zip | 51196de671b75e9a0ff30100ff15747b | record input (trantor) |
| trantor.rzx | 461910bb5981b584e8818d67ee5e5f22 | record input (trantor) |
| trantor.scr | 3bf7fd570e1270535951ae6c4b43dc3b | record input (trantor) |
| trantor_contact.rzx | f0c793dd5d65351377e5e4c11e8a196b | record input (trantor) |
| trantor_contact_start.z80 | 792da166ffbbb0cf0a150ebdbde641c9 | record input (trantor) |
| trantor_idle.rzx | 9cc3b62fdbf970c12ff82e9bfd64674e | record input (trantor) |
| trantor_idle_start.z80 | d4012c40ee4ef6a7d523a25b1fbd8d74 | record input (trantor) |
| trantor_start.z80 | ac8f34429915e545ad645a649d3f20b9 | record input (trantor) |

## tranz_am - `tranz_am/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| enNextZX.rom | 8c34d957fb2cbbd0be423cea3b370fd5 | record input (tranz_am) |
| tranz_am.z80 | 8dc717670aa7fc8817e83e8f63a22f72 | TOSEC "Tranz Am (1983)(Ultimate Play The Game)[a2][16K].z80": the 16K game at its menu. The tape: "Tranz Am (1983)(Ultimate Play The Game)[16K].tzx". |
| tranz_am_colours.json | 196aa7851e2ad83911e79dd02f83e41c | record input (tranz_am) |
| tranz_am_loading.scr | dc7bc0fdb5722ba7e2015cf65d08bcf7 | record input (tranz_am) |
| tranz_am_m2.rzx | d67376ef04f97ec5a92513f94fd322c1 | record input (tranz_am) |
| tranz_am_m3.rzx | 888777678088e221c3082ea1b7d1f8bb | record input (tranz_am) |

## crystal_kingdom_dizzy, treasure_island_dizzy - `treasure_island_dizzy/` (files the toolkit records name, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| DIZZY2.scr | 91b2df45ff454c507e7563f66fa6a29b | record input (treasure_island_dizzy) |
| Dizzy 2 - Treasure Island Dizzy (1989)(Code Masters)(128K).z80 | db6ccbeb2f9c601476efab3cfd28b131 | record input (treasure_island_dizzy) |
| colour-source.256 | c052161bad97f56f6bd952c8012f10e9 | record input (crystal_kingdom_dizzy) |
| source-palette.pal | b095dc99a047bab844b87b06657b0a7a | record input (crystal_kingdom_dizzy) |
| tid128_room_route.rzx | faed5ab14cc5190967836607d374768f | record input (treasure_island_dizzy) |
| tid128_walk1.rzx | 43ccde8a7c7e8dfc83106c3e231b0e8a | record input (treasure_island_dizzy) |
| tid128_walk2.rzx | b4f0d8e56c6c239d956d119fee62204d | record input (treasure_island_dizzy) |
| tid128_walk3.rzx | e599381fdc08d9f997f6d7f2534dc489 | record input (treasure_island_dizzy) |
| tid128_water4.rzx | 8e8f8765f2cb7a0e6de346252133b598 | record input (treasure_island_dizzy) |

## turrican_2 - `turrican_2/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Turrican II - The Final Fight (1991)(Rainbow Arts)[48-128K].tzx | fa0fc0af32703563f3038e9698d89bae | record input (turrican_2) |
| 1.1.rzx | f4232177ae620eac9f3460683c70ff60 | record input (turrican_2) |
| 1.2.rzx | 0c92b94baff7fbd4e855c8073b127daa | record input (turrican_2) |
| 2.1.rzx | 3a11f667d408f581dacbf65732d648d5 | record input (turrican_2) |
| 2.2.rzx | 7f033afe1b027453cb62b6fce5668224 | record input (turrican_2) |
| 3.1.rzx | 122d0d612c4fd7fd690f0948c7649132 | record input (turrican_2) |
| 3.2.rzx | f1866d550ae9ace8ea76bb9ddadfba3f | record input (turrican_2) |
| 3.3.rzx | 46afdc32785745cd4d7883ad16868146 | record input (turrican_2) |
| 4.1.rzx | b370eb0fb7cf7fbccffa8e4618b9360c | record input (turrican_2) |
| 4.2.rzx | 373d03cb6e025264db42b59848917cc1 | record input (turrican_2) |
| 5.1.rzx | be0b9a325f553ed245e292846b7d60e7 | record input (turrican_2) |
| 5.2.rzx | 22a2ef53388a6c090ab25d1f39f61ac0 | record input (turrican_2) |
| turrican_2_start.z80 | 52d99942c924d1c88a61dd08037bee6e | record input (turrican_2) |

## underwurlde - `underwurlde/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| end.rzx | 8d8296b9bcb323cd7c2edfdad3338cb1 | record input (underwurlde) |
| g0.rzx | a9857876d1865cb42cea16f16d9c23c3 | record input (underwurlde) |
| over.rzx | 60096c4c2788a401145b15f4c0ad70ff | record input (underwurlde) |
| play1.rzx | e7e28999ed3c7cf2c5df426d3278cbe0 | record input (underwurlde) |
| play2.rzx | c3aaaab602d38fea827888db5420f031 | record input (underwurlde) |
| rand1.rzx | b740d0f756239dd2f8ece3af6eb51a74 | record input (underwurlde) |
| t00.rzx | 6fb2a98aa862516d3fc539ce6d1e4bdf | record input (underwurlde) |
| t01.rzx | 4eb39b79e9a1e17836e5807b3a4f1023 | record input (underwurlde) |
| t02.rzx | af20101773a4500aebf120f95cd5a7df | record input (underwurlde) |
| t03.rzx | 86c228056d533c71017c18220c03623a | record input (underwurlde) |
| t04.rzx | fddc19627ef25fd51f4472b6965c6d0d | record input (underwurlde) |
| t05.rzx | ce5335f41c626594730c22ee03e1ca80 | record input (underwurlde) |
| t06.rzx | 4d9ff33ebb302461dd6bfc70e4b7b668 | record input (underwurlde) |
| t07.rzx | a2d12a7295a68169c7e16cfd58dac704 | record input (underwurlde) |
| t08.rzx | 598db3e7f4ecebe23be668eec9d6c36c | record input (underwurlde) |
| t09.rzx | 3b66a420c9de4de9eb32484283c0ef3c | record input (underwurlde) |
| t10.rzx | 78f24a5ea0e02d90b18db30ddd799d3a | record input (underwurlde) |
| t11.rzx | 209c077adc177389e8eefe61520d79be | record input (underwurlde) |
| t12.rzx | 4004697e49729a3c154943c165d27e4d | record input (underwurlde) |
| t13.rzx | 040b600a9f67f57a18eae06f9c39bfad | record input (underwurlde) |
| t14.rzx | f82ebca34a8c66f1b3037d9dd0956aa2 | record input (underwurlde) |
| t15.rzx | 59162d4fc233c690d5d6496d4f50dedc | record input (underwurlde) |
| t16.rzx | 9602e860ff663077be7d57fb19e56ab9 | record input (underwurlde) |
| t17.rzx | 65b4a7ce4c03f2127e74c315ffcf5e91 | record input (underwurlde) |
| t18.rzx | 36984012b3c860048b3de98e3c9fc3eb | record input (underwurlde) |
| t19.rzx | dddce99e1f7274e1c9e6fbb19088db7a | record input (underwurlde) |
| t20.rzx | fa2764459dd053439de6b86067aacf42 | record input (underwurlde) |
| t21.rzx | b71ff0683fd9418e9872f49312274c16 | record input (underwurlde) |
| t22.rzx | cacabdc880172176481f5abbf4c29275 | record input (underwurlde) |
| t23.rzx | cd9e25046dcd952ed3b781f73bc00d33 | record input (underwurlde) |
| t24.rzx | ddd125781373fb032828ac00cce5b815 | record input (underwurlde) |
| t25.rzx | 47ffbda181dc3791a887df3d411c93cb | record input (underwurlde) |
| t26.rzx | 7991879a5c34e5d74a303cbffd317fec | record input (underwurlde) |
| underwurlde.z80 | 9f2db0ec44da647aa1d7469f1f25ed67 | Derived exact archive bootstrap before USR26610 LDIR; NXC targets the original archive MD5 9a031797ed0cc96a9ec286ed22a32317. work/bootstrap.py reproduces this i |

## wanted_monty_mole - `wanted_monty_mole/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Wanted! Monty Mole (1984)(Gremlin Graphics Software).pok | d73cc82a028d65513861b279976bbde6 | record input (wanted_monty_mole) |
| Wanted! Monty Mole (1984)(Gremlin Graphics Software).tap | b0e0ce98a04c2372e679698f25fd56e1 | record input (wanted_monty_mole) |
| Wanted! Monty Mole (1984)(Gremlin Graphics Software).z80 | 2435c5b4870ee326f7ebab0de5efa4c2 | record input (wanted_monty_mole) |
| Wanted! Monty Mole.SCR | cd97095afb65334ee71ab150bb235981 | record input (wanted_monty_mole) |
| Wanted! Monty Mole.pok | 1a9186a6112976691403565463c4e6eb | record input (wanted_monty_mole) |
| fall.rzx | 71a93947aa283ed2d48dcd24c2f25624 | record input (wanted_monty_mole) |
| options.rzx | 68d471680d3ff5514e80c6f956568d99 | record input (wanted_monty_mole) |
| scripted.rzx | 99b61ddd5d9e5a2acf8f903c1f662d59 | record input (wanted_monty_mole) |
| wanted.rzx | ce1d095fb60fe61819b4954a49a9e3a2 | record input (wanted_monty_mole) |
| wantedold.rzx | b000db958867bcd4b873b6cbc18701d1 | record input (wanted_monty_mole) |

## yie_ar_kung_fu - `yie_ar_kung_fu/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| t1.rzx | 31cbfb60cdc2de6598f6e568b58db19a | record input (yie_ar_kung_fu) |
| t2.rzx | 9b486fa3ebffc7effccb602d5eb63bf4 | record input (yie_ar_kung_fu) |
| t3.rzx | 7fd960fd3c8da26737ed5f5a4f136a72 | record input (yie_ar_kung_fu) |
| yie_ar_kung_fu.pok | e27d85c207ecd80e900aa29ab0562c55 | two archive cheats checked against this release (games/yie_ar_kung_fu.md Cheats) |
| yie_ar_kung_fu.z80 | 954472db58451ab0183075154cd70169 | 128K edition (7FFD 0x17), from the pilot run |

## cisco_heat - `cisco_heat/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| cisco_heat.z80 | ff69b2836af7163b521d2ee2469c5a8c | the snapshot embedded in ciscoheat1.rzx (nexclash.py rzx extract) |
| Ciscoheat.tap | 7cf4c47830a587bb0d79fbbc72bb0992 | the player's tape, the NXC target (inputs.tapes, added 2026-12-01): its stage blocks are the tape banks the NXC 1.3 stage loader reads |
| cisco_heat_loading.scr | dcada32d9b00f736b583beae1cc4760d | the tape's SCREEN$ block (Ciscoheat.tap, block cisco$) |
| ciscoheat1.rzx | a17c44e0564db5129c1188ece12e3c12 | recording (the RZX archive) |
| ciscoheat2.rzx | 412f13d2cbcc5b44139c3499b2f61b0f | recording (the RZX archive) |
| ciscoheat3.rzx | b1385f5d1f8d19171072e4524259d4d1 | recording (the RZX archive) |
| ciscoheat4.rzx | df8b2f38c4d762a8a54828576230c9bf | recording (the RZX archive) |
| ciscoheat5.rzx | 2a083d71a982fe613e66241403101ca0 | recording (the RZX archive) |
| ciscoheat_end.rzx | 89d0e14c890da441c8541fb0685e8dc5 | recording (the RZX archive) |

## herberts_dummy_run - `herberts_dummy_run/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Herbert's Dummy Run (1985)(Mikro-Gen).z80 | b5570016396fc2ec823da33a2a095ba3 | TOSEC Herbert's Dummy Run (1985)(Mikro-Gen).z80, the target of the published nxc 1.5 |
| herbert_loading.scr | 9cf7ce8c786899f9aff11745d6c4a3fe | record input (herberts_dummy_run) |

## jetpac - `jetpac/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| enNextZX.rom | 8c34d957fb2cbbd0be423cea3b370fd5 | record input (jetpac) |

## kosmos - `kosmos/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Kosmos (1989)(Atlantis).tap | 0659cf9de38630962d0cb45fb3db77ab | record input (kosmos) |
| Kosmos (1989)(Atlantis).tzx | 259d90d83b30a590f4c2e969f988e232 | record input (kosmos) |
| Kosmos (1989)(Atlantis).z80 | 4065615456fa92b7f5eb0372828cfa00 | record input (kosmos) |
| Kosmos (1989)(Atlantis)[a].tap | 07d6f420979a917f291f0b83dbd794fe | record input (kosmos) |
| Kosmos (1989)(Atlantis)[a].z80 | fc23e88a05b8df159941a062ed3e6530 | record input (kosmos) |

## match_day - `match_day/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| enNextZX.rom | 8c34d957fb2cbbd0be423cea3b370fd5 | record input (match_day) |

## metabolis - `metabolis/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Metabolis (1985)(Gremlin Graphics Software).pok | 2b2405862cca23f8aee6ca0921e0efd9 | record input (metabolis) |
| Metabolis (1985)(Gremlin Graphics Software).tap | 847624804c9cd25ef7fc5e8c901fd722 | record input (metabolis) |
| Metabolis (1985)(Gremlin Graphics Software).z80 | 3ed7616a0f06647a0a97e0027291d897 | TOSEC Metabolis (1985)(Gremlin Graphics Software).z80, the target of the published nxc 1.0 (its IM 1 stack returns to the title wipe at E8A9) |
| metabolis-attract.rzx | b7f5d60529229c1b24f7d6779946888e | record input (metabolis) |
| metabolis-contact-start.z80 | 388268db8d2de934ef939ad0caa1d17d | record input (metabolis) |
| metabolis-contact.rzx | 1a500c69e65d76eb158b96d2322d2b09 | record input (metabolis) |
| metabolis-pickup-start.z80 | bd119febce7f3dec3258ef0b360e40ac | record input (metabolis) |
| metabolis-pickup.rzx | eea1b47321b161a9ff62cb539d1133e2 | record input (metabolis) |
| metabolis-rising-start.z80 | 8e16208fd9667a5978156884c91b9eb2 | record input (metabolis) |
| metabolis-rising.rzx | 112b3a1341373e156d981d941656a137 | record input (metabolis) |
| metabolis-rzx-start.z80 | 2e60d9c35a83857a4d6c0781522954e5 | record input (metabolis) |
| metabolis-title-start.z80 | 84dc18c09112b2b5ea0b0c41d9b91800 | record input (metabolis) |
| metabolis-wizard-exit-start.z80 | b103942ff2ef0f249990e093839dec87 | record input (metabolis) |
| metabolis-wizard-exit.rzx | c1485b5f7dc1100d7aa25f469b119a56 | record input (metabolis) |
| metabolis.rzx | cf63bd37e8b6e3e3eeac42ed31528849 | record input (metabolis) |
| metabolis.scr | 2aa792ea0cd7ab9e16cd47402caf48db | record input (metabolis) |

## quazatron - `quazatron/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Quazatron (1986)(Hewson Consultants)[aka Ziggurat].z80 | ac51eb58af87fdac9c0c7077db98c90a | TOSEC Quazatron (1986)(Hewson Consultants)[aka Ziggurat].z80 at CONTROL SELECTION, the target of the published nxc 1.5 |
| quazatron-b1.rzx | bb9741aaba7a874699c6ea60e160b743 | record input (quazatron) |
| quazatron-b2.rzx | c536eb67a0b6c3d06545cdae3468621d | record input (quazatron) |
| quazatron-c1.rzx | 50337166a31d83c806304a95b98ae48d | record input (quazatron) |
| quazatron-d1.rzx | dd231867886ffd979b3a605b59375f8b | record input (quazatron) |
| quazatron-r6.rzx | ea43f892ec385f2e22460c60b55a0272 | record input (quazatron) |
| quazatron-r7.rzx | 4190c2d786819c6f23d803f8b28fcc19 | record input (quazatron) |
| quazatron-r8.rzx | c6a31d30152bb416ae02667c8e754380 | record input (quazatron) |
| quazatron-t5.rzx | 1de474dcd3a66fc7062e653f03b40700 | record input (quazatron) |
| quazatron-u2.rzx | fd342b75a76c60bd8f9bddd506d89309 | record input (quazatron) |
| quazatron-u3.rzx | 253d5a5b2852fd1a3da5f537ccdbaec2 | record input (quazatron) |

## Fairlight (128K) - `fairlight/` (games/fairlight.md; software verified, CSpect / JNext play-checked, hardware untested)

Owner's fairlight128.rzx ec72430b (full playthrough, 102,513 frames; the verify recording) and Fairlight1.tap
da6da4d8 (owner's tape, not a build input); fairlight.z80 a6c8fa2e is the RZX's own embedded start snapshot,
extracted unchanged (user decision 2026-11-29). Stamped builds (rebuilt with the pace hooks): fairlight.nex 53c1d2e8 (the original game, its
seven paging OUT (FD),A sent to port 0x7FFD by alt ROM hooks, since a Next takes the game's ports 0x10FD..0x14FD
as 7FFD only at non-+3 timing with 1FFD decoding off) and fairlight_colour.nex 07b0a4ad (the same, plus figures in
a per-room body colour on a Layer 2 overlay above the untouched ULA). These replace the NR 0x82 builds (4d5bec59 /
772cf023), which crashed on ENTER on the owner's Next. Both play through the intro into the first room in JNext and
in CSpect (2026-11-30; CSpect needs 01 B7 poked at B600 in its memory, as its IM 2 bus byte is 0x00).

## rick_dangerous_2 - `rick_dangerous_2/` (files the toolkit record names, added 2026-11-30)

| File | MD5 | What |
|---|---|---|
| Rick Dangerous 2 (1990)(Micro Style)(128k).slt | bf75c20841c05e3cdc34524d1d0c0aed | record input (rick_dangerous_2) |
| Rick Dangerous 2 (1990)(Micro Style)(Side A).tzx | 3481ff6dbe9c6727ca3e6b89b032ae7b | record input (rick_dangerous_2) |
| Rick Dangerous 2 (1990)(Micro Style)(Side B).tzx | 80cb5c4df33634b75324431d5975b4ed | record input (rick_dangerous_2) |
| Rick Dangerous 2 (1990)(Micro Style).pok | 8dbcdb38b8cbd9eb318bcd9453b7ef71 | record input (rick_dangerous_2) |
| Rick Dangerous 2 (1990)(Micro Style).tap | c17a9e368a24030bd625458d39112910 | record input (rick_dangerous_2) |
| Rick_Dangerous_2_PAINTING_SPRITES.png | e2fec5ebb9a93eaf7aa46b93b14b2c69 | the owner's approved Enhanced painting |
| Rick_Dangerous_2_PAINTING_SPRITES_layout.json | 2afc096d1913b88748ff4abdd48943df | layout of the painting sheet |
| rick2-1.rzx | 054cd54042ae58c481615eee627dea40 | record input (rick_dangerous_2) |
| rick2-2.rzx | b6c6e21a00905e059d7f0d8dbca012c2 | record input (rick_dangerous_2) |
| rick2-3.rzx | 028ea72da3890c350f8cecc27d813dfb | record input (rick_dangerous_2) |
| rick2-4.rzx | c94e3880dcc1698fb0ef385a407ad4a7 | record input (rick_dangerous_2) |
| rick2-5.rzx | 092577d95c589dca21ec26ea098f2db2 | record input (rick_dangerous_2) |
| rick2-gates.rzx | 146838c9741ad77c287e6da4ce87e1a7 | record input (rick_dangerous_2) |
| rick_dangerous_2-checked.pok | 2d4bb364849cc900d2ae7654f4905877 | record input (rick_dangerous_2) |
| rick_dangerous_2_start.z80 | 1ea8e2db5aa8d72a98dcc1c4d3a9c2fb | record input (rick_dangerous_2) |

## elite_std - `elite_std/` (files the toolkit record names, added 2026-12-01)

| File | MD5 | What |
|---|---|---|
| elite_std_a.tap | dc48f02c5f7424da52a9819c4b76c15b | record input (elite_std): the standard Firebird "[a]" tape (Lenslok), the owner's file |
| elite_std_jcv.tap | 7357800e60f9e230a9a700985a015725 | record input (elite_std): the Joystick Club Version tape, the owner's file |
| elite_std_e128.tap | 213ca5957154bf1d3aa5b72448628ef2 | record input (elite_std): the original Firebird tape (Tape 1 of 2, Side B), the owner's file |
| elite_std.z80 | 8d08854de249de00f32819cf7afd07c4 | start state of elite_std_a.tap (`python -m nexclash.elite_std start elite_std_a.tap OUT.z80`; reproduced byte for byte) |

## dan_dare - `dan_dare/` (files the toolkit record names, added 2026-12-03; games/dan_dare.md; Dan Dare 1.0 is published on jattree/nxc)

| File | MD5 | What |
|---|---|---|
| dan_dare.z80 | f531730a5fe9f6584dc395daa092b9f3 | record input: the TOSEC .z80 below with PC at the game's entry 39000 and interrupts off (the BASIC loader's two key waits skipped; memory unchanged, so the .nxc's TOSEC .z80 and .tzx targets rebuild it) |
| dandare.rzx | d10d3bc1003d759fb10c005cb8064cfd | record input: intake recording from the title after the game's own start-up, 70,873 frames, sectors 1, 2, 4 and 5, the getaway and the high-score entry |
| dandare_mekon.rzx | 64b70bf4ac37eb329a1f74b3ecca9e9a | record input: machine-played in OverSpec from dandare.rzx's state at frame 50,800 (room 62, sector 5): room 63, the Mekon's hologram, the Treens' capture, a fade, sector 4 (1,010 frames) |
| dan_dare.pok | fba818fc27792464ae701ad03243a306 | record input, not a recording: the four cheats in the .nxc, original bytes as guards, each tested in replay |
| Dan Dare - Pilot of the Future (1986)(Virgin Games).z80 | b9326752759da57c7336b7ef0e218612 | the TOSEC snapshot (a target of the published .nxc) |
| Dan Dare - Pilot of the Future (1986)(Virgin Games).tzx | 28e10ee813efcede5c3694cce483482d | the TOSEC tape (a target of the published .nxc) |
| Dan Dare - Pilot of the Future (1986)(Virgin Games).tap | 9a7caf190348d2a4e8ce45e3efb45fa5 | the tape as a .tap |
| Dan Dare - Pilot of the Future (1986)(Virgin Games).pok | 73bb6ac48bb71677a6f0a309c704eb13 | the archive's cheat file |

## abadia_del_crimen - `abadia_del_crimen/` (files the toolkit record names, added 2026-12-16; games/abadia_del_crimen.md; La Abadia del Crimen 1.1 with its painted rooms in a .nxb, bleughb/nexclash #610)

| File | MD5 | What |
|---|---|---|
| Abadia del Crimen, La (1988)(Opera Soft)(128K)(ES)[a2].tzx | 0e97c3d574a4cecdeed09b895153df91 | record input: tape set 2, the [a2] release |
| Abadia del Crimen, La (1988)(Opera Soft)(128K)(ES)[a].tzx | 4d69a9142e83880c594fef478ca7fc33 | record input: tape set 1, the [a] release |
| abadia_del_crimen.pok | 058499ada719b3159bb429c34bd9f61d | record input: the cheats |
| abadia_del_crimen.rzx | f0e234bf9eec1a76e1dcf525d933d78e | record input: the recording the verify replays (277,028 frames) |
| abadia_del_crimen.z80 | c91bdbab66124f000879f1146f9c57ac | record input: the start snapshot |
| assets/art/ (9 files) | each in the record | record input: the painted figures and fonts (credits: games/abadia_del_crimen.md) |
| assets/hud/ (2 files) | each in the record | record input: the painted panel (credits: games/abadia_del_crimen.md) |
| assets/music/ (6 files) | each in the record | record input: the music the patch adds (credits: games/abadia_del_crimen.md) |
| assets/paint/ (301 files) | each in the record | record input: the painted figure fixes (credits: games/abadia_del_crimen.md) |
| assets/rooms/ (92 files) | each in the record | record input: the painted rooms the .nxb carries (credits: games/abadia_del_crimen.md) |

## way_of_the_tiger_1986_kixx - `way_of_the_tiger_1986_kixx/` (files the toolkit record names, added 2026-12-19; games/way_of_the_tiger_1986_kixx.md; first round, machine-played recording only)

| File | MD5 | What |
|---|---|---|
| way_of_the_tiger_1986_kixx.z80 | a933d0af2c9fc8ff18bf087a4db9ad54 | record input: the 48K game (Kixx), the user's snapshot |
| way_of_the_tiger_1986_kixx.rzx | 3241f3dbd7d5d307d6f2956c6cf3f16a | record input: machine-played recording, 6001 frames, a fight from about frame 253 (remove once the game is finished) |

## navy_seals - `navy_seals/` (files the toolkit record names, added 2026-12-19; games/navy_seals.md; bleughb/nexclash #510, draft)

| File | MD5 | What |
|---|---|---|
| navy_seals.z80 | e2dc6d0ab472ea80442991a6d7165db4 | record input: 128K loader snapshot with the game resident (7FFD 0x10) |

The record's recording (navy_seals.rzx, 90c16d54475b8bd4054c092545907c1e) is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## kokotoni_wilf_1984_elite_systems - `kokotoni_wilf_1984_elite_systems/` (files the toolkit record names, added 2026-12-19; games/kokotoni_wilf_1984_elite_systems.md; bleughb/nexclash #633)

| File | MD5 | What |
|---|---|---|
| kokotoni_wilf_1984_elite_systems.z80 | 87961dc4ef3ddad3df3851796ef34fa2 | record input: the game file (Kokotoni Wilf (1984)(Elite Systems).z80), used as the snapshot |

The record's recording (kokotoni_wilf_1984_elite_systems.rzx, 0ca676d5a3dc55470055ede8fdbaa92e) is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## spellbound_48k - `spellbound_48k/` (files the toolkit record names, added 2026-12-20; games/spellbound_48k.md)

| File | MD5 | What |
|---|---|---|
| spellbound_48k.z80 | fb01c612b5024474fc433c9f4c31652a | record input: the game file, used as the snapshot |

The record's recording (spellbound_48k.rzx, 5710793ecd99cb6ddda9a7adf4e4bbed) is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.
## rex - `rex/` (files the toolkit record names, added 2026-12-20; games/rex.md)

| File | MD5 | What |
|---|---|---|
| rex.z80 | 5645f738cec607b34cecba2ae114e038 | record input: the recording's own starting snapshot |
| rex_finish_proof.tar.xz | 4a6403d04c305ef1f54e54d53e593125 | finish-proof state pack (five snapshots) |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## zynaps - `zynaps/` (files the toolkit record names, added 2026-12-20; games/zynaps.md)

| File | MD5 | What |
|---|---|---|
| zynaps.z80 | de929eb17798c9bbcd5987e24b39dc3b | record input: the recording's own starting snapshot |
| zynaps_finish_proof.tar.xz | 409485e27e21f093d372d655f45b19da | finish-proof state pack (five snapshots) |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## ranarama - `ranarama/` (files the toolkit record names, added 2026-12-20; games/ranarama.md)

| File | MD5 | What |
|---|---|---|
| ranarama.z80 | 45c83c357784e36c1ea8ced9b114364c | record input: the recording's own starting snapshot |
| ranarama_finish_proof.tar.xz | f9dfd9f4deb6db008706ebd812b54191 | finish-proof state pack (five snapshots) |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## deathchase_1983_micromega_16k - `deathchase_1983_micromega_16k/` (files the toolkit record names, added 2026-12-20; games/deathchase_1983_micromega_16k.md; first round, machine-played recording only; bleughb/nexclash #657)

| File | MD5 | What |
|---|---|---|
| deathchase_1983_micromega_16k.z80 | 6c9c1deb4c4d6bf80105c0cd905a1250 | record input: the user's snapshot, as given to the runner |
| deathchase_1983_micromega_16k_finish_proof.tar.xz | 0f430dda4c3097358610da3a9b8bc420 | finish-proof state pack (four snapshots) |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## soldier_of_fortune_1988_firebird - `soldier_of_fortune_1988_firebird/` (files the toolkit record names, added 2026-12-20; games/soldier_of_fortune_1988_firebird.md; first round, machine-played recording only; bleughb/nexclash #662)

| File | MD5 | What |
|---|---|---|
| soldier_of_fortune_1988_firebird.z80 | f9290117141d491255eda522d313a6ef | record input: the user's snapshot, as given to the runner (a cracked copy, approved by the owner on 2026-12-20) |
| soldier_of_fortune_1988_firebird_finish_proof.tar.xz | f54f785db94561bfbeab6502df884b21 | finish-proof state pack (one snapshot) |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## action_force_2 - `action_force_2/` (files the toolkit record names, added 2026-12-21; games/action_force_2.md; a person's recording; bleughb/nexclash #658)

| File | MD5 | What |
|---|---|---|
| action_force_2.z80 | b470d299593deb5a917739c17de475a8 | record input: the user's snapshot, as given to the runner |
| action_force_2_finish_proof.tar.xz | 7e97a0cd6d24eb1940dabcab2aad3b14 | finish-proof state pack (five snapshots) |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## marsport - `marsport/` (files the toolkit record names, added 2026-12-21; games/marsport.md; a person's recording; bleughb/nexclash #678)

| File | MD5 | What |
|---|---|---|
| marsport.z80 | deb0b6d9c8ef21965976821fbbdf2467 | record input: the user's snapshot, as given to the runner |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## nebulus - `nebulus/` (files the toolkit record names, added 2026-12-21; games/nebulus.md; a person's recording; bleughb/nexclash #681)

| File | MD5 | What |
|---|---|---|
| nebulus.z80 | a9fdee5df2a9b6c334bcd71035e0216a | record input: the recording's own starting snapshot |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## dun_darach - `dun_darach/` (files the toolkit record names, added 2026-12-21; games/dun_darach.md; a person's recording; bleughb/nexclash #682)

| File | MD5 | What |
|---|---|---|
| dun_darach.z80 | 970d6a545bc8acf1cb564b67fc6ae399 | record input: the user's snapshot, as given to the runner |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## b_c_bill - `b_c_bill/` (files the toolkit record names, added 2026-12-21; games/b_c_bill.md; a person's recording; bleughb/nexclash #685)

| File | MD5 | What |
|---|---|---|
| b_c_bill.z80 | 68d24f06b5700d3d87ae785529aacb8c | record input: the recording's own starting snapshot, as given to the runner |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## mercenary - `mercenary/` (files the toolkit record names, added 2026-12-21; games/mercenary.md; a person's recording; bleughb/nexclash #707)

| File | MD5 | What |
|---|---|---|
| mercenary.z80 | f9edeeac6bbe7f3f3120aafe1c4287ed | record input: the recording's own starting snapshot, as given to the runner |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## mikie - `mikie/` (files the toolkit record names, added 2026-12-21; games/mikie.md; a person's recording; bleughb/nexclash #709)

| File | MD5 | What |
|---|---|---|
| mikie.z80 | feeee76dc3e5570480942c86a36c7202 | record input: the user's snapshot, as given to the runner |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## sir_fred - `sir_fred/` (files the toolkit record names, added 2026-12-21; games/sir_fred.md; a person's recording; bleughb/nexclash #716)

| File | MD5 | What |
|---|---|---|
| sir_fred.z80 | 91ae51b66ca148a1312b72d75bbabdf0 | record input: the recording's own starting snapshot |
## pogo - `pogo/` (files the toolkit record names, added 2026-12-22; games/pogo.md; a person's recording; bleughb/nexclash #728)

| File | MD5 | What |
|---|---|---|
| pogo.z80 | 4591ddcb067f5e7c23693dc1c502ecfb | record input: the recording's own starting snapshot, as given to the runner |
| pogo_top500.z80 | bdecc30205aa783e0b1c15230db9aa85 | the file to process: the 48K snapshot listed for Pogo in docs/TOP500.md |
## hudson_hawk - `hudson_hawk/` (files the toolkit record names, added 2026-12-22; games/hudson_hawk.md; a person's recording; bleughb/nexclash #726)

| File | MD5 | What |
|---|---|---|
| hudson_hawk.z80 | 89aa30f2824f9f5c54e75ac87c2d8d0d | record input: the recording's own starting snapshot, as given to the runner |
| hudson_hawk_top500.z80 | 9e8cfbae767c30164536a4bb82548ab1 | the file to process: the 128K snapshot listed for Hudson Hawk in docs/TOP500.md |
## terramex - `terramex/` (files the toolkit record names, added 2026-12-22; games/terramex.md; a person's recording; bleughb/nexclash #724)

| File | MD5 | What |
|---|---|---|
| terramex.z80 | 24df469c9de54d9e0d8c9a7f0a4be062 | record input: the recording's own start snapshot, as given to the runner |
## terra_cresta - `terra_cresta/` (files the toolkit record names, added 2026-12-22; games/terra_cresta.md; a person's recording; bleughb/nexclash #734)

| File | MD5 | What |
|---|---|---|
| terra_cresta.z80 | 4f8a2f026db9aed1c192bc5eff1a9531 | record input: the recording's own starting snapshot, as given to the runner |
| terra_cresta_top500.z80 | 994ff69fd1c8d2b41d756d9249669ced | the file to process: the 128K snapshot listed for Terra Cresta in docs/TOP500.md |
## preliminary_monty - `preliminary_monty/` (files the toolkit record names, added 2026-12-22; games/preliminary_monty.md; a person's recording; bleughb/nexclash #733)

| File | MD5 | What |
|---|---|---|
| preliminary_monty.z80 | ecf020548a34856a5a627885a73e8cbd | record input: the recording's own starting snapshot, as given to the runner |
| preliminary_monty_top500.tap | 92814051271e5635acca284c5c814d4a | the file to process: the 128K tape listed for Preliminary Monty in docs/TOP500.md |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## marauder - `marauder/` (files the toolkit record names, added 2026-12-23; games/marauder.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| marauder.z80 | 758b6aee4ac65d214fa44939c506e8b1 | record input and the file to process: Battlecar Marauder (1988)(Hewson Consultants)(128K), the loader at its PAUSE |
| marauder_start.z80 | 3fd984a29028960547df250a8f32bd0d | the start snapshot the build is made from: the file above run on to 0xFC0F by the engine's start_state() |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## ms_pac_man - `ms_pac_man/` (files the toolkit record names, added 2026-12-22; games/ms_pac_man.md; a person's recording; bleughb/nexclash #736)

| File | MD5 | What |
|---|---|---|
| ms_pac_man.z80 | cd7f7badb838c259162f2fed21b91208 | record input: the recording's own starting snapshot, as given to the runner |
| ms_pac_man_top500.z80 | 2b35f942df31fa1c79f171041254b3ad | the file to process: the snapshot listed for Ms. Pac-Man in docs/TOP500.md |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## brian_bloodaxe - `brian_bloodaxe/` (files the toolkit record names, added 2026-12-23; games/brian_bloodaxe.md; a person's recording; bleughb/nexclash #793)

| File | MD5 | What |
|---|---|---|
| brian_bloodaxe.z80 | eac8dcac7212fae0e453afd53c9579b6 | record input: the recording's own starting snapshot, as given to the runner |
| brian_bloodaxe_top500.z80 | c222374bdbcba93c681f78acd49a63e5 | the file to process: the snapshot listed for Brian Bloodaxe in docs/TOP500.md |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## rebelstar - `rebelstar/` (files the toolkit record names, added 2026-12-22; games/rebelstar.md; a machine recording; bleughb/nexclash #723)

| File | MD5 | What |
|---|---|---|
| rebelstar.z80 | e50757c74ed3ee5d2aa5e10c28d0822b | record input: Rebelstar, 1 player, the file to process |

The record's recording (played by the machine) is not added here. It is kept locally by the maintainer.

## trashman - `trashman/` (files the toolkit record names, added 2026-12-23; games/trashman.md; a person's recording; bleughb/nexclash #790)

| File | MD5 | What |
|---|---|---|
| trashman.z80 | 26132646c91db7ac60a3c9d7003498da | record input: the recording's own start snapshot, as given to the runner |
| trashman_top500.z80 | 88aa5d217d0a099bcdcff6d0c05fb8f1 | the file to process: the snapshot listed for Trashman in docs/TOP500.md |
## dustin - `dustin/` (files the toolkit record names, added 2026-12-23; games/dustin.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| dustin.z80 | 99d8cf044b5daa91704de16917d0773b | record input: the recording's own starting snapshot, as given to the runner |
| dustin_1987_dinamic.z80 | 26b652ac017f8c25e481ae10edc3d70b | the file to process: Dustin (1987)(Dinamic)(ES)(en) |
## turmoil - `turmoil/` (files the toolkit record names, added 2026-12-23; games/turmoil.md; a person's recording; bleughb/nexclash #791)

| File | MD5 | What |
|---|---|---|
| turmoil.z80 | fbe33905aaea8b836f463dd456dac8dd | record input: the recording's own start snapshot, at the title |
| turmoil_top500.z80 | 923e09bd085183f04e88bc3f288d902b | the file to process: the snapshot listed for Turmoil in docs/TOP500.md |
## alter_ego - `alter_ego/` (files the toolkit record names, added 2026-12-23; games/alter_ego.md; a person's recording; bleughb/nexclash #789)

| File | MD5 | What |
|---|---|---|
| alter_ego.z80 | 5de3d4570e80a2b9c551cddae93d84fa | record input: the recording's own starting snapshot, as given to the runner |
| alter_ego_top500.tzx | 7e2986acd5d0c31879e69b25e0d9c62b | the file to process: the tape listed for Alter Ego in docs/TOP500.md |
## nether_earth - `nether_earth/` (files the toolkit record names, added 2026-12-21; games/nether_earth.md; a person's recording; bleughb/nexclash #687)

| File | MD5 | What |
|---|---|---|
| nether_earth.z80 | c4856e4542e124db2b251e2ed7c35f1c | record input: the recording's own starting snapshot |
| nether_earth_finish_proof.tar.xz | 8915e2809cb560bcf4ea35d283d45a2e | finish-proof state pack (five snapshots) |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## Record inputs filled in 2026-12-19

Snapshots and tapes that nexclash records (docs/records/*.json) cite but that were not here. Each file is
byte-identical (MD5) to the record. Recordings the records cite are not added: they stay private.

| Folder | File | MD5 | Record(s) |
|---|---|---|---|
| alien_8 | Alien 8 (1985)(Ultimate Play The Game)[a2].z80 | 2aae69e0ba3666c94431bb82324be190 | alien_8_ed2aae69 |
| alien_8 | Alien 8 (1985)(Ultimate Play The Game)[a3].z80 | ec9e7517a4ad7c34183a51cf7881f49a | alien_8_edec9e75 |
| alien_8 | Alien 8 (1985)(Ultimate Play The Game)[a4].z80 | 73048ab155c23713d2f8b806ea17e3e6 | alien_8_ed73048a |
| alien_8 | Alien 8 (1985)(Ultimate Play The Game)[a5].z80 | 1668bd331c78713ba1808ac1e3742e01 | alien_8_ed1668bd |
| alien_8 | Alien 8 (1985)(Ultimate Play The Game)[a].z80 | 4c9ce48773feff7c26ed5ae00a2285cb | alien_8_ed4c9ce4 |
| alien_8 | Alien 8 (1985)(Ultimate Play The Game)[t +2][b].z80 | 105c167f95c7e0cc2d66c86092844814 | alien_8_ed105c16 |
| antiquity_jones | antiquity_jones.z80 | 1876f55c485e38990c6091d3c1a4a347 | antiquity_jones |
| arkanoid | Arkanoid (1987)(Imagine)[a3].z80 | c47b79a715596ea65047811938c55fff | arkanoid_edc47b79 |
| arkanoid | Arkanoid (1987)(Imagine)[a4].z80 | 86f0e32d616efdff5bcac3901e99afac | arkanoid_ed86f0e3 |
| arkanoid | Arkanoid (1987)(Imagine)[h].z80 | 093fe824549635ef5326860fb6240d08 | arkanoid_ed093fe8 |
| army_moves | Army Moves (1987)(Imagine)(128K)[a][re-release].z80 | cf15487ab78f6a54006a4b45d2cfc872 | army_moves_edcf1548 |
| auf_wiedersehen_monty | Auf Wiedersehen Monty (1987)(Gremlin Graphics)(128K).z80 | fe2564a9bf18456d0857806c6219125f | auf_wiedersehen_monty_edfe2564 |
| automania | automania.z80 | c35d3720f4cfde2d02ece37d6a0f539b | automania |
| barbarian_the_ultimate_warrior | barbarian_the_ultimate_warrior.z80 | 7958abbaea66f9e9622803929099d7f6 | barbarian_the_ultimate_warrior |
| bomb_jack | Bomb Jack (1986)(Elite Systems)[a2].z80 | 85c3f2c0f77cbf52054cb15c5ef51c0c | bomb_jack_ed85c3f2 |
| bomb_jack | Bomb Jack (1986)(Elite Systems)[a4].z80 | aefb79ba2049584a92e18fad64e07501 | bomb_jack_edaefb79 |
| bomb_jack | Bomb Jack (1986)(Elite Systems)[a5].z80 | 2f4b3573a7a99817af7340aaaaa6e16b | bomb_jack_ed2f4b35 |
| bomb_jack | Bomb Jack (1986)(Elite Systems)[a6].z80 | 237abca783178f3a3d20439bc2ff934c | bomb_jack_ed237abc |
| bomb_jack | Bomb Jack (1986)(Elite Systems)[a7].z80 | a6520882fa5326759adb45decc82ca4f | bomb_jack_eda65208 |
| bomb_jack | Bomb Jack (1986)(Elite Systems)[a8].z80 | 16f1f5ed7545623131cb8ac9a6a83872 | bomb_jack_ed16f1f5 |
| bomb_jack | Bomb Jack (1986)(Elite Systems)[a].z80 | f694995c16cde9991e87d1c460f556f1 | bomb_jack_edf69499 |
| bomb_jack | Bomb Jack (1986)(Elite Systems)[t +2].z80 | 02f8a6ccfb87ce4f604027062311d0c6 | bomb_jack_ed02f8a6 |
| bomb_jack | Bomb Jack (1986)(Elite Systems)[t].z80 | dfeabe1b0b2d2ac98089e8e03c745b8c | bomb_jack_eddfeabe |
| booty | Booty (1984)(Firebird)[a2].z80 | 5f2b225440160da5bfb9878d901a8406 | booty_ed5f2b22 |
| booty | Booty (1984)(Firebird)[a3].z80 | 89b5a7ff9477f9a90ab712414b0827e5 | booty_ed89b5a7 |
| booty | Booty (1984)(Firebird)[a4].z80 | 7d3eba51dd6ea0dbd7266fca58fa3f55 | booty_ed7d3eba |
| booty | Booty (1984)(Firebird)[a].z80 | 15bcfe4381c986e8be36c0bc232bc810 | booty_ed15bcfe |
| booty | Booty - Hidden Game (1984)(Firebird).z80 | 4843c17cf5d551238c6a80942897cae5 | booty_ed4843c1 |
| bubble_bobble | Bubble Bobble (1987)(Firebird)(128K).z80 | 44c393d6bdc2be3e5769de10bf43308f | bubble_bobble_ed44c393 |
| bubble_bobble | Bubble Bobble (1987)(Firebird)(128K)[a2].z80 | f7fe679f36ad78e871a10d5e142100ac | bubble_bobble_edf7fe67 |
| bubble_bobble | Bubble Bobble (1987)(Firebird)(128K)[a].z80 | a5b862f47634b577c7d1973cc6fefbc2 | bubble_bobble_eda5b862 |
| chase_hq | Chase H.Q. (1989)(Ocean)(128K)[a2].z80 | 37e44358efe627bebb65b42595b930a0 | chase_hq_ed37e443 |
| chase_hq | chasehqnew.z80 | f5e98b09d700b2b438bb318df4d5e6e6 | chase_hq_edf5e98b |
| cobra | Cobra (1986)(Ocean)[a2].z80 | 800e5a617931016803ef1b512dd20d24 | cobra_ed800e5a |
| cobra | Cobra (1986)(Ocean)[a3].z80 | 35b0a0208220702cad998c4d0e45ba16 | cobra_ed35b0a0 |
| cobra | Cobra (1986)(Ocean)[a].z80 | b02fd23b79b61116b975452e09563230 | cobra_edb02fd2 |
| comando_quatro | Comando Quatro (1989)(Zigurat)(ES)[a2].z80 | 92a8f725b5c7e595340c572b3cd0c578 | comando_quatro_ed92a8f7 |
| comando_quatro | Comando Quatro (1989)(Zigurat)(ES)[a].z80 | 5708b46344cded5ec5d41a04a2a722e1 | comando_quatro_ed5708b4 |
| cookie | Chef, Lo (1985)(Xor Soft)(16K)(HR)(it)[aka Cookie].z80 | 427bc019f998899b3e0be89094b2faf6 | cookie_ed427bc0 |
| cookie | Cookie (1983)(Ultimate Play The Game)(16K).z80 | aacb4de0c1345fffa573868d82b80262 | cookie_edaacb4d |
| cookie | Cookie (1983)(Ultimate Play The Game)(16K)[a3].z80 | e08b3dbc49d17d44492ae877c72adda8 | cookie_ede08b3d |
| cookie | Cookie (1983)(Ultimate Play The Game)(16K)[a4].z80 | 5cb948a734a1740b726fa54f03730f12 | cookie_ed5cb948 |
| cybernoid | Cybernoid - The Fighting Machine (1988)(Hewson Consultants)(128K)[a2].z80 | 816369c2a167ea77575f8af0617423fa | cybernoid_ed816369 |
| cybernoid | Cybernoid - The Fighting Machine (1988)(Hewson Consultants)(128K)[a3].z80 | b19e9f13adee1cd3eb6cdc76239bea51 | cybernoid_edb19e9f |
| cybernoid | Cybernoid - The Fighting Machine (1988)(Hewson Consultants)(128K)[a].z80 | 3381e00ad08dbb3f1227b88044f0bd9e | cybernoid_ed3381e0 |
| cybernoid_ii_the_revenge | cybernoid_ii_the_revenge.z80 | 19fc9e4d3f2282677047a61024447e1b | cybernoid_ii_the_revenge |
| dingo | dingo.z80 | daea2cb7fbb43a54f4f495628023e04d | dingo |
| dizzy_ultimate_cartoon_adventure | Dizzy - The Ultimate Cartoon Adventure (1987)(Code Masters).tzx | 8e405b0255997bcc3714cb26e7359160 | dizzy1 |
| dragontorc | dragontorc.z80 | f0f66518b12716265212f51a899ff8ba | dragontorc |
| druid | druid.z80 | 9670a5a8420b6df7aa660207b1167afd | druid |
| dynamite_dan_2 | Dynamite Dan II - Dr Blitzen and the Islands of Arcanum (1986)(Mirrorsoft).z80 | ecfbbe342bb79abefbdeb0e2c3ddfdbc | dynamite_dan_2_edecfbbe |
| dynamite_dan_2 | Dynamite Dan II - Dr Blitzen and the Islands of Arcanum (1986)(Mirrorsoft)[a2].z80 | d61800ff11e28bb1298ee0370f0846c1 | dynamite_dan_2_edd61800 |
| dynamite_dan_2 | Dynamite Dan II - Dr Blitzen and the Islands of Arcanum (1986)(Mirrorsoft)[a].z80 | 01519723cdc8e71c0dbae5dbecc0bc04 | dynamite_dan_2_ed015197 |
| el_misterio_del_nilo | el_misterio_del_nilo.z80 | bcb84cd5e5dccd65f394ae41c62d904e | el_misterio_del_nilo |
| elite_std | elite_std_e128.z80 | 250b06c542aad15403ac98e83b2ba45f | elite_std |
| elite_std | elite_std_jcv.z80 | 6234b05d08dac50fccf60c9e6b668c4e | elite_std |
| eugene_lord_of_the_bathroom | eugene_lord_of_the_bathroom.z80 | be8f38faaafcb0717d7ea21fe5b43ccc | eugene_lord_of_the_bathroom |
| finders_keepers | Finders Keepers (1985)(Mastertronic)[a2][Magic Knight 1].z80 | 312117792bb0b7e7e279af4a00df7bd2 | finders_keepers_ed312117 |
| finders_keepers | Finders Keepers (1985)(Mastertronic)[a][Magic Knight 1].z80 | 461b09410c4830be9ab8cee4c7a3e560 | finders_keepers_ed461b09 |
| fred | Fred (1983)(Indescomp)(es).tap | c5da29e9c6c77eacaeb2a691e54c6ea5 | fred |
| fred | fred.z80 | 19d41a3b558a17891b8dc62ecc6df973 | fred |
| freddy_hardest | freddy_hardest.z80 | 865bbea7dd54c334f5ae41c24a0f2096 | freddy_hardest |
| galaxians | galaxians.z80 | e52f2171c0559eb1afc4dc71250a9003 | galaxians |
| game_over | Game Over (1987)(Imagine)(128K)[a][re-release].z80 | 0b9f530ce1b60de78c712d6e05182138 | game_over_ed0b9f53 |
| green_beret | Green Beret (1986)(Imagine)[a2].z80 | 131169d79a26dcd1163ca1421b2df398 | green_beret_ed131169 |
| gunrunner | Gunrunner (1987)(Hewson Consultants)[a2].z80 | d47a6ad977bde5729ab7f38d2e4844df | gunrunner_edd47a6a |
| gunrunner | Gunrunner (1987)(Hewson Consultants)[a].z80 | fce9a80a6820abf1b974e3513d0c25ba | gunrunner_edfce9a8 |
| h_e_r_o | h_e_r_o.z80 | 2a562432b458a7fd413a1341c2d4f5ef | h_e_r_o |
| hard_drivin | Hard Drivin' (1989)(Domark)(128K)[a2].z80 | b67660575665b3924dc390939e9f2e6e | hard_drivin_edb67660 |
| hard_drivin | Hard Drivin' (1989)(Domark)(128K)[a].z80 | 7e98f70e4913980007a2556ff66f3d8f | hard_drivin_ed7e98f7 |
| heartbroken | Heartbroken (1989)(Atlantis).z80 | 4e9c61f02248b3abe77c96c44991022a | heartbroken_ed4e9c61 |
| heartbroken | Heartbroken (1989)(Atlantis)[a2].z80 | f40c537329169fb9f01bc32087580e2a | heartbroken_edf40c53 |
| heartbroken | Heartbroken (1989)(Atlantis)[a].z80 | f343f7a018610894bc51ade467631c36 | heartbroken_edf343f7 |
| heartbroken | Heartbroken - Adventure 3 (1989)(Atlantis).z80 | dffdc966d377332fa98e79156da9443a | heartbroken_eddffdc9 |
| heartland | Heartland (1986)(Odin Computer Graphics)[a][aka Kimera].z80 | 7758a2921419fc893184ae47ed6d5d8c | heartland_ed7758a2 |
| international_karate | international_karate.z80 | 0cb0df334d620ece5a5315a26cf75d77 | international_karate |
| into_the_eagles_nest | Into the Eagle's Nest (1987)(Pandora)(128K).z80 | 4e98fbc006edd2f1f867fcb18dbb2e7b | into_the_eagles_nest_ed4e98fb |
| jack_the_nipper_2 | Jack the Nipper II - In Coconut Capers (1987)(Gremlin Graphics)[a].z80 | 812f365c792c8af30edafcf227843a96 | jack_the_nipper_2_ed812f36 |
| jet_set_willy_2 | jet_set_willy_2.z80 | f7acb5c357c1d1dbb0be3a241c3571f5 | jet_set_willy_2 |
| karnov | karnov.z80 | 4417d345e7135a0ec71abebb3d7f6f11 | karnov |
| kinetik | kinetik.z80 | 2d4973a614506a1770a4f54f561d75a2 | kinetik |
| krakout | krakout.z80 | 34bbbf0df47b6d92aba68443bfaeab4b | krakout |
| la_espada_sagrada | game.z80 | 58d729d27af5f8600bec88525e901930 | la_espada_sagrada |
| lightforce | lightforce.z80 | 9319573580e2aa892ac17e9878ecc63d | lightforce |
| majikazo | majikazo.z80 | 9352359fc4bdc49cc4cb4bd582627cba | majikazo |
| martianoids | Martianoids (1987)(Ultimate Play The Game)[a2].z80 | 77c81639384039e8a3b3703abab60400 | martianoids_ed77c816 |
| martianoids | Martianoids (1987)(Ultimate Play The Game)[a].z80 | 670bd0705338ccc122498495a2b56ece | martianoids_ed670bd0 |
| match_day_2 | Match Day II (1987)(Ocean).z80 | 5d92f9a6e16d5eba3aebd1422e80f234 | match_day_2_ed5d92f9 |
| match_point | match_point.z80 | fb1384ea5153e2f521197e8df1589915 | match_point |
| monty_is_innocent | Monty is Innocent (1985)(Gremlin Graphics)[a2].z80 | adfc6ead27ffcc0128c055359e0171e1 | monty_is_innocent_edadfc6e |
| monty_on_the_run | Monty on the Run (1985)(Gremlin Graphics)[a2].z80 | 4261a8868b349e374bcf0a8e3c5250e9 | monty_on_the_run_ed4261a8 |
| monty_on_the_run | Monty on the Run (1985)(Gremlin Graphics)[a3].z80 | dd8b019ed6bcee0067ac3c853a165bf7 | monty_on_the_run_eddd8b01 |
| nightshade | Nightshade (1985)(Ultimate Play The Game)[a].z80 | b5a94b59f4739112c4a33095ff53d436 | nightshade_edb5a94b |
| north_star | North Star (1988)(Gremlin Graphics)[a].z80 | 1f8f8920e9d67e2d42d35f32fd0780ba | north_star_ed1f8f89 |
| olli_and_lissa_2 | Olli & Lissa II - Halloween (1990)(Silverbird).z80 | eee72f5edf87023463f681fa5f27fadd | olli_and_lissa_2_edeee72f |
| olli_and_lissa_3 | Olli & Lissa 3 (1989)(Cartoon Time)(48K-128K)[a].z80 | ae51d9b474bb9360273a43d2c4e31166 | olli_and_lissa_3_edae51d9 |
| pentagram | Pentagram (1986)(Ultimate Play The Game)[a2].z80 | 0d15604f65e8e767b8e82a69d2b6f75c | pentagram_ed0d1560 |
| pentagram | Pentagram (1986)(Ultimate Play The Game)[a].z80 | 3932d537273f3e69affd0a244f7fbfd1 | pentagram_ed3932d5 |
| phantis | Game Over 2 (1988)(Dinamic)(ES)(en)(Part 1 of 2)[a][aka Phantis][re-release].z80 | 159e88dde74bee48f761b48e96882e27 | phantis_ed159e88 |
| platoon | Platoon (1988)(Ocean)(128K)[a2].z80 | 12b2b90720c396c1aa5dbe768a880ed5 | platoon_ed12b2b9 |
| platoon | Platoon (1988)(Ocean)(128K)[a].z80 | 16b769560640277c75cd1111aa4720cc | platoon_ed16b769 |
| pssst | Pssst (1983)(Ultimate Play The Game)(16K)[a2].z80 | 9fe5c9d81e6a35a0e4149965be1a6d03 | pssst_ed9fe5c9 |
| quazatron | Quazatron (1986)(Hewson Consultants)[a][aka Ziggurat].z80 | 268b4702aa2254d61e8af027c66a3ed2 | quazatron_ed268b47 |
| robocop | RoboCop (1988)(Ocean)(128K)[a].z80 | ca7328a9629792941b496d38d246209c | robocop_edca7328 |
| sabre_wulf | Sabre Wulf (1984)(Ultimate Play The Game)[a].z80 | fcacee5adc4ead0cdb3d6beb0a7ea295 | sabre_wulf_edfcacee |
| sir_lancelot | sir_lancelot.z80 | 1432a6fb752b43ef1f22df8c3d0f17c3 | sir_lancelot |
| snare | snare.z80 | 96320f0872f7e700adb5b2a8f7311ac6 | snare |
| solomons_key | Solomon's Key (1987)(U.S. Gold)[a2].z80 | 30c09e174a89ab98e46ca7ba4d3f576c | solomons_key_ed30c09e |
| solomons_key | Solomon's Key (1987)(U.S. Gold)[a3].z80 | e0faa3bc422e37ed5e2f6b877bb40ef1 | solomons_key_ede0faa3 |
| solomons_key | Solomon's Key (1987)(U.S. Gold)[a].z80 | e48110aba3375918dd2f04be867e4573 | solomons_key_ede48110 |
| stormbringer | Stormbringer (1987)(Mastertronic Added Dimension)(128K)[a][Magic Knight 4].z80 | 8b8b533bb9dce4597c8a9932487e19f5 | stormbringer_ed8b8b53 |
| switchblade | switchblade.z80 | 5d4d9ae7e5d6e3dde81c01ff84dcf02d | switchblade |
| the_sacred_armour_of_antiriad | the_sacred_armour_of_antiriad.z80 | d56dd787554fb27e4dc8d20bd8cced91 | the_sacred_armour_of_antiriad |
| three_weeks_in_paradise | three_weeks_in_paradise.z80 | de1c4f383ec6a0b50dc2ffbda12eea66 | three_weeks_in_paradise |
| thunderbirds | thunderbirds.z80 | 0252b9ae70c3612075065c446722fcc5 | thunderbirds |
| tranz_am | Tranz Am (1983)(Ultimate Play The Game)(16K)[a].z80 | 762ef97612a1eb4b774dceee86810270 | tranz_am_ed762ef9 |
| treasure_island_dizzy | Dizzy 2 - Treasure Island Dizzy (1989)(Code Masters)(128K)[a2].z80 | be18ee7415e74507bd635fd3884f2fda | treasure_island_title_edbe18ee |
| treasure_island_dizzy | Dizzy 2 - Treasure Island Dizzy (1989)(Code Masters)(128K)[a].z80 | 54ded478832d8aa21f967481180835ce | treasure_island_title_ed54ded4 |
| treasure_island_dizzy | Dizzy 2 - Treasure Island Dizzy (1989)(Code Masters)(128K)[tr ru].z80 | 270e7fa251666b7ca33bf1697a5bf4d0 | treasure_island_title_ed270e7f |
| treasure_island_dizzy | Dizzy 2 - Treasure Island Dizzy (1989)(Code Masters)(48K-128K)[a2].z80 | 217c3a498a67818cd1fa05d3ada18ba8 | treasure_island_title_ed217c3a |
| treasure_island_dizzy | Dizzy 2 - Treasure Island Dizzy (1989)(Code Masters)(48K-128K)[a3].z80 | 8a6944812194ccb62a4d39238ce87140 | treasure_island_title_ed8a6944 |
| treasure_island_dizzy | Dizzy 2 - Treasure Island Dizzy (1989)(Code Masters)(48K-128K)[a].z80 | 314d0e905cdb3579530786cd26071805 | treasure_island_title_ed314d0e |
| uridium_plus | uridium_plus.z80 | c170ba9008d1e64d5d267201c199f787 | uridium_plus |
| wanted_monty_mole | Wanted - Monty Mole (1984)(Gremlin Graphics)[a2].z80 | 6ab6aa248f87daf168e91afcfc00bade | wanted_monty_mole_ed6ab6aa |
| wanted_monty_mole | Wanted - Monty Mole (1984)(Gremlin Graphics)[a].z80 | c5a70bab3456054e82c8482767829ae6 | wanted_monty_mole_edc5a70b |
| where_time_stood_still | where_time_stood_still.z80 | 4afb5d737841e1f9c3eaf396b6af8c87 | where_time_stood_still |
| who_dares_wins_ii | who_dares_wins_ii.z80 | 267d194b9d36f01b1e19ce05da21e4fe | who_dares_wins_ii |
| yie_ar_kung_fu | Yie Ar Kung-Fu (1985)(Imagine)(128K)[a].z80 | 241926b4526de5b6bfdab747a001b71e | yie_ar_kung_fu_ed241926 |

## mad_mix_game - `mad_mix_game/` (files the toolkit record names, added 2026-12-23; games/mad_mix_game.md; a person's recording; bleughb/nexclash #796)

| File | MD5 | What |
|---|---|---|
| mad_mix_game.z80 | d67e371de0b2d25aeb775fcc6ab54ed1 | record input: the recording's own start state, at the title menu |
| Mad Mix Game (1988)(Topo Soft)(ES).tzx | 842193c6b4706b9d2505742e54150390 | the file to process |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## quadrax - `quadrax/` (files the toolkit record names, added 2026-12-23; games/quadrax.md; a person's recording; bleughb/nexclash #795)

| File | MD5 | What |
|---|---|---|
| quadrax.z80 | 8cbc78f0b8c92f7916f0c6287f295e52 | record input and the file to process: the 48K snapshot listed for Quadrax in docs/TOP500.md, at the title menu |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## zombie_calavera_prologue - `zombie_calavera_prologue/` (files the toolkit record names, added 2026-12-23; games/zombie_calavera_prologue.md; a person's recording; bleughb/nexclash #799)

| File | MD5 | What |
|---|---|---|
| zombie_calavera_prologue.z80 | 57e45ce79cfe07152c98c9a62a91cb72 | record input: the start state the record builds from |
| Zombie Calavera Prologue (2010)(Ubhres Productions)(ES)(en).tzx | c89c7eee30ef5a0ba78300e502dac231 | the file to process |
## bounder - `bounder/` (files the toolkit record names, added 2026-12-23; games/bounder.md; a person's recording; bleughb/nexclash #797)

| File | MD5 | What |
|---|---|---|
| bounder.z80 | baa6d4355f29343d4943a2612e35b877 | record input: the tape below, loaded, at the title |
| Bounder (1986)(Gremlin Graphics)[a].tzx | 8dd842aa780c97f66a94d158fda567b6 | the file to process |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.


## laser_squad - `laser_squad/` (files the toolkit record names, added 2026-12-23; games/laser_squad.md; a person's recording; bleughb/nexclash #806)

| File | MD5 | What |
|---|---|---|
| laser_squad.z80 | 02c7dc2326bc66ff3400516b5fa35971 | record input and the file to process: the publisher's tape (Laser Squad (1988)(Target Games).tap, MD5 b7816966412edb08b1dc3a5f086cb7cb) loaded on a 128K with scenario 2 chosen, at the controls menu |
## la_corona_encantada - `la_corona_encantada/` (files the toolkit record names, added 2026-12-23; games/la_corona_encantada.md; a person's recording; bleughb/nexclash #804)

| File | MD5 | What |
|---|---|---|
| la_corona_encantada.z80 | 85e97d9f6f675c0304311098866cede4 | record input: the file to process loaded in the simulator, at the state the tape leaves |
| la_corona_encantada.tzx | d699fd62aa960e518f97611d0b5cf851 | the file to process: the tape listed for La Corona Encantada (48K-128K, Spanish and English) |
## thrust - `thrust/` (files the toolkit record names, added 2026-12-23; games/thrust.md; a person's recording; bleughb/nexclash #803)

| File | MD5 | What |
|---|---|---|
| thrust.z80 | 54335a1e131a4b2d4e7b391b8b9420a3 | record input: the recording's own start snapshot |
| thrust_top500.z80 | 1c6cef741d9ba59bca6d1bb9c850b42f | the file to process: the snapshot listed for Thrust in docs/TOP500.md |

## Fantastic Voyage (128K snapshot) - `fantastic_voyage/` (games/fantastic_voyage.md; beta)

| File | MD5 | What |
|---|---|---|
| fantastic_voyage.z80 | f8cb45c3c3eb74f38ab322272007e304 | start state of the recording, at the menu; the record builds from it |
| Fantastic Voyage (1984)(Quicksilva).z80 | 7281f900314c1bc45eed6ee7586e5ce3 | the file to process: a 48K snapshot of the same code at another moment |

The recording (fantastic_voyage.rzx, 5046a14d03471c6d255f8061355fc90a, 108,048 frames) stays local.
## batman_the_caped_crusader - `batman_the_caped_crusader/` (files the toolkit record names, added 2026-12-23; games/batman_the_caped_crusader.md; a person's recording; bleughb/nexclash #800)

| File | MD5 | What |
|---|---|---|
| batman_the_caped_crusader.z80 | 8cc5339d70a3f1ff6daec4810a46ac98 | record input: the 128K start state, on a card before the menu |
| Batman - The Caped Crusader - A Fete Worse than Death (1988)(Ocean).tap | 8be51d8ece04f9c5d9c2afcc006ddaec | the file to process |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## pippo - `pippo/` (files the toolkit record names, added 2026-12-23; games/pippo.md; a person's recording; bleughb/nexclash #809)

| File | MD5 | What |
|---|---|---|
| pippo.z80 | ee60fc5434ac6c07efa815152f69ae0a | record input: the recording's own state at frame 300, when the game has decoded itself (title picture, waiting for a key) |
| pippo_1986_mastertronic.tzx | 9bc82fc9fdfc38869331997639b9158d | the file to process: Pippo (1986)(Mastertronic); `python nexclash.py load` makes a start state from it that the build accepts |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.


## strike_force_cobra - `strike_force_cobra/` (files the toolkit record names, added 2026-12-23; games/strike_force_cobra.md; a person's recording; bleughb/nexclash #811)

| File | MD5 | What |
|---|---|---|
| strike_force_cobra.z80 | ae2cf2759996facce78239347b044951 | record input: the recording's own start snapshot (the team-select screen) |
| strike_force_cobra_top500.z80 | cbc417dc4bbda16df2d37deecd678daa | the file to process: the snapshot listed for Strike Force Cobra in docs/TOP500.md |
## tir_na_nog - `tir_na_nog/` (files the toolkit record names, added 2026-12-23; games/tir_na_nog.md; a person's recording; bleughb/nexclash #810)

| File | MD5 | What |
|---|---|---|
| tir_na_nog.z80 | a8252a8fda222fbde023ec3ea07b2396 | record input and the file to process: Tir Na Nog (1984)(Gargoyle Games)[aka Arabesque].z80, at the options menu |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## city_connection - `city_connection/` (files the toolkit record names, added 2026-12-23; games/city_connection.md; a person's recording; bleughb/nexclash #817)

| File | MD5 | What |
|---|---|---|
| city_connection.z80 | 0d1740a833bfc87c7b992c9ca4142f5c | record input: the recording's own start snapshot (the title) |
| City Connection (1988)(Lemos, Manuel)(PT)(en).z80 | 417572f4ecf7dabccbfcca4d67362c59 | the file to process: the snapshot listed for City Connection in docs/TOP500.md |
## pang - `pang/` (files the toolkit record names, added 2026-12-24; games/pang.md; a person's recording; bleughb/nexclash #815)

| File | MD5 | What |
|---|---|---|
| pang.z80 | 8f54703ce4a8adaad197f8f20f2548e2 | record input: the recording's own start snapshot |
| pang_top500.tap | ebb255dee98b921b32d0c9d4858e79e9 | the file to process: the 128K [a] tape listed for Pang in docs/TOP500.md |
## batman_the_movie - `batman_the_movie/` (files the toolkit record names, added 2026-12-23; games/batman_the_movie.md; a person's recording; bleughb/nexclash #814)

| File | MD5 | What |
|---|---|---|
| batman_the_movie.z80 | 0226a0dddaa5193ec670dea18ef6d1a1 | record input: the recording's start state, at the menu |
| Batman - The Movie (1989)(Ocean)(128K).z80 | 74d842ce22966e2ed66084c99c65ab51 | the file to process |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## hop_n_chop - `hop_n_chop/` (files the toolkit record names, added 2026-12-24; games/hop_n_chop.md; a recording played by a program; bleughb/nexclash #818)

| File | MD5 | What |
|---|---|---|
| hop_n_chop.z80 | fadf1b11d2d042cef3e6516db0311efa | record input: the start snapshot (48K, at the instructions menu) |
| Hop 'n' Chop v1 (1995)(Redwood Designs)(48K-128K).tzx | 199e33825597d06cf986c1be4cc08dcf | the file to process |
## video_pool - `video_pool/` (files the toolkit record names, added 2026-12-23; games/video_pool.md; a person's recording; bleughb/nexclash #822)

| File | MD5 | What |
|---|---|---|
| video_pool.z80 | 177d1df167c04d613866176c5f6ed51d | record input and the file to process |
## underground - `underground/` (files the toolkit record names, added 2026-12-24; games/underground.md; recordings played by a program; bleughb/nexclash #823)

| File | MD5 | What |
|---|---|---|
| underground.z80 | abba3a3e9ecbd3768b52ea534ae42c16 | record input: the start snapshot, also the file to process |

The record's recordings are not added here: recordings stay out of this public repository (owner, 2026-12-19). They are kept locally by the maintainer.
## pinball - `pinball/` (files the toolkit record names, added 2026-12-24; games/pinball.md; a person's recording; bleughb/nexclash #821)

| File | MD5 | What |
|---|---|---|
| pinball.z80 | 3e761ca21baea679bd36287d88139713 | record input: Pinball Wizard (1983)(CP Software), 16K, during the title tune (the recording's own start snapshot) |
| Pinball Wizard (1983)(CP)(16K)[re-release].tzx | c3336725e4358e0d8559582178a29fa5 | the file to process (50 of its 54 chunks are in the recording's start memory) |
## hobgoblin - `hobgoblin/` (files the toolkit record names, added 2026-12-24; games/hobgoblin.md; a person's recording; bleughb/nexclash #819)

| File | MD5 | What |
|---|---|---|
| hobgoblin.z80 | 6c25ff513c42049e9c492131562d6a3e | record input and the file to process: Hobgoblin (1991)(Atlantis), at the title page (128K snapshot) |
## fist_ii_the_legend_continues - `fist_ii_the_legend_continues/` (files the toolkit record names, added 2026-12-24; games/fist_ii_the_legend_continues.md; a person's recording; bleughb/nexclash #826)

| File | MD5 | What |
|---|---|---|
| fist_ii_the_legend_continues.z80 | 598b8f949575615ab46a2ec7fbd78f2d | record input: the recording's own start snapshot |
| fist_ii_the_legend_continues_top500.z80 | 7cd0cb83746a40d3ab0d4a0111fb4c42 | the file to process: the snapshot listed for Fist II in docs/TOP500.md |
## gyroscope - `gyroscope/` (files the toolkit record names, added 2026-12-24; games/gyroscope.md; a person's recording; bleughb/nexclash #824)

| File | MD5 | What |
|---|---|---|
| gyroscope.z80 | 24eb18f42181174dc36d4d04b51df5d4 | record input: the recording's own start snapshot (128K, at the menu) |
| Gyroscope (1985)(Melbourne House).z80 | 28b09c6801f1bc1970d1e5d3c31d158a | the file to process |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## zorro - `zorro/` (files the toolkit record names, added 2026-12-24; games/zorro.md; a person's recording; bleughb/nexclash #833)

| File | MD5 | What |
|---|---|---|
| zorro.z80 | 55dee0215529af326a5b2958e472c702 | record input: the recording's own start snapshot |
| zorro_top500.z80 | 6b5eb221aec4db358b3c053052e59303 | the file to process: the file listed for Zorro in docs/TOP500.md |
## elevator_action - `elevator_action/` (files the toolkit record names, added 2026-12-24; games/elevator_action.md; a person's recording; bleughb/nexclash #838)

| File | MD5 | What |
|---|---|---|
| elevator_action.z80 | 25429f2ac0271853a6d2407439c5b7c2 | record input: the recording's own start snapshot |
| elevator_action_top500.tap | 5298a71d27258ae812dba892c42d1fb0 | the file to process: the 48K-128K [a] tape (the 128K snapshot listed in docs/TOP500.md is another edition; the recording runs this one) |
## spindizzy - `spindizzy/` (files the toolkit record names, added 2026-12-24; games/spindizzy.md; a person's recording; bleughb/nexclash #835)

| File | MD5 | What |
|---|---|---|
| spindizzy.z80 | b6365bb39ca28b8cc8de5e05102fef1d | record input and the file to process: Spindizzy (1986)(Electric Dreams), 48K snapshot, waiting for a key at the loading picture |
## samurai_warrior - `samurai_warrior/` (files the toolkit record names, added 2026-12-24; games/samurai_warrior.md; a person's recording; bleughb/nexclash #832)

| File | MD5 | What |
|---|---|---|
| samurai_warrior.z80 | 7361da94347c84bb24d30038efa16661 | record input: 48K, at the control menu (the recording's start) |
| Samurai Warrior - The Battles of... Usagi Yojimbo (1988)(Firebird)[aka Battle of... Usagi Yojimbo, The].z80 | 2584e219d07c6d3846008ecfe101a84e | the file to process |
## carlos_sainz - `carlos_sainz/` (files the toolkit record names, added 2026-12-23; games/carlos_sainz.md; a person's recording; bleughb/nexclash #827)

| File | MD5 | What |
|---|---|---|
| carlos_sainz.z80 | 2f4da0f8dc794e188a9e08352b263c73 | record input: the 48K start state, on the main menu |
| Carlos Sainz - Campeonato del Mundo de Rallies (1990)(Zigurat)(48K-128K)(ES).tzx | 186c1f4f10f8e9eebde22892e759198c | the file to process |
## navy_moves - `navy_moves/` (files the toolkit record names, added 2026-12-24; games/navy_moves.md; a person's recording; bleughb/nexclash #839)

| File | MD5 | What |
|---|---|---|
| navy_moves.z80 | d41ea35f410b311e941c02f45739a440 | record input and the file to process: side A of the listed tape (tape MD5 c7eb0139911186f0242ccb926cda6b66), loaded, waiting at the menu |

Side B (part 2 of the game) is another load and not covered. The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## avenger - `avenger/` (files the toolkit record names, added 2026-12-24; games/avenger.md; a person's recording; bleughb/nexclash #834)

| File | MD5 | What |
|---|---|---|
| avenger.z80 | f145436ad407285e41ee9708ef4ac510 | record input and the file to process: Avenger (1986)(Gremlin Graphics)[aka Way of the Tiger 2], at the menu (48K snapshot) |
## contact_sam_cruise - `contact_sam_cruise/` (file the toolkit record names, added 2026-12-23; games/contact_sam_cruise.md; a person's recording; bleughb/nexclash #828)

| File | MD5 | What |
|---|---|---|
| contact_sam_cruise.z80 | 1acff194a20e83c8fae4432dacf57743 | record input and the file to process: the snapshot listed for Contact Sam Cruise in docs/TOP500.md |
## venturama - `venturama/` (files the toolkit record names, added 2026-12-23; games/venturama.md; a person's recording; bleughb/nexclash #830)

| File | MD5 | What |
|---|---|---|
| venturama.z80 | 61996c3065a6242b8ce43525fbd361f9 | record input: the recording's own start snapshot (the title) |
## impossaball - `impossaball/` (files the toolkit record names, added 2026-12-24; games/impossaball.md; a person's recording; bleughb/nexclash #837)

| File | MD5 | What |
|---|---|---|
| impossaball.z80 | c4136ea5e3a5c49f2854469fed6eec9d | record input: the file to process |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.

## phantomas - `phantomas/` (files the toolkit record names, added 2026-12-24; games/phantomas.md; a person's recording; bleughb/nexclash #841)

| File | MD5 | What |
|---|---|---|
| phantomas.z80 | 0d8fdbddccbaaee55f6301bb98e2ed6e | record input: the file to process (English edition); the recording is of the Spanish edition and starts from its own snapshot |

The record's recording is not added here: recordings stay out of this public repository (owner, 2026-12-19). It is kept locally by the maintainer.
## through_the_trap_door - `through_the_trap_door/` (files the toolkit record names, added 2026-12-24; games/through_the_trap_door.md; a person's recording; bleughb/nexclash #842)

| File | MD5 | What |
|---|---|---|
| through_the_trap_door.z80 | 631e6546eb65366b2f2e514d1982732e | record input: the recording's own start snapshot (the menu) |
| through_the_trap_door_top500.z80 | da98f4e6f9b1c48aff52187f1a10d966 | the file to process: the snapshot listed for this game in docs/TOP500.md, the same moment saved inside the ROM's interrupt routine |

The record's recording (MD5 33240064eb8bdfb332b9f3554dfd347c) is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## paperboy - `paperboy/` (files the toolkit record names, added 2026-12-27; games/paperboy.md; a person's recording; bleughb/nexclash #908)

| File | MD5 | What |
|---|---|---|
| paperboy.z80 | ca9de7e4e7513c8b3453bfa9066ebfa3 | record input: the start snapshot |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## the_rocky_horror_show - `the_rocky_horror_show/` (files the toolkit record names, added 2026-12-27; games/the_rocky_horror_show.md; a person's recording; bleughb/nexclash #913)

| File | MD5 | What |
|---|---|---|
| the_rocky_horror_show.z80 | b933e67666f06347f91f2a70bf70147b | record input: the start snapshot (128K edition) |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## turbo_the_tortoise - `turbo_the_tortoise/` (files the toolkit record names, added 2026-12-27; games/turbo_the_tortoise.md; a person's recording; bleughb/nexclash #914)

| File | MD5 | What |
|---|---|---|
| turbo_the_tortoise.z80 | c38da87540ccb046e07e40fa9a1a2db7 | record input: the start snapshot (128K) |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## frank_n_stein_re_booted - `frank_n_stein_re_booted/` (files the toolkit record names, added 2026-12-27; games/frank_n_stein_re_booted.md; a machine-played recording; bleughb/nexclash #916)

| File | MD5 | What |
|---|---|---|
| frank_n_stein_re_booted.z80 | 9feaf81f5a5b5a6544e137072dae17f6 | record input: the start snapshot |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## swiv - `swiv/` (files the toolkit record names, added 2026-12-27; games/swiv.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| swiv.z80 | a7f1f17584ea055f36e2bf030e760fa2 | record input: the start snapshot (128K) |
| swiv_areas34.tap | dbc69dc97ac8b1437aee89c831ca4530 | the game's own data of areas 3 and 4, which the original loads from tape |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## rod_land - `rod_land/` (files the toolkit record names, added 2026-12-27; games/rod_land.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| rod_land.z80 | 68852c310431cbe73873e1a823c7d5c0 | the recording's own start snapshot (at the menu), 128K |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## h_a_t_e_1989_gremlin_graphics - `h_a_t_e_1989_gremlin_graphics/` (files the toolkit record names, added 2026-12-27; games/h_a_t_e_1989_gremlin_graphics.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| h_a_t_e_1989_gremlin_graphics.z80 | 037a7d45373d0dac4573af1ba016af14 | the file to process (a snapshot at the menu), 48K |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## bobby_bearing - `bobby_bearing/` (files the toolkit record names, added 2026-12-27; games/bobby_bearing.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| bobby_bearing.z80 | 9795f4987077ac8651f59fb7a6afaa0c | the recording's own start state (128K locked in 48K mode) |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## sai_combat - `sai_combat/` (files the toolkit record names, added 2026-12-27; games/sai_combat.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| sai_combat.z80 | bb0f8df09099c11a97ba48600894e1a1 | the file to process |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## oddi_the_viking - `oddi_the_viking/` (files the toolkit record names, added 2026-12-27; games/oddi_the_viking.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| oddi_the_viking.z80 | d8179d2eeebdfaf5757e953b80c74e61 | 128K snapshot, during the loader; the start file |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## enigma_force - `enigma_force/` (files the toolkit record names, added 2026-12-27; games/enigma_force.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| enigma_force.z80 | cc85a046552dca15dd9b3be4adcba629 | start state of the recording, the program NexClash converts |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## robocop_2 - `robocop_2/` (files the toolkit record names, added 2026-12-27; games/robocop_2.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| robocop_2.z80 | 8a979e3bf3762ab279af70191479f455 | Start state of RoboCop 2 (128K, Ocean 1990), the snapshot the record's builds are made from |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## hydrofool - `hydrofool/` (files the toolkit record names, added 2026-12-27; games/hydrofool.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| hydrofool.z80 | e2a775c6c56256c665c4ba1c03fb488a | start state (snapshot) of Hydrofool, from which the record's builds are made |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## operation_wolf - `operation_wolf/` (files the toolkit record names, added 2026-12-27; games/operation_wolf.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| operation_wolf.z80 | 1656c0c38cd836021ca35b96806e6097 | start state (snapshot) of Operation Wolf 128K, from which the record's builds are made |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## barbarian_ii_the_dungeon_of_drax - `barbarian_ii_the_dungeon_of_drax/` (files the toolkit record names, added 2026-12-27; games/barbarian_ii_the_dungeon_of_drax.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| barbarian_ii_the_dungeon_of_drax.z80 | dc8b7175fe4eedb2e464e87e4c4d781d | 128K start state of the recording: the file to process |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## jasons_gem - `jasons_gem/` (files the toolkit record names, added 2026-12-28; games/jasons_gem.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| jasons_gem.z80 | ee5dbe762779c1ee0e9923d7bddc8620 | start file of the record (48K snapshot, title) |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## the_sentinel - `the_sentinel/` (files the toolkit record names, added 2026-12-28; games/the_sentinel.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| the_sentinel.z80 | 8a87ff9640a4af9a666d53ab354f6747 | start file of the record (48K snapshot, from the_sentinel.szx) |
| the_sentinel_top500.z80 | 13decb4e0b7ad31651b5960b2b098ddf | second 48K snapshot the checks start from |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## wizard_s_lair - `wizard_s_lair/` (files the toolkit record names, added 2026-12-28; games/wizard_s_lair.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| wizard_s_lair.z80 | 167bc2f24face6b24b04435158b7e018 | start file of the record (48K snapshot) |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## hyper_sports - `hyper_sports/` (files the toolkit record names, added 2026-12-28; games/hyper_sports.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| hyper_sports.z80 | 0e5ba414ed955a226284007a05ae3594 | start file of the record (48K snapshot) |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## scuba_dive - `scuba_dive/` (files the toolkit record names, added 2026-12-28; games/scuba_dive.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| scuba_dive.z80 | dc4eddc8be7dcf06ad45f5ab9a317c2c | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## bounty_bob_strikes_back - `bounty_bob_strikes_back/` (files the toolkit record names, added 2026-12-28; games/bounty_bob_strikes_back.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| bounty_bob_strikes_back.z80 | 3c080f4c435acb4cf2486eb5de3fc288 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## international_match_day - `international_match_day/` (files the toolkit record names, added 2026-12-28; games/international_match_day.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| international_match_day.z80 | bed8e68db5a6796bdfcb9feb5864fdb9 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## saboteur - `saboteur/` (files the toolkit record names, added 2026-12-28; games/saboteur.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| saboteur.z80 | 6008d76f92a0b16d682ad1076fdf8050 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## fairlight_ii - `fairlight_ii/` (files the toolkit record names, added 2026-12-28; games/fairlight_ii.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| fairlight_ii.z80 | dffdc3dc01f5b0747f8aa57380cdc7f8 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## wheelie - `wheelie/` (files the toolkit record names, added 2026-12-28; games/wheelie.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| wheelie.z80 | 262260f4ed6c3dc32cb74e2c9502e903 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## thanatos - `thanatos/` (files the toolkit record names, added 2026-12-28; games/thanatos.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| thanatos.z80 | eb99db9686147fc12483870789cf762f | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## magnetron - `magnetron/` (files the toolkit record names, added 2026-12-28; games/magnetron.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| magnetron.z80 | fecae09c0990da3421f26771f50e9623 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## complete_bastard - `complete_bastard/` (files the toolkit record names, added 2026-12-28; games/complete_bastard.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| complete_bastard.z80 | 1cf5800b48999fc80711bfaafd8b7763 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## ant_attack - `ant_attack/` (files the toolkit record names, added 2026-12-28; games/ant_attack.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| ant_attack.z80 | 051e51044a5c7eb854e560159644d6d2 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## escape_from_the_planet_of_the_robot_monsters - `escape_from_the_planet_of_the_robot_monsters/` (files the toolkit record names, added 2026-12-28; games/escape_from_the_planet_of_the_robot_monsters.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| escape_from_the_planet_of_the_robot_monsters.z80 | 8cb9a25a3f1d2529060ba692dcd429d9 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## way_of_the_exploding_fist - `way_of_the_exploding_fist/` (files the toolkit record names, added 2026-12-28; games/way_of_the_exploding_fist.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| way_of_the_exploding_fist.z80 | ecaa49470ca407489d7678197a1de4e7 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## saboteur_ii - `saboteur_ii/` (files the toolkit record names, added 2026-12-28; games/saboteur_ii.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| saboteur_ii.z80 | 3df891060b330a52be8e79970e31206d | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## technician_ted - `technician_ted/` (files the toolkit record names, added 2026-12-28; games/technician_ted.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| technician_ted.z80 | b46a6d01103a897e2ded009ddca820c0 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## anarchy - `anarchy/` (files the toolkit record names, added 2026-12-28; games/anarchy.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| anarchy.z80 | 96c77509e05030f71b126475feed5d65 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## halls_of_the_things - `halls_of_the_things/` (files the toolkit record names, added 2026-12-28; games/halls_of_the_things.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| halls_of_the_things.z80 | 0fa2eea6e423d5251c36386c9c919eae | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## teenage_mutant_hero_turtles - `teenage_mutant_hero_turtles/` (files the toolkit record names, added 2026-12-28; games/teenage_mutant_hero_turtles.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| teenage_mutant_hero_turtles.z80 | aafc44b077d72ce5d124bdfb4b06224f | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## harrier_attack - `harrier_attack/` (files the toolkit record names, added 2026-12-28; games/harrier_attack.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| harrier_attack.z80 | 68d11ea33bd6d9cafbb22c559cb3dbe5 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## batty - `batty/` (files the toolkit record names, added 2026-12-28; games/batty.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| batty.z80 | 661b6d04be40174e258f680a56033ce7 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## the_curse_of_sherwood - `the_curse_of_sherwood/` (files the toolkit record names, added 2026-12-28; games/the_curse_of_sherwood.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| the_curse_of_sherwood.z80 | 9fb29cae9b0aef3b22071b92cc445076 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## amaurote - `amaurote/` (files the toolkit record names, added 2026-12-28; games/amaurote.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| amaurote.z80 | 5629dd8c16544c36000e3d3e515d1551 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## inside_outing - `inside_outing/` (files the toolkit record names, added 2026-12-28; games/inside_outing.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| inside_outing.z80 | b2984242ad19a4b4c8665e825ceef603 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## avalon - `avalon/` (files the toolkit record names, added 2026-12-28; games/avalon.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| avalon.z80 | 3996f67625a37b22acd69db1216c8f18 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## bugaboo_the_flea - `bugaboo_the_flea/` (files the toolkit record names, added 2026-12-28; games/bugaboo_the_flea.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| bugaboo_the_flea.z80 | 16d5509c51d1a8de0169d51cb56bcacd | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## chuckie_egg_2 - `chuckie_egg_2/` (files the toolkit record names, added 2026-12-29; games/chuckie_egg_2.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| chuckie_egg_2.z80 | 8c24e85b8138f4ca27849ec5ad4ae5e0 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## denizen - `denizen/` (files the toolkit record names, added 2026-12-29; games/denizen.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| denizen.z80 | 4850c04d88e90aab2b4ce9228f26402d | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## impossible_mission - `impossible_mission/` (files the toolkit record names, added 2026-12-29; games/impossible_mission.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| impossible_mission.z80 | 79698d8ebad544f91d16e611d2f73ec0 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## roller_coaster - `roller_coaster/` (files the toolkit record names, added 2026-12-29; games/roller_coaster.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| roller_coaster.z80 | 2c7b209bd96636e1e0395ad74f472978 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## ik_plus - `ik_plus/` (files the toolkit record names, added 2026-12-29; games/ik_plus.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| ik_plus.z80 | 8f6a4022b8f749321827080443224b0d | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## camelot_warriors - `camelot_warriors/` (files the toolkit record names, added 2026-12-29; games/camelot_warriors.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| camelot_warriors.z80 | 6d6ddfaeef1a7b86a0edf319728a1ad9 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## gauntlet_iii_the_final_quest - `gauntlet_iii_the_final_quest/` (files the toolkit record names, added 2026-12-29; games/gauntlet_iii_the_final_quest.md; a machine-played recording)

| File | MD5 | What |
|---|---|---|
| gauntlet_iii_start.z80 | 1d106a1ec2aab9be2aad82157e98d8eb | the game's start state: the title, front end in memory |
| Gauntlet III - The Final Quest (1991)(U.S. Gold)(128K).tap | 3d75480d421c7d30ae3dc26ce89aae12 | the game's tape: the worlds load from it |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## chronos - `chronos/` (files the toolkit record names, added 2026-12-29; games/chronos.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| chronos.z80 | d973ab83b9a3b33d2e1de091ecf4cce4 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## throne_of_fire - `throne_of_fire/` (files the toolkit record names, added 2026-12-29; games/throne_of_fire.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| throne_of_fire.z80 | 64726416590ed231fd6d9bd89a58ade9 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## draconus - `draconus/` (files the toolkit record names, added 2026-12-29; games/draconus.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| draconus.z80 | c74d0d965e71a90153bec32509d4da6c | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## dan_dare_ii_mekon_s_revenge - `dan_dare_ii_mekon_s_revenge/` (files the toolkit record names, added 2026-12-29; games/dan_dare_ii_mekon_s_revenge.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| dan_dare_ii_mekon_s_revenge.z80 | 052e0ef428372f160f980b933030e1b6 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## nosferatu_the_vampyre - `nosferatu_the_vampyre/` (files the toolkit record names, added 2026-12-30; games/nosferatu_the_vampyre.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| nosferatu_the_vampyre.z80 | 0e127896992d7f6954ccbecd1325392e | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## dragonia - `dragonia/` (files the toolkit record names, added 2026-12-30; games/dragonia.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| dragonia.z80 | 04d7f6562ad7cf090ad8a3484e419c35 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## motos - `motos/` (files the toolkit record names, added 2026-12-30; games/motos.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| motos.z80 | 8663478921f900c93ed0ea762d5525ec | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## hero_quest - `hero_quest/` (files the toolkit record names, added 2026-12-30; games/hero_quest.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| hero_quest.z80 | b31c36acaa76795d2f610acd8a6f918e | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## last_ninja_2 - `last_ninja_2/` (files the toolkit record names, added 2026-12-30; games/last_ninja_2.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| last_ninja_2.z80 | d4f9426ba659ff7619cc8ca327305e29 | the game's start state |
| last_ninja_2_levels.tap | 505bf33336a3ddf237be23898fa70698 | the six levels the game loads from tape |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## ghouls_n_ghosts - `ghouls_n_ghosts/` (files the toolkit record names, added 2026-12-30; games/ghouls_n_ghosts.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| ghouls_n_ghosts.z80 | 8c8276c2799b49faf1d44209a8c24b2d | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## pyracurse - `pyracurse/` (files the toolkit record names, added 2026-12-30; games/pyracurse.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| pyracurse.z80 | b8459c9cedcc6eb335db1156b2a91fa7 | the game's start state |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## wwf_wrestlemania - `wwf_wrestlemania/` (files the toolkit record names, added 2026-12-30; games/wwf_wrestlemania.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| wwf_wrestlemania.z80 | 5408496100cbc5b7031984838d630090 | start file, the state the tape leaves when it has loaded |
| wwf_wrestlemania.tzx | 8d366de540d0d61412fd3de9908f795a | the tape: the game loads each match and opponent from it |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## last_ninja_remix - `last_ninja_remix/` (files the toolkit record names, added 2026-12-30; games/last_ninja_remix.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| last_ninja_remix.z80 | c102f4d7433e7b61df53574c4807de17 | start file, level 1 loaded and waiting for a key |
| last_ninja_remix.tzx | 07f7ca7dba242338672e91ee7f723968 | the tape: the game loads its levels from it |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## roller_coaster - `roller_coaster/` (files the toolkit record names, added 2026-12-30; games/roller_coaster.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| roller_coaster.z80 | 2c7b209bd96636e1e0395ad74f472978 | the recording's start snapshot |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## lemmings - `lemmings/` (files the toolkit record names, added 2026-12-30; games/lemmings.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| lemmings.z80 | 4f104173417f5feeec3b5455caa8c276 | the state at the end of the game's tape: the card of level 1 |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## ufo_enemy_unknown - `ufo_enemy_unknown/` (files the toolkit record names, added 2026-12-30; games/ufo_enemy_unknown.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| ufo_enemy_unknown.z80 | 070398000df72f5349cec408cac4d106 | start state made from the disk |
| ufo_enemy_unknown.trd | 152c847fee04e60bad4320d6772ab1b7 | the disk the build reads |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## black_raven - `black_raven/` (files the toolkit record names, added 2026-12-30; games/black_raven.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| black_raven.z80 | 56f91a2f8939e9a952167ca8e5cbd437 | start state made from disk 1 |
| black_raven_1.trd | 1f5c183827593296123f7b855e0058b7 | disk 1, the build's input |
| black_raven_2.trd | 124ee34d1361d539bb9c922d49c0cd37 | disk 2, read in play |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## zona_0 - `zona_0/` (files the toolkit record names, added 2026-12-30; games/zona_0.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| zona_0.z80 | 35f177bb4a2d4efc33fa7e2dc8f4f9d4 | start state: the loaded 128K game |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## el_capitan_trueno - `el_capitan_trueno/` (files the toolkit record names, added 2026-12-30; games/el_capitan_trueno.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| el_capitan_trueno.z80 | 15e128b05c471678d2f0fae2fbb8cedc | start state of part 1 |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## arkanoid_revenge_of_doh - `arkanoid_revenge_of_doh/` (files the toolkit record names, added 2026-12-30; games/arkanoid_revenge_of_doh.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| arkanoid_revenge_of_doh.z80 | c2209def0f4d1df000df4a32f76bdb84 | 128K snapshot of the started game, the state the conversion is built from |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## enduro_racer - `enduro_racer/` (files the toolkit record names, added 2026-12-31; games/enduro_racer.md)

| File | MD5 | What |
|---|---|---|
| enduro_racer.z80 | 2a74c4f9514ecf50bd7be79085bdbe70 | start file made from the tape: its loader run to the game's first instruction |
| Enduro Racer (1987)(Activision)(48K-128K).tzx | 38001ddd8c6b922383d25689b37cc7a5 | the game's tape, which the start file is made from |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.

## rampage - `rampage/` (files the toolkit record names, added 2026-12-30; games/rampage.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| rampage.z80 | 71ebedd5337b6bb4a5fbd053c5fdb195 | the start file (48K snapshot of the loaded game) |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## fat_worm - `fat_worm/` (files the toolkit record names, added 2026-12-29; games/fat_worm.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| fat_worm.z80 | c9c7bc6dcb748f945cfdd19c9787dc7b | start state: the loaded 48K game, as its tape's loader leaves it |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.

## outcast - `outcast/` (files the toolkit record names, added 2026-12-30; games/outcast.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| outcast.z80 | a94e65829e9553be6667a25ff104558b | the start file (48K snapshot of the loaded game) |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## rastan - `rastan/` (files the toolkit record names, added 2026-12-30; games/rastan.md; twelve recordings, one a part)

| File | MD5 | What |
|---|---|---|
| rastan.z80 | dd3203d719849b74552729e68edf65b0 | 48K start file: the state after the tape's main program, before the first part |
| Rastan Saga (1988)(Imagine).tzx | ebf9a1a98d77c37113cf9e22128f1fc7 | the game's tape, for the twelve parts |

The record's recordings are not added here: recordings stay out of this public repository. They are kept locally by the maintainer.

## frankie_goes_to_hollywood - `frankie_goes_to_hollywood/` (files the toolkit record names, added 2026-12-30; games/frankie_goes_to_hollywood.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| frankie_goes_to_hollywood.z80 | 5c1e2d95a9356d2b4bc31b51579fe7dc | 48K start file: the loaded game, as its tape's loader leaves it |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.

## power_drift - `power_drift/` (files the toolkit record names, added 2026-12-30; games/power_drift.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| power_drift.z80 | e009df1b25c804a6987408fd54160662 | the start file (128K snapshot of the loaded game) |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
## shadow_warriors - `shadow_warriors/` (files the toolkit record names, added 2026-12-30; games/shadow_warriors.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| shadow_warriors.z80 | 4f2b2d70458fe903a1e89018bda93b87 | 128K start file made from the tape: its loader run to the game's first instruction |
| Shadow Warriors (1990)(Ocean)(128K).tzx | 21c70ce28433a869ffa4745df2c487e4 | the game's tape, which the start file is made from |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.

## lemmings_tape - `lemmings_tape/` (files the toolkit record names, added 2027-01-01; games/lemmings_tape.md)

| File | MD5 | What |
|---|---|---|
| lemmings_tape.z80 | df73b2b5318d61019705122457045244 | start file made from the two .tzx sides (`lemmings_tape.tape_start`): the state where the tape's loader has finished, all levels in memory |
| Lemmings (1991)(Psygnosis)(48K-128K)(Side A).tzx | 1dfb5c333ff1e614b945ac3b425c1cef | the tape, levels 1 to 30 |
| Lemmings (1991)(Psygnosis)(48K-128K)(Side B).tzx | 8ca0b95b1b759513dedd9686e6b2ea20 | the tape, levels 31 to 60 |
| Lemmings (1991)(Psygnosis)(48K-128K).tap | bb353f87cc68f50683095be9b33511ad | the same tape in one file; one wrong byte in each of the levels 30 and 43 |

No recording of this edition is known.

## the_untouchables - `the_untouchables/` (files the toolkit record names, added 2026-12-31; games/the_untouchables.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| the_untouchables.z80 | e8e6c634089ef8bbeef7f3e615bc485c | 128K start file made from the tape: parts 1 to 3 loaded |
| the_untouchables.tzx | 08404d73cded49c50a0fc7fd3b1a8bbc | the game's tape, for the later parts |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.

## mag_the_magician - `mag_the_magician/` (files the toolkit record names, added 2026-12-30; games/mag_the_magician.md; a person's recording)

| File | MD5 | What |
|---|---|---|
| mag_the_magician.z80 | 41e7ceac1646b87534c31bdcae27dc18 | start state: the loaded 48K game, as its tape's loader leaves it, waiting for a key |

The record's recording is not added here: recordings stay out of this public repository. It is kept locally by the maintainer.
