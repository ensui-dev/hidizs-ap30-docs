# Game functions

Status: draft, 2026-12

[Overview and how to read this list](README.md). Addresses are run addresses in V1.7.8. "?" after a name: the purpose is
inferred from what the code does. Everything here is [AP30, code].

One section per game (two games share section 100, two share 109); section 112 is the BT Music screen. All load at the same address. How to play them: [games.md](../firmware/games.md).

## Section 81: Snake

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 20 | `Game_AnimTick` ? | Advances the frame counter 0x03023b64 modulo 40 |
| `0x030815D8` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815E4` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color; same code in 2 game overlays |
| `0x0308160E` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 2 game overlays |
| `0x03081638` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081668` | 430 | `Snake_DrawBody` | Each segment: black 10 px cell, head colour 0x2fe0, body green fading along the length |
| `0x03081816` | 142 | `Snake_DrawFood` | Food cell: red square with a green stem and a white highlight |
| `0x030818A4` | 32 | `Snake_DrawBoard` |  |
| `0x030818C4` | 94 | `Snake_PlaceFood` | Random cell (x = Rand & 15, y = Rand % 20) not on the snake |
| `0x03081922` | 72 | `Snake_Reset` | Length 3 at (8,10) (7,10) (6,10), direction right, Snake_PlaceFood, score/level/tick 0, state ready |
| `0x0308196C` | 356 | `Snake_DrawFrame` | White board border, title and 5-digit score in the top bar |
| `0x03081AE4` | 198 | `Snake_Step` | Moves the head one cell in the current direction; 1 = hit a wall or itself (game over), eats food -> grow, score, Snake_PlaceFood |
| `0x03081BAA` | 244 | `Snake_DrawScore` | 5-digit score (capped 99999) and the level = score / 100 (max 9; speed: Snake_Service ticks 0x50 - 7\*level, min 0x12) |
| `0x03081C9E` | 370 | `Snake_Key` | Task 14 (overlay 81, menu record 274): entry window +0xc key callback |
| `0x03081E84` | 40 | `Snake_Init` | Task 14 (overlay 81, menu record 274): entry window +0x14 init callback |
| `0x03081EAC` | 14 | `Snake_Deinit` | Task 14 (overlay 81, menu record 274): entry window +0x18 deinit callback |
| `0x03081EBA` | 96 | `Snake_Service` | Task 14 (overlay 81, menu record 274): entry window +8 service callback |
| `0x03081F1A` | 406 | `Snake_Paint` | Task 14 (overlay 81, menu record 274): entry window +0x10 paint callback |

## Section 82: Retro Block Puzzle

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 20 | `Game_AnimTick` ? | Advances the frame counter 0x03023b64 modulo 40 |
| `0x030815D8` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815E4` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color; same code in 2 game overlays |
| `0x0308160E` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 2 game overlays |
| `0x03081638` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081668` | 64 | `RetroBlockPuzzle_Blit` | (x, y, w, h, pixels): copies a w x h RGB565 block to the screen |
| `0x030816A8` | 212 | `RetroBlockPuzzle_DrawNext` | Next-piece preview at (0xad, 0x2d), 7 px cell bitmap 0x03023ebc |
| `0x0308177C` | 198 | `RetroBlockPuzzle_DrawWell` | Every well cell: empty (0xff) -> background, else the block bitmap |
| `0x03081842` | 128 | `RetroBlockPuzzle_Reset` | Empties the well, sets the floor rows, picks current and next pieces at random |
| `0x030818C2` | 74 | `RetroBlockPuzzle_ClearWell` ? | Clears the well; no callers found |
| `0x0308190C` | 332 | `RetroBlockPuzzle_DrawFrame` | White well border, "Next" / "Score" captions and the 5-digit score |
| `0x03081A8A` | 182 | `RetroBlockPuzzle_Spawn` | Puts the current piece at the top; 1 = no room (game over) |
| `0x03081B40` | 396 | `RetroBlockPuzzle_Move` | (rotation, shift, row): lifts the piece out and tries the new position; 1 = blocked (caller restores the old one) |
| `0x03081D44` | 208 | `RetroBlockPuzzle_DrawScore` | 5-digit score (max 99999) and the level digit (= score / 10000) |
| `0x03081E40` | 224 | `RetroBlockPuzzle_ClearLines` | Removes every full row (mask 0x7ffe), moves the rows above down, scores |
| `0x03081F20` | 186 | `RetroBlockPuzzle_NextPiece` | Next -> current, new random next (type Rand % 7, rotation Rand & 3), column 6, row 0, RetroBlockPuzzle_Spawn |
| `0x03081FDA` | 376 | `RetroBlockPuzzle_KeyIdle` |  |
| `0x03082152` | 300 | `RetroBlockPuzzle_MoveKey` ? | (key) applies one key to the piece: shift, rotate, one step down, hard drop, pause; landing -> RetroBlockPuzzle_ClearLines + RetroBlockPuzzle_NextPiece |
| `0x030822BA` | 482 | `RetroBlockPuzzle_KeyPlaying` | Key handler while running: move, rotate, drop, pause |
| `0x0308249C` | 12 | `RetroBlockPuzzle_Key` | Task 15 (overlay 82, menu record 273): entry window +0xc key callback; dispatches on state: running -> RetroBlockPuzzle_KeyPlaying, else RetroBlockPuzzle_KeyIdle |
| `0x030824A8` | 40 | `RetroBlockPuzzle_Init` | Task 15 (overlay 82, menu record 273): entry window +0x14 init callback |
| `0x030824D0` | 14 | `RetroBlockPuzzle_Deinit` | Task 15 (overlay 82, menu record 273): entry window +0x18 deinit callback |
| `0x030824DE` | 12 | `RetroBlockPuzzle_Service` | Task 15 (overlay 82, menu record 273): entry window +8 service callback |
| `0x030824EA` | 272 | `RetroBlockPuzzle_Paint` | Task 15 (overlay 82, menu record 273): entry window +0x10 paint callback |

## Section 83: Box Pusher

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081654` | 334 | `BoxPusher_LoadLevel` | (level 0..49, else 0): unpacks the level into the cell grid, player position, counters |
| `0x030817A2` | 116 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color, Gui_SetPixel on screen |
| `0x03081816` | 124 | `BoxPusher_DrawWall` | (x, y): 18 px grey bevelled wall block |
| `0x03081892` | 246 | `BoxPusher_DrawBox` ? | (x, y, size, colour, edge colour): crate with proportions in 18ths of the size |
| `0x03081988` | 70 | `BoxPusher_DrawTarget` | (x, y): target spot, ring of radius 7/6 with a bar |
| `0x030819DE` | 158 | `BoxPusher_DrawFloor` | Board background 0x4208 with an 18 px grid |
| `0x03081A7C` | 116 | `BoxPusher_DrawCell` ? | (row, col, type): one cell (wall / target / box variants); no direct callers found [?] |
| `0x03081AF0` | 168 | `BoxPusher_DrawBoard` | BoxPusher_DrawFloor, then every wall, target and box |
| `0x03081B98` | 390 | `BoxPusher_DrawPlayer` | The pusher figure at its cell |
| `0x03081D1E` | 350 | `BoxPusher_DrawStatus` | Top bar: level number and move count |
| `0x03081EAA` | 330 | `BoxPusher_Move` | (direction 0 up, 1 down, 2 left, 3 right): walks or pushes a box; level solved -> clear animation |
| `0x03082010` | 186 | `BoxPusher_Key` | Task 16 (overlay 83, menu record 275): entry window +0xc key callback |
| `0x030820CA` | 212 | `BoxPusher_DrawCelebration` ? | Level-clear animation: three rings of 8 sparks (red, yellow, cyan) spreading out, frame counter 0x030242ec |
| `0x0308219E` | 100 | `BoxPusher_Service` | Task 16 (overlay 83, menu record 275): entry window +8 service callback |
| `0x03082202` | 200 | `BoxPusher_Paint` | Task 16 (overlay 83, menu record 275): entry window +0x10 paint callback |
| `0x030822CA` | 46 | `BoxPusher_Init` | Task 16 (overlay 83, menu record 275): entry window +0x14 init callback |
| `0x0308231C` | 20 | `BoxPusher_Deinit` | Task 16 (overlay 83, menu record 275): entry window +0x18 deinit callback |

## Section 84: Brick Breaker

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 180 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline in g_text_fg_color, all four edges inline |
| `0x030816D8` | 58 | `Game_DrawRectOutline2` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline as four 1-pixel Gui_FillRect; no direct callers found |
| `0x03081712` | 48 | `BrickBreaker_LightenColour` | (RGB565): adds (12, 24, 12) to the channels, capped |
| `0x03081742` | 10 | `BrickBreaker_DarkenColour` | (RGB565): halves every channel ((c >> 1) & ~0x0410) |
| `0x0308174C` | 110 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, Gui_SetPixel for every x^2+y^2 &lt;= r^2 on screen; same code in 2 game overlays |
| `0x030817BA` | 28 | `BrickBreaker_ResetBall` | Ball back on the paddle (x = paddle + 14, y 0xcd), velocity 0, tick timestamp |
| `0x030817D6` | 134 | `BrickBreaker_LoadLevel` | (level 0..19, else 0): brick grid from the level bitmap, counts the bricks |
| `0x0308185C` | 276 | `BrickBreaker_DrawBricks` | Every remaining brick: 10 px rows from y 0x1f, colour per row with a lighter top edge |
| `0x03081970` | 162 | `BrickBreaker_DrawPaddle` | 32 x 7 px cyan paddle with highlight and shadow at y 0xd2 |
| `0x03081A26` | 50 | `BrickBreaker_DrawBall` | Ball: grey disc r 2 with a white centre |
| `0x03081A58` | 352 | `BrickBreaker_DrawStatus` | Top bar: score, level, lives |
| `0x03081BB8` | 128 | `BrickBreaker_DrawField` | Grey frame and black field with white walls and a red bottom line |
| `0x03081C38` | 42 | `BrickBreaker_RedrawAll` |  |
| `0x03081C62` | 24 | `BrickBreaker_Redraw` | Status, field, bricks, paddle, ball without clearing first |
| `0x03081C7A` | 292 | `BrickBreaker_DrawMessage` | (text, colour, second line or NULL): centred message box (start / pause / game over) |
| `0x03081D9E` | 620 | `BrickBreaker_StepBall` | One physics step: move, bounce off walls / paddle / bricks, score, ball lost, level cleared |
| `0x0308201E` | 310 | `BrickBreaker_Key` | Task 17 (overlay 84, menu record 276): entry window +0xc key callback |
| `0x03082156` | 68 | `BrickBreaker_Service` | Task 17 (overlay 84, menu record 276): entry window +8 service callback |
| `0x0308219A` | 164 | `BrickBreaker_Paint` | Task 17 (overlay 84, menu record 276): entry window +0x10 paint callback |
| `0x0308223E` | 48 | `BrickBreaker_Init` | Task 17 (overlay 84, menu record 276): entry window +0x14 init callback |
| `0x0308226E` | 20 | `BrickBreaker_Deinit` | Task 17 (overlay 84, menu record 276): entry window +0x18 deinit callback |

## Section 85: Block Shooter

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x0308160A` | 310 | `BlockShooter_SetupLevel` | (level 0..29, else 0): speed, 3 lives, formation or (every 5th level) boss type, colour and health from the tables at 0x03023c1e / 0x03023c3c |
| `0x03081740` | 40 | `BlockShooter_StartLevel` | (level): BlockShooter_SetupLevel, then the level banner for 25 frames |
| `0x03081768` | 88 | `BlockShooter_BannerTick` | Counts the level banner down, then starts play (sets up the next level first when it changed) |
| `0x030817C0` | 168 | `BlockShooter_DrawBanner` | Boxed "Level N" banner in the middle of the screen |
| `0x03081868` | 132 | `BlockShooter_InitStars` | 30 background stars: random x, y and kind (LCG) |
| `0x030818EC` | 66 | `BlockShooter_Init` | Task 18 (overlay 85, menu record 277): entry window +0x14 init callback |
| `0x0308192E` | 20 | `BlockShooter_Deinit` | Task 18 (overlay 85, menu record 277): entry window +0x18 deinit callback |
| `0x03081942` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x0308194E` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color |
| `0x03081978` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color |
| `0x030819D0` | 104 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline, vertical edges inline |
| `0x03081A38` | 108 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x03081AA4` | 42 | `Game_ISqrt` ? | Integer square root by bit pairs (the same loop Game_FillEllipse has inline) |
| `0x03081ACE` | 158 | `Game_FillEllipse` ? |  |
| `0x03081B6C` | 56 | `Game_FillRectClip` ? | Game drawing helper (x0, y0, x1, y1, color): clipped to the play area (y >= 0x1d) then Gui_FillRect |
| `0x03081BA4` | 138 | `BlockShooter_BossColors` | (boss type): three colours per type (type % 6) |
| `0x03081C34` | 1506 | `BlockShooter_DrawBoss` | Boss body from ellipses, discs and rectangles by type; flashes when hit |
| `0x03082228` | 198 | `BlockShooter_DrawBossHealth` | Boss health bar at (0x3c, 0x1f)-(0xec, 0x24) |
| `0x030822EE` | 56 | `BlockShooter_AddEnemyShot` | (x, y, dx): first free of the 14 enemy shot slots |
| `0x03082326` | 462 | `BlockShooter_BossFire` | Boss fire pattern by type (fans of BlockShooter_AddEnemyShot aimed at the player) |
| `0x030824FA` | 260 | `BlockShooter_DrawInvader` | (x, y, w, h, colour): one invader sprite from small rectangles |
| `0x030825FE` | 44 | `BlockShooter_DrawInvaderOfRow` ? | (row, x, y): BlockShooter_DrawInvader in the row colour (red, yellow, green); no direct callers found |
| `0x03082644` | 110 | `BlockShooter_DrawInvaders` | The whole formation, row colours red, yellow, green |
| `0x030826B2` | 272 | `BlockShooter_DrawShip` | The player ship at y 0xcc; blinks while invulnerable |
| `0x030827C2` | 122 | `BlockShooter_DrawShots` | Player shots (yellow) and enemy shots (red) |
| `0x0308283C` | 142 | `BlockShooter_DrawLifeIcon` | (x, y, colour, highlight): small ship icon |
| `0x030828CA` | 58 | `BlockShooter_DrawLives` | Three life icons at the top right, lost lives greyed |
| `0x03082904` | 118 | `BlockShooter_DrawFireworks` | Fireworks after the last level |
| `0x0308297A` | 190 | `BlockShooter_DrawBackground` | Dark play area, ground band, the 30 stars |
| `0x03082A5A` | 206 | `BlockShooter_DrawEffects` | All explosions and effects |
| `0x03082B28` | 290 | `BlockShooter_DrawStatus` | Top bar: score and level |
| `0x03082C4A` | 56 | `BlockShooter_RedrawAll` | Clears the screen, then background, invaders, boss, shots, ship, explosions, status, boss health |
| `0x03082C82` | 62 | `BlockShooter_Fire` | New player shot in a free of the 8 slots at the ship (y 0xbc), cooldown 3 |
| `0x03082CC0` | 54 | `BlockShooter_ShipHit` | Ship explosion, 60 invulnerable frames, one life less; 1 = no lives left (state 0x10, msg 0x18b) |
| `0x03082CF6` | 214 | `BlockShooter_MoveInvaders` | Formation steps sideways, turns and drops at the edges (from its leftmost / rightmost column) |
| `0x03082DCC` | 518 | `BlockShooter_ShotsHit` |  |
| `0x03082FF2` | 194 | `BlockShooter_MoveEnemyShots` | Enemy shots fall 3 px a frame, hit test against the ship |
| `0x030830B4` | 164 | `BlockShooter_InvaderFire` | A random column's lowest invader fires an enemy shot |
| `0x03083158` | 492 | `BlockShooter_Service` | Task 18 (overlay 85, menu record 277): entry window +8 service callback |
| `0x03083360` | 424 | `BlockShooter_Key` | Task 18 (overlay 85, menu record 277): entry window +0xc key callback |
| `0x0308350C` | 384 | `BlockShooter_Paint` | Task 18 (overlay 85, menu record 277): entry window +0x10 paint callback |

## Section 86: Tank Battle

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 64 | `Game_DrawHLineClip` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, clipped to the screen |
| `0x03081610` | 62 | `Game_DrawVLineClip` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color, clipped to the screen |
| `0x0308164E` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 clipped vertical lines; same code in 2 game overlays |
| `0x0308167E` | 20 | `TankBattle_Rand` | LCG step (x \* 0x41c64e6d + 0x3039), returns the high half |
| `0x03081692` | 114 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x03081704` | 144 | `TankBattle_DrawSteelWall` | (x, y): 15 px grey bevelled block (indestructible wall) [?: role from the look] |
| `0x03081794` | 102 | `TankBattle_DrawBrickWall` | (x, y): 15 px orange brick block with mortar lines (destructible) |
| `0x030817FA` | 220 | `TankBattle_DrawBase` ? | (x, y): the base to defend (white pole, red flag) [?] |
| `0x030818D6` | 448 | `TankBattle_DrawMap` | Background with a 16 px grid, then every wall, pickup and the base |
| `0x03081AA8` | 378 | `TankBattle_DrawCellMarker` ? | (row, col, ?, highlight): clears a cell and outlines it white or yellow [?] |
| `0x03081C22` | 454 | `TankBattle_DrawTank` | (x, y, direction, colour, ..., flag): one 16 px tank (body, tracks, turret, barrel), clipped to the screen |
| `0x03081DE8` | 54 | `TankBattle_DrawSpark` | (x, y, colour): 5 x 5 square centred at (x, y), skipped when off screen |
| `0x03081E1E` | 116 | `Game_DrawRing` ? | Game drawing helper (cx, cy, r, color): circle outline 2 px thick (r^2 .. (r-2)^2) |
| `0x03081E92` | 116 | `TankBattle_DrawFireworks` | Fireworks at game over |
| `0x03081F14` | 150 | `TankBattle_DrawEffects` | Hit flashes (yellow discs at the impact points 0x03023c26..) then, while any explosion runs, TankBattle_DrawFireworks; tail-called from TankBattle_RedrawAll |
| `0x03081FAA` | 150 | `TankBattle_DrawLifeIcon` ? | (x, y, filled): small tank icon in the status bar [?] |
| `0x03082040` | 376 | `TankBattle_DrawStatus` | Top bar: score, level, lives, enemies left |
| `0x030821B8` | 82 | `TankBattle_EnemyPixelPos` | (enemy, \*x, \*y): cell position plus the movement offset along its direction |
| `0x0308220A` | 58 | `TankBattle_PlayerPixelPos` | (\*x, \*y): player position plus the movement offset along its direction |
| `0x03082244` | 456 | `TankBattle_RedrawAll` | Clears the screen, status, map, tanks, bullets, then TankBattle_DrawEffects |
| `0x0308243C` | 132 | `TankBattle_DrawBanner` | Boxed "Level N" banner in the middle of the screen |
| `0x030824C0` | 74 | `TankBattle_IsReservedCell` | (row, col): 1 for the base area (row 11 columns 4-6, row 10 column 5) and the spawn cells |
| `0x03082536` | 292 | `TankBattle_PatternWall` ? | (pattern, row, col): 1 if the level's wall pattern puts a wall there (pattern shifted by level / 8) [?] |
| `0x03082664` | 232 | `TankBattle_DistanceMap` | (row, col, u16 out[13\*18]): breadth-first distances over free cells from (row, col); 0xffff = unreachable |
| `0x03082794` | 68 | `TankBattle_SpawnsReachable` | Distance map from the base: 0 if a spawn cell (tables 0x03023b6c / 0x03023b71) is unreachable |
| `0x030827D8` | 1210 | `TankBattle_GenerateMap` | (level): random walls by pattern, keeps the base and spawns free, retries until TankBattle_SpawnsReachable |
| `0x03082CB2` | 36 | `TankBattle_CellFree` | (row, col): 1 if inside the map and empty |
| `0x03082CD6` | 188 | `TankBattle_CellHasTank` | (row, col, except enemy): 1 if the player or another enemy occupies or is entering the cell |
| `0x03082D92` | 132 | `TankBattle_PickUp` | Collects a pickup under the player: 1 extra life, 2 / 3 weapon upgrades (max 2), msg 0x18b |
| `0x03082E64` | 284 | `TankBattle_PlayerTurn` | (direction): turns the player tank and starts moving when the cell ahead is free |
| `0x03082F80` | 110 | `TankBattle_PlayerKeepMoving` ? | Key repeat: continues the move into the next free cell [?] |
| `0x03082FEE` | 380 | `TankBattle_PlayerStep` | Advances the player's move offset; arriving -> TankBattle_PickUp |
| `0x0308318E` | 266 | `TankBattle_Shoot` | (0 = enemy / 1 = player, enemy index): fires a bullet from the tank's barrel if its slot is free |
| `0x03083298` | 96 | `TankBattle_EnemyDestroyed` | (enemy, x, y): explosion (12 frames) at x, y, frees the enemy and its bullet |
| `0x030832F8` | 152 | `TankBattle_PlayerDestroyed` | Explosion at the player, one life less / game over |
| `0x03083390` | 544 | `TankBattle_BulletHit` | (x, y, owner): 1 when the bullet stops: outside the map, or on a brick wall (removed), steel, the base or a tank |
| `0x030835DE` | 196 | `TankBattle_BulletsCollide` ? | (enemy, bullet): 1 if an enemy bullet meets the player's bullet [?] |
| `0x030836A2` | 138 | `TankBattle_CheckTankCollisions` ? |  |
| `0x0308372C` | 72 | `TankBattle_EnemyTarget` ? | Picks the cell an enemy heads for (the player or the base) [?] |
| `0x03083774` | 174 | `TankBattle_DirectionTo` | (enemy, row, col): direction from the enemy's cell toward (row, col) |
| `0x03083822` | 142 | `TankBattle_EnemyCanMove` | (enemy, direction): the next cell is free and holds no tank |
| `0x030838B0` | 370 | `TankBattle_EnemyChooseDir` | (enemy): direction by distance map toward its target, by enemy kind |
| `0x03083A72` | 202 | `TankBattle_EnemyRandomDir` | (enemy): a random direction it can move in |
| `0x03083B68` | 58 | `TankBattle_EnemyTryShoot` | (enemy): fires when its bullet is free, rate by enemy kind |
| `0x03083BA2` | 1196 | `TankBattle_UpdateEnemies` | Per enemy: cooldowns, move step, new direction, shooting |
| `0x03084082` | 76 | `TankBattle_RandomEnemyKind` | Enemy kind by a random draw weighted by level |
| `0x030840CE` | 438 | `TankBattle_SpawnEnemy` | Puts a new enemy on a free spawn cell (max 5 at once) |
| `0x030842C8` | 264 | `TankBattle_SetupLevel` | (level 0..29, else 0): enemy count, seeds the LCG from the level, TankBattle_GenerateMap, player at the start |
| `0x030843D0` | 40 | `TankBattle_StartLevel` | (level): TankBattle_SetupLevel, then the level banner for 25 frames |
| `0x030843F8` | 90 | `TankBattle_BannerTick` | Counts the level banner down, then starts play |
| `0x03084452` | 868 | `TankBattle_Service` | Task 19 (overlay 86, menu record 278): entry window +8 service callback |
| `0x030847EE` | 540 | `TankBattle_Key` | Task 19 (overlay 86, menu record 278): entry window +0xc key callback |
| `0x03084A48` | 236 | `TankBattle_Paint` | Task 19 (overlay 86, menu record 278): entry window +0x10 paint callback |
| `0x03084B34` | 74 | `TankBattle_Init` | Task 19 (overlay 86, menu record 278): entry window +0x14 init callback |
| `0x03084B7E` | 20 | `TankBattle_Deinit` | Task 19 (overlay 86, menu record 278): entry window +0x18 deinit callback |

## Section 87: Maze

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color; same code in 4 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 4 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081654` | 856 | `Maze_Generate` | All walls up, then a depth-first carve with an explicit stack (0x03023d24 / 0x03023faa) [?: algorithm from the loop shape] |
| `0x030819D0` | 46 | `Maze_StartLevel` | (level 0..19, else 0): seeds the generator from the level, Maze_Generate, player at (0, 0), time 800, state 2 |
| `0x030819FE` | 338 | `Maze_DrawMaze` | Black area, then every cell's walls in grey |
| `0x03081B50` | 74 | `Maze_DrawPlayer` | Goal square (yellow, bottom-right) and the player (green) |
| `0x03081B9A` | 316 | `Maze_DrawStatus` | Top bar: score / time and level |
| `0x03081CD6` | 132 | `Maze_RedrawAll` | Clears the screen, status, maze, player, double grey frame |
| `0x03081D5A` | 426 | `Maze_Key` | Task 20 (overlay 87, menu record 281): entry window +0xc key callback |
| `0x03081F2E` | 4 | `Maze_Service` | Task 20 (overlay 87, menu record 281): entry window +8 service callback |
| `0x03081F32` | 396 | `Maze_Paint` | Task 20 (overlay 87, menu record 281): entry window +0x10 paint callback |
| `0x030820BE` | 64 | `Maze_Init` | Task 20 (overlay 87, menu record 281): entry window +0x14 init callback |
| `0x030820FE` | 20 | `Maze_Deinit` | Task 20 (overlay 87, menu record 281): entry window +0x18 deinit callback |

## Section 88: Minesweeper

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 3 game overlays |
| `0x03081668` | 364 | `Minesweeper_NewGame` | (level 0..98, else 0): seeds from tick and level, mine count, lays mines, counts neighbours |
| `0x030817D4` | 248 | `Minesweeper_Open` | (x, y): opens a cell; empty cells flood-open their neighbours with an explicit stack (0x03023d10 / 0x03023e96) |
| `0x030818DC` | 388 | `Minesweeper_DrawCell` | (x, y): closed (bevelled grey), flag, mine or the neighbour number |
| `0x03081A8E` | 32 | `Minesweeper_DrawField` | Every cell; no direct callers found |
| `0x03081AAE` | 346 | `Minesweeper_DrawStatus` | Top bar: score, mines left, level |
| `0x03081C08` | 152 | `Minesweeper_RedrawAll` | Clears the screen, status, every cell |
| `0x03081CA0` | 64 | `Minesweeper_Init` | Task 21 (overlay 88, menu record 280): entry window +0x14 init callback |
| `0x03081CE0` | 20 | `Minesweeper_Deinit` | Task 21 (overlay 88, menu record 280): entry window +0x18 deinit callback |
| `0x03081CF4` | 4 | `Minesweeper_Service` | Task 21 (overlay 88, menu record 280): entry window +8 service callback |
| `0x03081CF8` | 620 | `Minesweeper_Key` | Task 21 (overlay 88, menu record 280): entry window +0xc key callback |
| `0x03081F92` | 340 | `Minesweeper_Paint` | Task 21 (overlay 88, menu record 280): entry window +0x10 paint callback |

## Section 89: Gomoku

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 3 game overlays |
| `0x03081668` | 132 | `Gomoku_DrawDisc` | (cx, cy, r): filled disc in g_text_fg_color as horizontal spans |
| `0x030816EC` | 226 | `Gomoku_CheckWin` | (x, y, player): 1 if the stone at (x, y) completes five in a row in one of the 4 directions |
| `0x030817CE` | 286 | `Gomoku_CountLine` | (x, y, dx, dy, player): stones in a row through (x, y) along (dx, dy) and whether the ends are open |
| `0x030818EC` | 70 | `Gomoku_ScoreCell` | (x, y, player): heuristic value of a move from Gomoku_CountLine in the 4 directions |
| `0x03081932` | 108 | `Gomoku_HasStoneNear` | (x, y, r): 1 if any stone lies within r cells of (x, y) (limits the AI search) |
| `0x0308199E` | 440 | `Gomoku_AiMove` | (\*x, \*y): best cell by attack and defence score; first move in the centre (7, 7) |
| `0x03081B78` | 224 | `Gomoku_DrawCell` | (x, y): stone, cursor or winning-line highlight at one intersection |
| `0x03081C58` | 400 | `Gomoku_DrawBoard` | Wood-coloured board with the 15 x 15 grid lines, then every cell |
| `0x03081E0C` | 310 | `Gomoku_DrawStatus` | Top bar: score and level |
| `0x03081F42` | 130 | `Gomoku_RedrawAll` | Clears the screen, status, board, double grey frame |
| `0x03081FC4` | 100 | `Gomoku_NewGame` | (level 0..19, else 0): empties the board, resets the turn and cursor |
| `0x03082028` | 60 | `Gomoku_Init` | Task 22 (overlay 89, menu record 279): entry window +0x14 init callback |
| `0x03082064` | 20 | `Gomoku_Deinit` | Task 22 (overlay 89, menu record 279): entry window +0x18 deinit callback |
| `0x03082078` | 162 | `Gomoku_Service` | Task 22 (overlay 89, menu record 279): entry window +8 service callback |
| `0x0308211A` | 532 | `Gomoku_Key` | Task 22 (overlay 89, menu record 279): entry window +0xc key callback |
| `0x03082368` | 192 | `Gomoku_Paint` | Task 22 (overlay 89, menu record 279): entry window +0x10 paint callback |

## Section 90: Sudoku

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081668` | 214 | `Sudoku_HasConflict` | (row, col, digit): 1 if the digit appears elsewhere in the row, the column or the 3 x 3 box |
| `0x0308173E` | 92 | `Sudoku_MarkConflicts` | Clears every conflict bit, then sets it on each cell that has one |
| `0x0308179A` | 56 | `Sudoku_SwapRows` | (band, a, b): swaps rows band\*3+a and band\*3+b of the base grid |
| `0x030817D2` | 56 | `Sudoku_SwapCols` | (stack, a, b): swaps two columns inside one 3-column stack |
| `0x0308180A` | 76 | `Sudoku_SwapBands` | (a, b): swaps two 3-row bands |
| `0x03081856` | 76 | `Sudoku_SwapStacks` | (a, b): swaps two 3-column stacks |
| `0x030818A2` | 822 | `Sudoku_Generate` | (level): copies the base grid, shuffles digits / rows / columns, removes cells by level [?: steps from the loops] |
| `0x03081BF4` | 64 | `Sudoku_DrawDigit` | (x, y, digit 1..9, colour): one digit centred at (x, y); no direct callers found |
| `0x03081C34` | 668 | `Sudoku_DrawBoard` | Grid (thick lines every 3 cells), digits (given / entered / conflict colours), cursor |
| `0x03081EE8` | 370 | `Sudoku_DrawStatus` | Top bar: score and level |
| `0x0308205A` | 130 | `Sudoku_RedrawAll` | Clears the screen, status, board, double grey frame |
| `0x030820DC` | 60 | `Sudoku_NewGame` | (level 0..49, else 0): cursor to the centre, seeds from tick and level, Sudoku_Generate |
| `0x03082118` | 60 | `Sudoku_Init` | Task 23 (overlay 90, menu record 282): entry window +0x14 init callback |
| `0x03082154` | 20 | `Sudoku_Deinit` | Task 23 (overlay 90, menu record 282): entry window +0x18 deinit callback |
| `0x03082168` | 56 | `Sudoku_IsSolved` | 1 when every cell holds a digit and none has a conflict |
| `0x030821A0` | 4 | `Sudoku_Service` | Task 23 (overlay 90, menu record 282): entry window +8 service callback |
| `0x030821A4` | 504 | `Sudoku_Key` | Task 23 (overlay 90, menu record 282): entry window +0xc key callback |
| `0x030823D8` | 174 | `Sudoku_Paint` | Task 23 (overlay 90, menu record 282): entry window +0x10 paint callback |

## Section 91: Make24

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081654` | 20 | `Make24_Rand` | LCG step on 0x03023c54, returns the high half |
| `0x03081668` | 24 | `Make24_DivisionOk` | (a, b, op): 0 for a division by zero or one with a remainder, else 1 |
| `0x03081680` | 40 | `Make24_Apply` | (a, b, op 0..3): a + b, a - b, a \* b, a / b |
| `0x030816A8` | 240 | `Make24_Solvable` | (numbers, n): recursive search, 1 if the n numbers can make 24 with + - x / |
| `0x03081798` | 142 | `Make24_Deal` | (level): four random numbers in a range that widens with the level (1..9 up to 8..13), redealt until Make24_Solvable |
| `0x03081826` | 90 | `Make24_PushUndo` | Saves the numbers and their in-use flags (max 3 steps) |
| `0x03081880` | 100 | `Make24_Undo` | Restores the last saved step |
| `0x030818E4` | 66 | `Make24_NextCard` | (from, step): next number still in use, wrapping over the 4 slots |
| `0x03081926` | 164 | `Make24_DrawNumber` | (x, y, value, colour): signed number centred at (x, y) |
| `0x030819E8` | 184 | `Make24_DrawBox` | (x0, y0, x1, y1, colour): filled box with cut (rounded) corners |
| `0x03081AA0` | 42 | `Make24_OperatorColour` | (op): button colour per operator |
| `0x03081ACA` | 512 | `Make24_DrawOperator` | (op 0..3, x, y, colour): + - x / drawn pixel by pixel |
| `0x03081CCA` | 326 | `Make24_DrawCard` | (slot): one number card; yellow = selected, red = first operand |
| `0x03081E12` | 20 | `Make24_DrawCards` | The four cards; no direct callers found |
| `0x03081E26` | 496 | `Make24_DrawOperators` | The four operator buttons, each in its colour |
| `0x0308202C` | 508 | `Make24_DrawMessage` | Message line: wrong (red), solved (green), the expression so far |
| `0x03082228` | 308 | `Make24_DrawStatus` | Top bar: score and level |
| `0x03082382` | 96 | `Make24_RedrawAll` | Clears the screen, status, title and hint lines, cards, operators, message |
| `0x030823E2` | 64 | `Make24_NewRound` | (level 0..49, else 0): seeds the PRNG, Make24_Deal, clears selection and undo |
| `0x03082422` | 60 | `Make24_Init` | Task 24 (overlay 91, menu record 283): entry window +0x14 init callback |
| `0x0308245E` | 20 | `Make24_Deinit` | Task 24 (overlay 91, menu record 283): entry window +0x18 deinit callback |
| `0x03082472` | 4 | `Make24_Service` | Task 24 (overlay 91, menu record 283): entry window +8 service callback |
| `0x03082476` | 888 | `Make24_Key` | Task 24 (overlay 91, menu record 283): entry window +0xc key callback |
| `0x03082828` | 210 | `Make24_Paint` | Task 24 (overlay 91, menu record 283): entry window +0x10 paint callback |

## Section 92: Number Merge

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081654` | 20 | `NumberMerge_Rand` | LCG step on 0x03023bf0, returns the high half |
| `0x03081668` | 32 | `NumberMerge_TileValue` | (exponent): 1 &lt;&lt; exponent (0 for an empty cell) |
| `0x03081688` | 84 | `NumberMerge_TileColour` | (exponent 0..11): tile colour table |
| `0x030816E8` | 12 | `NumberMerge_TextColour` | (exponent): black on the light tiles (2, 4), else white |
| `0x030816F4` | 150 | `NumberMerge_DrawNumber` | (x, y, value, colour): number centred at (x, y); no direct callers found |
| `0x0308178A` | 138 | `NumberMerge_DrawTile` | (x0, y0, x1, y1, colour): tile with rounded corners on the board colour 0x8c71 |
| `0x03081814` | 758 | `NumberMerge_DrawBoard` | Board background and every tile with its value and colour |
| `0x03081B2A` | 428 | `NumberMerge_DrawStatus` | Top bar: score and level |
| `0x03081CD6` | 42 | `NumberMerge_RedrawAll` | Clears the screen, status, board |
| `0x03081D00` | 152 | `NumberMerge_AddTile` | Puts a new tile on a random empty cell; 0 = board full |
| `0x03081D98` | 258 | `NumberMerge_SlideLeft` | Slides and merges every row to the left (each tile merges once), scores; returns whether anything moved |
| `0x03081E9A` | 88 | `NumberMerge_Rotate` | Rotates the board 90 degrees; no direct callers found (NumberMerge_Move has it inline) |
| `0x03081EF2` | 68 | `NumberMerge_CanMove` | 1 if a cell is empty or two neighbours are equal |
| `0x03081F58` | 354 | `NumberMerge_Move` | (direction): rotate, NumberMerge_SlideLeft, rotate back; moved -> NumberMerge_AddTile, stuck -> game over |
| `0x030820BA` | 86 | `NumberMerge_NewGame` | (level 0..49, else 0): seeds the PRNG, empties the board, two starting tiles |
| `0x03082110` | 62 | `NumberMerge_Init` | Task 25 (overlay 92, menu record 284): entry window +0x14 init callback |
| `0x0308214E` | 20 | `NumberMerge_Deinit` | Task 25 (overlay 92, menu record 284): entry window +0x18 deinit callback |
| `0x03082162` | 4 | `NumberMerge_Service` | Task 25 (overlay 92, menu record 284): entry window +8 service callback |
| `0x03082166` | 252 | `NumberMerge_Key` | Task 25 (overlay 92, menu record 284): entry window +0xc key callback |
| `0x03082262` | 372 | `NumberMerge_Paint` | Task 25 (overlay 92, menu record 284): entry window +0x10 paint callback |

## Section 93: Number Slide

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081668` | 150 | `NumberSlide_DrawNumber` | (x, y, value, colour): number centred at (x, y); no direct callers found |
| `0x030816FE` | 138 | `NumberSlide_DrawTile` | (x0, y0, x1, y1, colour): tile with rounded corners |
| `0x03081788` | 58 | `NumberSlide_TileColour` | (n): tile colour by n % 6 |
| `0x030817C8` | 26 | `NumberSlide_TextColour` | Number colour for a tile colour: white on the dark ones, else black |
| `0x030817E2` | 700 | `NumberSlide_DrawBoard` | Board background, every tile and the cursor |
| `0x03081ABC` | 422 | `NumberSlide_DrawStatus` | Top bar: score and level |
| `0x03081C62` | 42 | `NumberSlide_RedrawAll` | Clears the screen, status, board |
| `0x03081CAC` | 118 | `NumberSlide_MoveBlank` | (direction): swaps the blank with its neighbour (used to shuffle); 0 = moved |
| `0x03081D22` | 186 | `NumberSlide_MoveCursor` | (direction): moves the cursor; on a tile next to the blank the tile slides into it |
| `0x03081DDC` | 134 | `NumberSlide_Shuffle` | (level): 60 + 6 \* level random blank moves (max 400), so the puzzle stays solvable |
| `0x03081E82` | 74 | `NumberSlide_NewGame` | (level 0..49, else 0): seeds the LCG, tiles in order, NumberSlide_Shuffle |
| `0x03081ECC` | 58 | `NumberSlide_Init` | Task 26 (overlay 93, menu record 285): entry window +0x14 init callback |
| `0x03081F06` | 20 | `NumberSlide_Deinit` | Task 26 (overlay 93, menu record 285): entry window +0x18 deinit callback |
| `0x03081F1A` | 4 | `NumberSlide_Service` | Task 26 (overlay 93, menu record 285): entry window +8 service callback |
| `0x03081F1E` | 504 | `NumberSlide_Key` | Task 26 (overlay 93, menu record 285): entry window +0xc key callback |
| `0x03082116` | 182 | `NumberSlide_Paint` | Task 26 (overlay 93, menu record 285): entry window +0x10 paint callback |

## Section 94: Match3

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color; same code in 4 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 4 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081654` | 96 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x030816B4` | 20 | `Match3_Rand` | LCG step on 0x03023bc8, returns the high half |
| `0x030816C8` | 46 | `Match3_GemColour` | (kind 1..6): gem colour |
| `0x030816FE` | 756 | `Match3_DrawGem` | (kind, x, y): one gem, shape and colour by kind |
| `0x03081A08` | 338 | `Match3_DrawCell` | (row, col): cell background and its gem |
| `0x03081B62` | 198 | `Match3_DrawCursor` | Cursor frame and the selected gem's frame; tail-called from Match3_DrawBoard |
| `0x03081C28` | 56 | `Match3_DrawBoard` | Board background, every cell, then Match3_DrawCursor |
| `0x03081C60` | 342 | `Match3_DrawStatus` | Top bar: score, level, moves |
| `0x03081DD0` | 30 | `Match3_RedrawAll` |  |
| `0x03081DEE` | 176 | `Match3_InRun` | (row, col): 1 if the gem is part of 3 or more equal gems in its row or column |
| `0x03081E9E` | 226 | `Match3_FindMatches` | (u8 marks[49]): marks every gem in a run of 3+; returns the count |
| `0x03081F80` | 26 | `Match3_CountMarks` | (marks[49]): number of marked cells |
| `0x03081F9A` | 38 | `Match3_ClearMarked` | (marks[49]): empties every marked cell, returns the count |
| `0x03081FC0` | 86 | `Match3_Collapse` | Gems fall down into empty cells, column by column |
| `0x03082016` | 68 | `Match3_Refill` | Random gems into the empty cells; no direct callers found (Match3_Step has it inline) |
| `0x0308205A` | 122 | `Match3_FillBoard` | Random board with no ready-made run (redraws a cell while Match3_InRun) |
| `0x030820D4` | 210 | `Match3_HasMove` | Tries every neighbour swap on a copy: 1 if one makes a run |
| `0x030821A6` | 106 | `Match3_NewGame` | (level 0..49, else 0): seeds the LCG, Match3_FillBoard until Match3_HasMove (max 50 tries) |
| `0x03082234` | 54 | `Match3_Init` | Task 27 (overlay 94, menu record 286): entry window +0x14 init callback |
| `0x0308226A` | 20 | `Match3_Deinit` | Task 27 (overlay 94, menu record 286): entry window +0x18 deinit callback |
| `0x0308227E` | 234 | `Match3_Step` | Service step: clears marked runs (score = count x combo x 10), Match3_Collapse, refill, new runs -> next combo step |
| `0x03082368` | 32 | `Match3_Service` | Task 27 (overlay 94, menu record 286): entry window +8 service callback |
| `0x03082388` | 418 | `Match3_DrawMatchMarks` | Outlines the gems marked for removal |
| `0x0308252A` | 602 | `Match3_Key` | Task 27 (overlay 94, menu record 286): entry window +0xc key callback |
| `0x030827AA` | 300 | `Match3_Paint` | Task 27 (overlay 94, menu record 286): entry window +0x10 paint callback |

## Section 95: Pair Link

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081654` | 96 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x030816B4` | 20 | `PairLink_Rand` | LCG step on 0x03023bcc, returns the high half |
| `0x030816C8` | 46 | `PairLink_SymbolColour` | (kind 1..6): symbol colour |
| `0x030816FE` | 480 | `PairLink_DrawSymbol` | (kind, x, y): the symbol on a tile by kind |
| `0x030818E6` | 434 | `PairLink_DrawCell` | (row, col): empty cell or tile with its symbol |
| `0x03081AB2` | 200 | `PairLink_DrawCursor` | Cursor frame and the selected tile's frame; tail-called from PairLink_DrawBoard |
| `0x03081B7A` | 76 | `PairLink_DrawBoard` | Board background, every inner cell, then PairLink_DrawCursor |
| `0x03081BC6` | 298 | `PairLink_DrawStatus` | Top bar: score, level, pairs left |
| `0x03081CF0` | 30 | `PairLink_RedrawAll` | Clears the screen, status, board |
| `0x03081D0E` | 36 | `PairLink_CellEmpty` | (row, col): 1 if inside the grid and empty |
| `0x03081D32` | 166 | `PairLink_LineClear` | (r1, c1, r2, c2): 1 if the straight row or column segment between them is empty |
| `0x03081DD8` | 506 | `PairLink_FindPath` | (r1, c1, r2, c2, \*corner1, \*corner2): path with 0, 1 or 2 turns through empty cells; corners out |
| `0x03081FEE` | 152 | `PairLink_HasPair` | 1 if some pair of equal tiles is still connectable |
| `0x03082086` | 64 | `PairLink_CellCentre` | (row, col, \*x, \*y): pixel centre of a cell; border cells map to the board edge |
| `0x030820C6` | 344 | `PairLink_DrawPath` |  |
| `0x0308221E` | 262 | `PairLink_NewGame` | (level 0..49, else 0): seeds the LCG, places tile pairs, shuffles |
| `0x03082324` | 56 | `PairLink_Init` | Task 28 (overlay 95, menu record 287): entry window +0x14 init callback |
| `0x0308235C` | 20 | `PairLink_Deinit` | Task 28 (overlay 95, menu record 287): entry window +0x18 deinit callback |
| `0x03082370` | 32 | `PairLink_Service` | Task 28 (overlay 95, menu record 287): entry window +8 service callback |
| `0x03082390` | 684 | `PairLink_Key` | Task 28 (overlay 95, menu record 287): entry window +0xc key callback |
| `0x0308266E` | 274 | `PairLink_Paint` | Task 28 (overlay 95, menu record 287): entry window +0x10 paint callback |

## Section 96: Reversi

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081654` | 96 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x030816B4` | 20 | `Reversi_Rand` | LCG step on 0x03023be4, returns the high half |
| `0x030816C8` | 30 | `Reversi_CountDiscs` | (player): discs of that colour on the board |
| `0x030816E6` | 88 | `Reversi_CountFlips` | (row, col, dr, dc, player): opponent discs closed in along one direction (0 if not closed by an own disc) |
| `0x0308173E` | 142 | `Reversi_IsValidMove` | (row, col, player): 1 if the cell is empty and flips at least one disc |
| `0x030817CC` | 44 | `Reversi_HasMove` | (player): 1 if the player has any valid move |
| `0x030817F8` | 212 | `Reversi_Place` | (row, col, player): puts the disc and flips the closed-in lines in all 8 directions; returns the number of flipped discs (0 = not a legal move) |
| `0x030818CC` | 78 | `Reversi_Evaluate` | Board value from the position weight table 0x0306f0e4 (x3 for the AI's discs, x-3 for the player's) |
| `0x0308191A` | 530 | `Reversi_AiMove` | Tries every valid move and scores it with Reversi_Evaluate (one ply below 25 moves, two after) |
| `0x03081B48` | 376 | `Reversi_DrawCell` | (row, col): board square and its disc (with highlight) |
| `0x03081CC2` | 74 | `Reversi_DrawCursor` | Cursor frame on the board; tail-called from Reversi_DrawBoard |
| `0x03081D0C` | 152 | `Reversi_DrawBoard` | Green board with grid lines, every cell, then Reversi_DrawCursor |
| `0x03081DA4` | 424 | `Reversi_DrawStatus` | Top bar: both disc counts and whose turn |
| `0x03081F6C` | 30 | `Reversi_RedrawAll` | Clears the screen, status, board |
| `0x03081F8A` | 72 | `Reversi_NewGame` | (level 0..49, else 0): empty board with the 4 starting discs, player to move |
| `0x03081FD2` | 56 | `Reversi_Init` | Task 29 (overlay 96, menu record 288): entry window +0x14 init callback |
| `0x0308200A` | 20 | `Reversi_Deinit` | Task 29 (overlay 96, menu record 288): entry window +0x18 deinit callback |
| `0x0308201E` | 126 | `Reversi_CheckGameOver` | When neither side can move: counts the discs and sets the result |
| `0x0308209C` | 200 | `Reversi_Service` | Task 29 (overlay 96, menu record 288): entry window +8 service callback |
| `0x03082164` | 506 | `Reversi_Key` | Task 29 (overlay 96, menu record 288): entry window +0xc key callback |
| `0x03082382` | 302 | `Reversi_Paint` | Task 29 (overlay 96, menu record 288): entry window +0x10 paint callback |

## Section 97: Chinese Checkers

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 58 | `ChineseCheckers_IsBoardCell` | (row, col): 1 if (row, col) is a hole of the star (inside the shape and row ^ col even) |
| `0x030815FE` | 22 | `ChineseCheckers_InTarget` | (row, col, player): 1 if the row is in the player's target corner (player 1: rows 0-3, else rows 13-16) |
| `0x03081614` | 208 | `ChineseCheckers_NewGame` | (level 0..29, else 0): empties the board, places both sides' pieces, cursor and turn |
| `0x030816E4` | 342 | `ChineseCheckers_MarkReachable` | Marks every hole the selected piece can reach: one step or chains of jumps in the 6 directions (explicit queue) |
| `0x0308183A` | 106 | `ChineseCheckers_HasWon` | (player): 1 when all the player's pieces sit in the target corner |
| `0x030818A4` | 522 | `ChineseCheckers_AiTurn` |  |
| `0x03081ACC` | 228 | `ChineseCheckers_FillTriangle` | (x0, y0, x1, y1, x2, y2, colour): filled triangle by scanlines |
| `0x03081BB0` | 28 | `Game_ISqrt` ? | Integer square root by counting up (n &lt;= 0 -> 0) |
| `0x03081BCC` | 130 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc as horizontal spans, sets g_text_fg_color |
| `0x03081C4E` | 240 | `Game_DrawRing` ? | Game drawing helper (cx, cy, r, color): circle outline, sets g_text_fg_color |
| `0x03081D3E` | 114 | `ChineseCheckers_DrawStatus` | Top bar: level number and turn |
| `0x03081DB0` | 584 | `ChineseCheckers_DrawBoard` | Round board (r 100) with rings, the 6 coloured corner triangles, every hole and piece |
| `0x0308200A` | 30 | `ChineseCheckers_RedrawAll` | Clears the screen, status, board |
| `0x03082028` | 58 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline as four 1-pixel Gui_FillRect; same code in 2 game overlays |
| `0x03082062` | 168 | `ChineseCheckers_DrawMessage` | (text, colour): centred message box (win / lose) |
| `0x0308210A` | 48 | `ChineseCheckers_MoveCursor` | (drow, dcol): moves the cursor to that hole if it is a board cell, redraw message 0x189 |
| `0x0308213A` | 128 | `ChineseCheckers_DrawCelebration` | Win animation: rings of sparks at radius 8 / 16 / 24 around the corners |
| `0x030821BA` | 286 | `ChineseCheckers_DrawPieces` | Every piece, the cursor and the reachable marks |

## Section 98: Jigsaw Puzzle

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 180 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline in g_text_fg_color, edges inline |
| `0x03081732` | 84 | `JigsawPuzzle_CanvasFillRect` | (x0, y0, x1, y1, colour): filled rectangle on the 40 x 40 canvas, clipped |
| `0x03081786` | 146 | `JigsawPuzzle_CanvasFillEllipse` |  |
| `0x03081818` | 12 | `JigsawPuzzle_CanvasFillCircle` | (cx, cy, r, colour): JigsawPuzzle_CanvasFillEllipse with rx = ry |
| `0x03081824` | 286 | `JigsawPuzzle_CanvasFillTriangle` | (x0, y0, x1, y1, x2, y2, colour): filled triangle on the canvas |
| `0x03081942` | 160 | `JigsawPuzzle_CanvasLine` | (x0, y0, x1, y1, colour): straight line on the canvas (Bresenham) |
| `0x030819F2` | 56 | `JigsawPuzzle_CanvasBox` | (x0, y0, x1, y1, colour): rectangle with a black 1 px outline |
| `0x03081A2A` | 50 | `JigsawPuzzle_CanvasBlob` | (cx, cy, rx, ry, colour): ellipse with a black 1 px outline |
| `0x03081A5C` | 12 | `JigsawPuzzle_CanvasDisc` | (cx, cy, r, colour): JigsawPuzzle_CanvasBlob with rx = ry |
| `0x03081A68` | 18 | `JigsawPuzzle_StepAway` | Moves a corner one pixel away from the centre |
| `0x03081A7A` | 154 | `JigsawPuzzle_CanvasTriangle` | (x0, y0, x1, y1, x2, y2, colour): triangle with a black outline (inner triangle inset by JigsawPuzzle_StepAway) |
| `0x03081B14` | 178 | `JigsawPuzzle_DrawPicture00` | Canvas picture of level 0 (sky, ground and shapes from the canvas primitives), case 0 of JigsawPuzzle_DrawPicture |
| `0x03081BC6` | 154 | `JigsawPuzzle_DrawPicture01` | Canvas picture of level 1 (sky, ground and shapes from the canvas primitives), case 1 of JigsawPuzzle_DrawPicture |
| `0x03081C60` | 266 | `JigsawPuzzle_DrawPicture02` | Canvas picture of level 2 (sky, ground and shapes from the canvas primitives), case 2 of JigsawPuzzle_DrawPicture |
| `0x03081D6A` | 252 | `JigsawPuzzle_DrawPicture03` | Canvas picture of level 3 (sky, ground and shapes from the canvas primitives), case 3 of JigsawPuzzle_DrawPicture |
| `0x03081E66` | 168 | `JigsawPuzzle_DrawPicture04` | Canvas picture of level 4 (sky, ground and shapes from the canvas primitives), case 4 of JigsawPuzzle_DrawPicture |
| `0x03081F14` | 136 | `JigsawPuzzle_DrawPicture05` | Canvas picture of level 5 (sky, ground and shapes from the canvas primitives), case 5 of JigsawPuzzle_DrawPicture |
| `0x03081F9C` | 180 | `JigsawPuzzle_DrawPicture06` | Canvas picture of level 6 (sky, ground and shapes from the canvas primitives), case 6 of JigsawPuzzle_DrawPicture |
| `0x03082050` | 214 | `JigsawPuzzle_DrawPicture07` | Canvas picture of level 7 (sky, ground and shapes from the canvas primitives), case 7 of JigsawPuzzle_DrawPicture |
| `0x03082126` | 166 | `JigsawPuzzle_DrawPicture08` | Canvas picture of level 8 (sky, ground and shapes from the canvas primitives), case 8 of JigsawPuzzle_DrawPicture |
| `0x030821CC` | 176 | `JigsawPuzzle_DrawPicture09` | Canvas picture of level 9 (sky, ground and shapes from the canvas primitives), case 9 of JigsawPuzzle_DrawPicture |
| `0x0308227C` | 294 | `JigsawPuzzle_DrawPicture10` | Canvas picture of level 10 (sky, ground and shapes from the canvas primitives), case 10 of JigsawPuzzle_DrawPicture |
| `0x030823A2` | 274 | `JigsawPuzzle_DrawPicture11` | Canvas picture of level 11 (sky, ground and shapes from the canvas primitives), case 11 of JigsawPuzzle_DrawPicture |
| `0x030824B4` | 274 | `JigsawPuzzle_DrawPicture12` | Canvas picture of level 12 (sky, ground and shapes from the canvas primitives), case 12 of JigsawPuzzle_DrawPicture |
| `0x030825C6` | 242 | `JigsawPuzzle_DrawPicture13` | Canvas picture of level 13 (sky, ground and shapes from the canvas primitives), case 13 of JigsawPuzzle_DrawPicture |
| `0x030826B8` | 250 | `JigsawPuzzle_DrawPicture14` | Canvas picture of level 14 (sky, ground and shapes from the canvas primitives), case 14 of JigsawPuzzle_DrawPicture |
| `0x030827B2` | 168 | `JigsawPuzzle_DrawPicture15` | Canvas picture of level 15 (sky, ground and shapes from the canvas primitives), case 15 of JigsawPuzzle_DrawPicture |
| `0x0308285A` | 190 | `JigsawPuzzle_DrawPicture16` | Canvas picture of level 16 (sky, ground and shapes from the canvas primitives), case 16 of JigsawPuzzle_DrawPicture |
| `0x03082918` | 166 | `JigsawPuzzle_DrawPicture17` | Canvas picture of level 17 (sky, ground and shapes from the canvas primitives), case 17 of JigsawPuzzle_DrawPicture |
| `0x030829BE` | 216 | `JigsawPuzzle_DrawPicture18` | Canvas picture of level 18 (sky, ground and shapes from the canvas primitives), case 18 of JigsawPuzzle_DrawPicture |
| `0x03082A96` | 194 | `JigsawPuzzle_DrawPicture19` | Canvas picture of level 19 (sky, ground and shapes from the canvas primitives), case 19 of JigsawPuzzle_DrawPicture |
| `0x03082B58` | 246 | `JigsawPuzzle_DrawPicture20` | Canvas picture of level 20 (sky, ground and shapes from the canvas primitives), case 20 of JigsawPuzzle_DrawPicture |
| `0x03082C4E` | 198 | `JigsawPuzzle_DrawPicture21` | Canvas picture of level 21 (sky, ground and shapes from the canvas primitives), case 21 of JigsawPuzzle_DrawPicture |
| `0x03082D14` | 232 | `JigsawPuzzle_DrawPicture22` | Canvas picture of level 22 (sky, ground and shapes from the canvas primitives), case 22 of JigsawPuzzle_DrawPicture |
| `0x03082DFC` | 236 | `JigsawPuzzle_DrawPicture23` | Canvas picture of level 23 (sky, ground and shapes from the canvas primitives), case 23 of JigsawPuzzle_DrawPicture |
| `0x03082EE8` | 216 | `JigsawPuzzle_DrawPicture24` | Canvas picture of level 24 (sky, ground and shapes from the canvas primitives), case 24 of JigsawPuzzle_DrawPicture |
| `0x03082FC0` | 230 | `JigsawPuzzle_DrawPicture25` | Canvas picture of level 25 (sky, ground and shapes from the canvas primitives), case 25 of JigsawPuzzle_DrawPicture |
| `0x030830A6` | 240 | `JigsawPuzzle_DrawPicture26` | Canvas picture of level 26 (sky, ground and shapes from the canvas primitives), case 26 of JigsawPuzzle_DrawPicture |
| `0x03083196` | 200 | `JigsawPuzzle_DrawPicture27` | Canvas picture of level 27 (sky, ground and shapes from the canvas primitives), case 27 of JigsawPuzzle_DrawPicture |
| `0x0308325E` | 264 | `JigsawPuzzle_DrawPicture28` | Canvas picture of level 28 (sky, ground and shapes from the canvas primitives), case 28 of JigsawPuzzle_DrawPicture |
| `0x03083366` | 252 | `JigsawPuzzle_DrawPicture29` | Canvas picture of level 29 (sky, ground and shapes from the canvas primitives), case 29 of JigsawPuzzle_DrawPicture |
| `0x03083462` | 136 | `JigsawPuzzle_DrawPicture` |  |
| `0x03083508` | 264 | `JigsawPuzzle_DrawTile` | (x, y, size, tile): draws one tile by scaling its part of the 40 x 40 canvas |
| `0x03083610` | 138 | `JigsawPuzzle_DrawBox` | (x0, y0, x1, y1, colour): filled box with rounded corners; no direct callers found |
| `0x0308369A` | 70 | `JigsawPuzzle_CountInversions` | (n): inversion count of the tile order (blank ignored) |
| `0x030836E0` | 140 | `JigsawPuzzle_IsSolvable` | (n): finds the blank and checks the inversion parity (N x N sliding puzzle rule) |
| `0x0308376C` | 50 | `JigsawPuzzle_IsSolved` | (n): 1 when tiles 1..n\*n-1 are in order |
| `0x0308379E` | 246 | `JigsawPuzzle_Shuffle` | (level, n): Fisher-Yates shuffle of the tiles until solvable and not already solved |
| `0x030838A8` | 60 | `JigsawPuzzle_NewGame` | (level 0..29, else 0): grid size by level, JigsawPuzzle_DrawPicture, JigsawPuzzle_Shuffle, counters, state 2 |
| `0x030838E4` | 66 | `JigsawPuzzle_Init` | Task 31 (overlay 98, menu record 289): entry window +0x14 init callback |
| `0x03083926` | 20 | `JigsawPuzzle_Deinit` | Task 31 (overlay 98, menu record 289): entry window +0x18 deinit callback |
| `0x0308393A` | 128 | `JigsawPuzzle_DrawCursor` | Cursor frame on the selected tile; tail-called from JigsawPuzzle_DrawBoard |
| `0x030839BA` | 344 | `JigsawPuzzle_DrawBoard` | Board background, every tile (blank as background), then JigsawPuzzle_DrawCursor |
| `0x03083B12` | 358 | `JigsawPuzzle_DrawStatus` | Top bar: moves and level |
| `0x03083C78` | 30 | `JigsawPuzzle_RedrawAll` | Clears the screen, status, board |
| `0x03083C96` | 114 | `JigsawPuzzle_TrySlide` | (r1, c1, r2, c2): slides tile (r1, c1) into the blank (r2, c2) when they are neighbours; 1 = moved |
| `0x03083D28` | 66 | `JigsawPuzzle_FindBlank` | (\*row, \*col): position of the blank tile |
| `0x03083D6A` | 4 | `JigsawPuzzle_Service` | Task 31 (overlay 98, menu record 289): entry window +8 service callback |
| `0x03083D6E` | 660 | `JigsawPuzzle_Key` | Task 31 (overlay 98, menu record 289): entry window +0xc key callback |
| `0x03084002` | 204 | `JigsawPuzzle_Paint` | Task 31 (overlay 98, menu record 289): entry window +0x10 paint callback |

## Section 99: Memory Match

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine |
| `0x03081668` | 58 | `MemoryMatch_SymbolColour` | (kind): symbol colour by kind % 6 |
| `0x030816A8` | 56 | `MemoryMatch_GridSize` | (level, \*rows, \*cols, \*pairs): 4 x 4 / 8 below level 7, 4 x 5 / 10 below 14, else 5 x 6 / 15; no direct callers found (MemoryMatch_NewGame has it inline) |
| `0x030816E0` | 14 | `MemoryMatch_CardSize` | (n): card size in pixels = (199 - 3n) / n |
| `0x030816EE` | 372 | `MemoryMatch_NewGame` | (level 0..29, else 0): grid size, deals the pairs in random order, all face down, counters |
| `0x03081862` | 66 | `MemoryMatch_Init` | Task 32 (overlay 99, menu record 290): entry window +0x14 init callback |
| `0x030818A4` | 20 | `MemoryMatch_Deinit` | Task 32 (overlay 99, menu record 290): entry window +0x18 deinit callback |
| `0x030818B8` | 138 | `MemoryMatch_DrawBox` | (x0, y0, x1, y1, colour): filled box with rounded corners |
| `0x03081942` | 96 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x030819C4` | 1710 | `MemoryMatch_DrawSymbol` | (kind 0..14, x, y, size): the picture on a card face (switch over 15 shapes built from discs and boxes); tail-called from MemoryMatch_DrawCard |
| `0x0308208A` | 318 | `MemoryMatch_DrawCard` | (x, y, size, card, face up): card back, or the face with MemoryMatch_DrawSymbol |
| `0x030821C8` | 150 | `MemoryMatch_DrawCursor` | Cursor frame on the selected card; tail-called from MemoryMatch_RedrawAll |
| `0x0308226A` | 396 | `MemoryMatch_DrawBoard` | Play area, every card at its grid position |
| `0x030823F6` | 298 | `MemoryMatch_DrawStatus` | Top bar: moves / score and level |
| `0x03082520` | 30 | `MemoryMatch_RedrawAll` | Clears the screen, status, board, then MemoryMatch_DrawCursor |
| `0x0308253E` | 140 | `MemoryMatch_Service` | Task 32 (overlay 99, menu record 290): entry window +8 service callback |
| `0x030825CA` | 474 | `MemoryMatch_Key` | Task 32 (overlay 99, menu record 290): entry window +0xc key callback |
| `0x030827D8` | 204 | `MemoryMatch_Paint` | Task 32 (overlay 99, menu record 290): entry window +0x10 paint callback |

## Section 100: Bomber

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 8 game overlays |
| `0x03081654` | 20 | `Bomber_Rand` | LCG step on 0x03023d08, returns the high half |
| `0x03081668` | 24 | `Bomber_AllEnemiesDead` | 1 when none of the 8 enemies is alive |
| `0x03081680` | 98 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc (r &lt; 1 -> nothing) |
| `0x030816E2` | 134 | `Bomber_DrawSteelBlock` | (x, y): 18 px grey bevelled block (indestructible) |
| `0x03081768` | 142 | `Bomber_DrawBrickBlock` | (x, y): 18 px brick block (destructible) |
| `0x030817F6` | 476 | `Bomber_DrawField` | Green field with an 18 px grid and every block |
| `0x030819E6` | 116 | `Bomber_DrawBomb` | (col, row, fuse): black bomb that pulses as the fuse runs down |
| `0x03081A5A` | 100 | `Bomber_DrawFlame` | (col, row, timer): explosion flame, size by its timer |
| `0x03081ABE` | 814 | `Bomber_DrawPickup` | (col, row, kind): pickup tile with its icon (extra bomb, range, ...) |
| `0x03081DEC` | 298 | `Bomber_DrawExit` | (col, row, shown, open): exit door: grey, yellow, or open |
| `0x03081F1C` | 222 | `Bomber_DrawSparkle` ? | (col, row): yellow sparkle pixels (exit / pickup highlight) [?] |
| `0x03081FFA` | 250 | `Bomber_DrawEnemy` | (x, y, kind): enemy sprite, colours by kind |
| `0x030820F4` | 318 | `Bomber_DrawPlayer` | The player at its cell plus the movement offset; blinks while invulnerable |
| `0x03082244` | 118 | `Bomber_DrawLifeIcon` | (x, y, filled): life icon in the status bar |
| `0x030822BA` | 456 | `Bomber_DrawStatus` | Top bar: score, stage, lives, bombs; tail-called from Bomber_DrawPlayfield |
| `0x03082482` | 802 | `Bomber_DrawPlayfield` | Clears the screen, Bomber_DrawField, bombs, flames, pickups, exit, enemies, player, frame, then Bomber_DrawStatus |
| `0x030827DE` | 228 | `Bomber_DrawCelebration` | Stage-clear animation: rings of sparks (red, yellow, cyan) spreading out |
| `0x030828C2` | 132 | `Bomber_DrawBanner` | Boxed "STAGE N" banner in the middle of the screen |
| `0x03082946` | 60 | `Bomber_PlayerCell` | (\*col, \*row): the player's cell (the next one once the move offset passes half a cell) |
| `0x03082982` | 70 | `Bomber_EnemyCell` | (enemy, \*col, \*row): an enemy's cell, same rule |
| `0x030829C8` | 84 | `Bomber_EnemyPixelPos` | (enemy, \*x, \*y): an enemy's pixel position with its movement offset |
| `0x03082A1C` | 86 | `Bomber_CellFree` |  |
| `0x03082A72` | 310 | `Bomber_BuildField` | (level): steel pillars and border, random bricks (pattern by level & 3), start corner kept free |
| `0x03082BE0` | 60 | `Bomber_RandomPickup` | Pickup kind under a destroyed brick by a percentage draw (or none) |
| `0x03082C1C` | 372 | `Bomber_SpawnEnemies` | Puts the level's enemies (count and kinds by level) on free cells away from the start; tail-called from Bomber_SetupLevel |
| `0x03082D90` | 278 | `Bomber_PlaceExit` | Hides the exit under a random brick |
| `0x03082EA6` | 176 | `Bomber_SetupLevel` | (level 0..29, else 0): seeds the LCG (tick ^ level \* 0x1eef + 0x12345678), Bomber_BuildField, Bomber_PlaceExit, player at the start, then Bomber_SpawnEnemies |
| `0x03082F56` | 40 | `Bomber_StartLevel` | (level): Bomber_SetupLevel, then the stage banner for 25 frames |
| `0x03082F7E` | 86 | `Bomber_BannerTick` | Counts the stage banner down, then starts play |
| `0x03083038` | 386 | `Bomber_Explode` |  |
| `0x030831BA` | 102 | `Bomber_DropBomb` | Places a bomb on the player's cell if fewer than the allowed number are in play |
| `0x03083220` | 88 | `Bomber_TickBombs` |  |
| `0x03083278` | 48 | `Bomber_DetonateAll` | Explodes every bomb now (remote detonation) |
| `0x030832A8` | 74 | `Bomber_TickFlames` | Counts the flame timers down and clears the flames |
| `0x030832F2` | 130 | `Bomber_KillPlayer` | Player explosion at its position, one life less / game over (only while running and not invulnerable) |
| `0x03083374` | 34 | `Bomber_OppositeDir` | (direction 0..3): the opposite direction (0 &lt;-> 2, 1 &lt;-> 3), else 0xff |
| `0x03083396` | 134 | `Bomber_PlayerTurn` | (direction): turns the player and starts moving when the next cell is free |
| `0x03083440` | 24 | `Bomber_StopMove` | Key released: cancels a move that has not passed half a cell |
| `0x03083458` | 184 | `Bomber_PlayerStep` | Advances the player's move offset, continues while the key is held |
| `0x03083510` | 154 | `Bomber_PickUp` | Takes a pickup on the player's cell: 1 more bombs (max 6), 2 more range, ... |
| `0x030835AA` | 346 | `Bomber_EnemyChooseDir` | (enemy): random free direction, preferring not to turn back |
| `0x03083704` | 80 | `Bomber_EnemyKilled` | (enemy): explosion at the enemy, score 50 / 80 / 100 by kind |
| `0x03083754` | 392 | `Bomber_UpdateEnemies` | Per enemy: move step, new direction, death in flames, touching the player |
| `0x03083908` | 70 | `Bomber_CheckPlayerFlame` | The player stands in a flame -> Bomber_KillPlayer |
| `0x0308394E` | 166 | `Bomber_CheckExit` | All enemies dead and the player on the exit: stage bonus (100 + 10 x level), clear animation, next stage |
| `0x030839F4` | 264 | `Bomber_Service` | Task 44 (overlay 100, not in the game menu; game identified from its code: bomb-laying maze game): entry window +8 service callback |
| `0x03083AFC` | 452 | `Bomber_Key` | Task 44 (overlay 100, not in the game menu; game identified from its code: bomb-laying maze game): entry window +0xc key callback |
| `0x03083CEE` | 246 | `Bomber_Paint` | Task 44 (overlay 100, not in the game menu; game identified from its code: bomb-laying maze game): entry window +0x10 paint callback |
| `0x03083DE4` | 78 | `Bomber_Init` | Task 44 (overlay 100, not in the game menu; game identified from its code: bomb-laying maze game): entry window +0x14 init callback |
| `0x03083E32` | 26 | `Bomber_Deinit` | Task 44 (overlay 100, not in the game menu; game identified from its code: bomb-laying maze game): entry window +0x18 deinit callback |
| `0x03083E70` | 42 | `Game_DrawHLine2` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays (second copy in this overlay: it holds two games) |
| `0x03083E9A` | 42 | `Game_DrawVLine2` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays (second copy in this overlay: it holds two games) |
| `0x03083EC4` | 104 | `Game_DrawRectOutline2` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline, vertical edges inline (second copy in this overlay) |
| `0x03083F58` | 138 | `Flappy_NewGame` | (level 0..29, else 0): bird at y 100, four pipe pairs with random gaps, counters |
| `0x03083FE2` | 68 | `Flappy_Init` | Task 33 (overlay 100, not in the game menu; game identified from its code: tap-to-flap through pipe gaps): entry window +0x14 init callback |
| `0x03084026` | 20 | `Flappy_Deinit` | Task 33 (overlay 100, not in the game menu; game identified from its code: tap-to-flap through pipe gaps): entry window +0x18 deinit callback |
| `0x0308403A` | 96 | `Game_FillCircle2` ? | Game drawing helper (cx, cy, r, color): filled disc (second copy in this overlay) |
| `0x0308409A` | 62 | `Flappy_DrawPipe` | (x, gap centre, gap height): green pipe above and below the gap; no direct callers found |
| `0x030840D8` | 90 | `Flappy_DrawClouds` | (x0, x1): white cloud rectangles in that column range |
| `0x03084132` | 116 | `Flappy_DrawBird` | (x, y): yellow body, red beak, white eye with black pupil, wing |
| `0x030841A6` | 118 | `Flappy_DrawExplosions` | Up to 5 spark explosions (crash); tail-called from Flappy_DrawScene |
| `0x0308421C` | 266 | `Flappy_DrawScene` | Sky, clouds, the pipes (gap shrinks with the level, min 38 px), ground, bird, then Flappy_DrawExplosions |
| `0x03084346` | 312 | `Flappy_DrawStatus` | Top bar: score, "Goal" and level |
| `0x0308447E` | 30 | `Flappy_RedrawAll` | Clears the screen, Flappy_DrawStatus, Flappy_DrawScene |
| `0x0308449C` | 408 | `Flappy_Service` | Task 33 (overlay 100, not in the game menu; game identified from its code: tap-to-flap through pipe gaps): entry window +8 service callback |
| `0x03084634` | 314 | `Flappy_Key` | Task 33 (overlay 100, not in the game menu; game identified from its code: tap-to-flap through pipe gaps): entry window +0xc key callback |
| `0x03084792` | 292 | `Flappy_Paint` | Task 33 (overlay 100, not in the game menu; game identified from its code: tap-to-flap through pipe gaps): entry window +0x10 paint callback |

## Section 101: Fruit Catch

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 104 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline, vertical edges inline |
| `0x030816A0` | 62 | `FruitCatch_NewGame` | (level 0..29, else 0): clears the items, basket to the middle, counters |
| `0x030816DE` | 68 | `FruitCatch_Init` | Task 34 (overlay 101, menu record 291): entry window +0x14 init callback |
| `0x03081722` | 20 | `FruitCatch_Deinit` | Task 34 (overlay 101, menu record 291): entry window +0x18 deinit callback |
| `0x03081736` | 108 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x030817A2` | 106 | `FruitCatch_DrawApple` | (x, y): red apple with stem, leaf and highlight |
| `0x0308180C` | 76 | `FruitCatch_DrawBanana` | (x, y): orange crescent (a sky-coloured disc cut out of an orange one); no direct callers found (FruitCatch_DrawItem has it inline) |
| `0x03081858` | 90 | `FruitCatch_DrawWatermelon` | (x, y): green rind, red flesh, black seeds |
| `0x030818B2` | 126 | `FruitCatch_DrawGrapes` | (x, y): bunch of purple discs with a green stem |
| `0x03081930` | 168 | `FruitCatch_DrawStrawberry` ? | (x, y): three red discs with a green top [?: shape] |
| `0x030819F0` | 136 | `FruitCatch_DrawBomb` | (x, y): black bomb with highlight, fuse and spark |
| `0x03081A78` | 142 | `FruitCatch_DrawItem` | (kind, x, y): switch over the item kinds (0-1 apple, 2 banana, 3 watermelon, 4 grapes, 5 strawberry, 6 bomb) |
| `0x03081B0E` | 118 | `FruitCatch_DrawExplosions` | Spark explosions (bomb caught); tail-called from FruitCatch_DrawScene |
| `0x03081B84` | 588 | `FruitCatch_DrawScene` | Sky with clouds, the falling items, the basket, then FruitCatch_DrawExplosions |
| `0x03081DD8` | 300 | `FruitCatch_DrawStatus` | Top bar: score, level, lives |
| `0x03081F16` | 30 | `FruitCatch_RedrawAll` | Clears the screen, status, scene |
| `0x03081F5A` | 180 | `FruitCatch_SpawnItem` | New falling item in a free slot: kind by a percentage draw (bomb chance grows with the level, max 60 %) |
| `0x0308200E` | 320 | `FruitCatch_Service` | Task 34 (overlay 101, menu record 291): entry window +8 service callback |
| `0x03082154` | 340 | `FruitCatch_Key` | Task 34 (overlay 101, menu record 291): entry window +0xc key callback |
| `0x030822DC` | 292 | `FruitCatch_Paint` | Task 34 (overlay 101, menu record 291): entry window +0x10 paint callback |

## Section 102: Car Racing

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color; same code in 4 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 4 game overlays |
| `0x03081624` | 180 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline in g_text_fg_color, all four edges inline |
| `0x030816F8` | 208 | `CarRacing_NewGame` | (level 0..29, else 0): player car to the middle lane, traffic cleared, counters |
| `0x030817C8` | 70 | `CarRacing_Init` | Task 35 (overlay 102, menu record 292): entry window +0x14 init callback |
| `0x0308180E` | 20 | `CarRacing_Deinit` | Task 35 (overlay 102, menu record 292): entry window +0x18 deinit callback |
| `0x03081822` | 298 | `CarRacing_DrawCar` | (x, y, colour, player): car body 18 px wide with windows and wheels (player car: other proportions) |
| `0x0308194C` | 96 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x030819C4` | 118 | `CarRacing_DrawExplosions` | Spark explosions (crash); tail-called from CarRacing_DrawRoad |
| `0x03081A3A` | 334 | `CarRacing_DrawRoad` | Grass, grey road with white edges, scrolling lane marks, traffic and the player car, then CarRacing_DrawExplosions |
| `0x03081B88` | 268 | `CarRacing_DrawStatus` | Top bar: score and level |
| `0x03081C94` | 30 | `CarRacing_RedrawAll` | Clears the screen, status, road |
| `0x03081CB2` | 454 | `CarRacing_Service` | Task 35 (overlay 102, menu record 292): entry window +8 service callback |
| `0x03081E9E` | 498 | `CarRacing_Key` | Task 35 (overlay 102, menu record 292): entry window +0xc key callback |
| `0x03082092` | 292 | `CarRacing_Paint` | Task 35 (overlay 102, menu record 292): entry window +0x10 paint callback |

## Section 103: Gold Catch

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 110 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline, horizontal edges inline |
| `0x030816F0` | 88 | `GoldCatch_HookPos` | (\*x, \*y): claw tip from the swing angle and rope length |
| `0x03081748` | 384 | `GoldCatch_RandomItem` | (slot): kind and size of a buried item by a percentage draw (better items with the level) |
| `0x030818C8` | 108 | `GoldCatch_NewGame` | (level 0..29, else 0): 10 tries, claw centred, items placed |
| `0x03081934` | 68 | `GoldCatch_Init` | Task 36 (overlay 103, menu record 293): entry window +0x14 init callback |
| `0x03081978` | 20 | `GoldCatch_Deinit` | Task 36 (overlay 103, menu record 293): entry window +0x18 deinit callback |
| `0x0308198C` | 110 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x03081A26` | 120 | `Game_FillDiamondClip` ? | Game drawing helper (cx, cy, r, color): filled diamond (\|dx\| + \|dy\| &lt;= r), pixels outside the screen skipped |
| `0x03081A9E` | 104 | `GoldCatch_DrawGold` | (x, y, r): gold nugget with orange and white highlights |
| `0x03081B06` | 568 | `GoldCatch_DrawGem` | (x, y): red faceted gem built row by row |
| `0x03081D3E` | 128 | `GoldCatch_DrawRock` | (x, y): grey rock (r 10) with darker spots |
| `0x03081DBE` | 82 | `GoldCatch_DrawItem` | (kind, x, y): switch: small / large gold, gem, rock, ... |
| `0x03081E1C` | 126 | `GoldCatch_DrawRope` | Dotted rope from the miner to the claw |
| `0x03081E9A` | 88 | `GoldCatch_DrawClaw` | (x, y): the claw, position clamped to the screen |
| `0x03081EF2` | 82 | `GoldCatch_DrawTries` | 10 dots at the top right: red = tries left, grey = used; no direct callers found |
| `0x03081F44` | 118 | `GoldCatch_DrawSparks` | Spark rings at the catch points, spreading with the frame counter |
| `0x03081FBA` | 698 | `GoldCatch_DrawScene` | Sky, sun, ground and soil, the buried items, miner, rope, claw, sparks |
| `0x030822A2` | 298 | `GoldCatch_DrawStatus` | Top bar: score, level |
| `0x030823CC` | 30 | `GoldCatch_RedrawAll` | Clears the screen, status, scene |
| `0x030823EA` | 532 | `GoldCatch_Service` | Task 36 (overlay 103, menu record 293): entry window +8 service callback |
| `0x0308260C` | 332 | `GoldCatch_Key` | Task 36 (overlay 103, menu record 293): entry window +0xc key callback |
| `0x03082786` | 292 | `GoldCatch_Paint` | Task 36 (overlay 103, menu record 293): entry window +0x10 paint callback |

## Section 104: Sky Shooter

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 104 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline, vertical edges drawn inline; same code in 2 game overlays |
| `0x0308168C` | 20 | `SkyShooter_Rand` | LCG step on 0x03023c44, returns the high half |
| `0x03081740` | 140 | `SkyShooter_BossColors` | (boss type, \*c1, \*c2, \*c3): three colours per type (type % 6) |
| `0x030817D2` | 40 | `SkyShooter_BossFireInterval` | (base): boss fire interval, halved when its health is below a third, min 5 |
| `0x030817FA` | 200 | `SkyShooter_SetupLevel` | (level 0..29, else 0): plane to the middle, shots and enemies cleared, boss on every 5th level |
| `0x030818C2` | 48 | `SkyShooter_StartGame` | (level): 3 lives, SkyShooter_SetupLevel, level banner |
| `0x030818F2` | 86 | `SkyShooter_BannerTick` | Counts the level banner down, then starts play |
| `0x03081948` | 134 | `SkyShooter_DrawBanner` | Boxed "Level N" banner in the middle of the screen |
| `0x030819F6` | 60 | `SkyShooter_Init` | Task 37 (overlay 104, menu record 294): entry window +0x14 init callback |
| `0x03081A32` | 20 | `SkyShooter_Deinit` | Task 37 (overlay 104, menu record 294): entry window +0x18 deinit callback |
| `0x03081A46` | 108 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x03081ADC` | 158 | `Game_FillEllipse` ? |  |
| `0x03081B7A` | 90 | `SkyShooter_DrawCloud` | (x, y): white cloud from a bar and two ellipses |
| `0x03081BD4` | 268 | `SkyShooter_DrawPlane` | The player's plane (blue) at the bottom; blinks while invulnerable |
| `0x03081CE0` | 130 | `SkyShooter_DrawEnemyRed` | (x, y): small red enemy plane |
| `0x03081D62` | 130 | `SkyShooter_DrawEnemyPurple` | (x, y): medium purple enemy plane |
| `0x03081DF8` | 168 | `SkyShooter_DrawEnemyBrown` | (x, y): large brown enemy plane |
| `0x03081EC2` | 122 | `SkyShooter_DrawShots` | Player shots (yellow) and enemy shots |
| `0x03081F3C` | 92 | `SkyShooter_DrawHeart` | (x, y, colour): heart from two discs and a narrowing triangle |
| `0x03081F98` | 156 | `SkyShooter_DrawPowerUpBox` | (x, y): black 15 px box with a white frame (power-up background) |
| `0x03082034` | 210 | `SkyShooter_DrawLives` | Heart (red, grey at 0) and the life count at the top right |
| `0x03082106` | 118 | `SkyShooter_DrawExplosions` | Spark explosions spreading with their frame counters |
| `0x0308217C` | 1534 | `SkyShooter_DrawBoss` | Boss body from ellipses, discs and rectangles by type; flashes when hit |
| `0x0308279C` | 162 | `SkyShooter_DrawBossHealth` | Boss health bar at (0x3c, 0x1f)-(0xec, 0x24); tail-called from SkyShooter_RedrawAll |
| `0x0308283E` | 160 | `SkyShooter_DrawPowerUps` | The falling power-up boxes with their icons |
| `0x030828DE` | 480 | `SkyShooter_DrawScene` | Sky, three clouds, enemies, boss, shots, power-ups, plane, explosions |
| `0x03082ABE` | 244 | `SkyShooter_DrawStatus` | Top bar: score, level, lives |
| `0x03082BD2` | 30 | `SkyShooter_RedrawAll` | Clears the screen, status, scene, then SkyShooter_DrawBossHealth |
| `0x03082BF0` | 250 | `SkyShooter_SpawnEnemy` | New enemy plane in a free of the 10 slots: kind, position, speed by level |
| `0x03082CEA` | 38 | `SkyShooter_AddPlayerShot` | (x): new player shot in a free of the 8 slots at y 0xbc |
| `0x03082D10` | 112 | `SkyShooter_SpawnPowerUp` | New power-up in a free of the 3 slots, kind by a percentage draw |
| `0x03082D80` | 182 | `SkyShooter_UpdatePowerUps` | Every 250 ticks a 5 % chance of a power-up; moves them, pickup by the plane |
| `0x03082E36` | 194 | `SkyShooter_Fire` | Single or double shot by power level (with SkyShooter_AddPlayerShot) |
| `0x03082EF8` | 58 | `SkyShooter_PlaneHit` | Plane explosion, 60 invulnerable frames, power reset, one life less; 1 = game over |
| `0x03082F32` | 56 | `SkyShooter_AddEnemyShot` | (x, y, dx): first free of the 14 enemy shot slots |
| `0x03082F6A` | 472 | `SkyShooter_BossFire` | Boss fire pattern by type (fans aimed at the plane) |
| `0x03083196` | 1774 | `SkyShooter_Service` | Task 37 (overlay 104, menu record 294): entry window +8 service callback |
| `0x030838AC` | 360 | `SkyShooter_Key` | Task 37 (overlay 104, menu record 294): entry window +0xc key callback |
| `0x03083A16` | 310 | `SkyShooter_Paint` | Task 37 (overlay 104, menu record 294): entry window +0x10 paint callback |

## Section 105: Bubble Pop

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 4 | `BubblePop_Return8` ? | Returns 8 (a constant accessor, purpose unclear) [?] |
| `0x030815C8` | 22 | `BubblePop_Rand` | LCG step on 0x03023c88, returns 15 bits |
| `0x030815DE` | 24 | `BubblePop_CellX` | (row, col): x = 16 + 24 \* col, + 12 on odd rows |
| `0x030815F6` | 10 | `BubblePop_CellY` | (row): y = 0x2d + 20 \* row |
| `0x03081600` | 236 | `BubblePop_NewGame` | (level 0..29, else 0): rows of random bubbles by level, launcher centred, aim straight up, colours |
| `0x030816EC` | 56 | `BubblePop_Init` | Task 38 (overlay 105, menu record 295): entry window +0x14 init callback |
| `0x03081724` | 20 | `BubblePop_Deinit` | Task 38 (overlay 105, menu record 295): entry window +0x18 deinit callback |
| `0x03081738` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x03081744` | 64 | `Game_DrawHLineClip` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, clipped to the screen |
| `0x03081784` | 62 | `Game_DrawVLineClip` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color, clipped to the screen |
| `0x030817C2` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 clipped vertical lines; same code in 2 game overlays |
| `0x030817F2` | 76 | `Game_FillRectClip` ? | Game drawing helper (x0, y0, x1, y1, color): corners ordered, clipped to the screen, then Gui_FillRect |
| `0x0308183E` | 98 | `Game_FillCircleClip` ? | Game drawing helper (cx, cy, r, color): filled disc, rows outside the screen skipped |
| `0x030818A0` | 56 | `BubblePop_DrawBubble` | (x, y, colour index): bubble (r 11) with a white highlight |
| `0x030818D8` | 306 | `BubblePop_DrawStatus` | Top bar: score, level, bubbles left |
| `0x03081A32` | 194 | `BubblePop_DrawGrid` | Play area background and every bubble of the grid |
| `0x03081AF4` | 52 | `BubblePop_EraseRect` | (x, y, w, h): fills the rectangle with the background colour, limited to the play area |
| `0x03081B2E` | 370 | `BubblePop_DrawAimLine` | The dotted aiming line (precomputed points) |
| `0x03081CA0` | 388 | `BubblePop_MarkGroup` | (row, col, colour): marks the connected same-colour group (explicit stack); returns its size |
| `0x03081E24` | 86 | `BubblePop_RemoveMarked` | (colour): removes every bubble marked with that colour |
| `0x03081E98` | 386 | `BubblePop_DropFloating` | Marks everything still connected to the top row, removes the rest (scores the drops) |
| `0x0308201A` | 318 | `BubblePop_Attach` | Snaps the ball to the nearest free cell, BubblePop_MarkGroup: 3+ -> remove and drop floating, else keep; win / lose checks |
| `0x03082158` | 172 | `BubblePop_Shoot` | Launches the ball from the launcher along the aim direction, next colour becomes current |
| `0x03082204` | 214 | `BubblePop_StepBall` | Moves the ball, bounces off the side walls, touching a bubble or the top -> BubblePop_Attach |
| `0x030822FC` | 114 | `BubblePop_Service` | Task 38 (overlay 105, menu record 295): entry window +8 service callback |
| `0x0308236E` | 296 | `BubblePop_Key` | Task 38 (overlay 105, menu record 295): entry window +0xc key callback |
| `0x03082496` | 124 | `BubblePop_DrawSparks` | Spark rings of popped groups, spreading with the frame counter 0x03023c71 |
| `0x03082512` | 444 | `BubblePop_Paint` | Task 38 (overlay 105, menu record 295): entry window +0x10 paint callback |

## Section 106: Frog Crossing

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 110 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, Gui_SetPixel for every x^2+y^2 &lt;= r^2 on screen; same code in 2 game overlays |
| `0x03081632` | 58 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline as four 1-pixel Gui_FillRect |
| `0x030816AC` | 54 | `FrogCrossing_FrogDies` | (x, y): splash / crash for 10 frames, one life less; lives left -> frog back to the start (row 11, x 0xa2), else game over (msg 0x18b) |
| `0x030816E2` | 568 | `FrogCrossing_NewGame` | (level 0..29, else 0): 3 lives, empty homes, lanes with objects and speeds by level |
| `0x0308191A` | 70 | `FrogCrossing_Init` | Task 39 (overlay 106, menu record 297): entry window +0x14 init callback |
| `0x03081960` | 20 | `FrogCrossing_Deinit` | Task 39 (overlay 106, menu record 297): entry window +0x18 deinit callback |
| `0x03081974` | 200 | `FrogCrossing_DrawFrog` | (x, y, at home): the frog (green, olive when home) |
| `0x03081A3C` | 94 | `FrogCrossing_FillRectClipped` | Filled rectangle, clipped in x to the bounds given in its 5th / 6th arguments |
| `0x03081A9A` | 232 | `FrogCrossing_DrawObject` | (x, y, colour, kind): car, truck or log, clipped at the screen edges |
| `0x03081B82` | 104 | `FrogCrossing_FillRowClip` | (x, y, w): horizontal bar clipped to the screen; no direct callers found |
| `0x03081BEA` | 230 | `FrogCrossing_DrawHomes` | Top strip with the 5 home bays, frogs in the filled ones |
| `0x03081CD0` | 168 | `FrogCrossing_DrawBackground` | Grass, blue river, grey road with white lane marks |
| `0x03081D78` | 180 | `FrogCrossing_DrawLogs` ? | Draws the river logs, moving with the lane offsets |
| `0x03081E2C` | 84 | `FrogCrossing_DrawObjects` | Every moving object; no direct callers found (FrogCrossing_DrawScene has it inline) |
| `0x03081E80` | 306 | `FrogCrossing_RedrawLane` | (lane): the lane's background, then the objects in it |
| `0x03081FB2` | 126 | `FrogCrossing_DrawEffects` | Splash / crash effect and its sparks; tail-called from FrogCrossing_DrawScene |
| `0x03082050` | 222 | `FrogCrossing_DrawScene` | Background, homes, river logs, objects, separators, the frog, then FrogCrossing_DrawEffects |
| `0x0308212E` | 150 | `FrogCrossing_DrawLifeIcon` | (x, y, filled): small frog icon in the status bar |
| `0x030821C4` | 318 | `FrogCrossing_DrawStatus` | Top bar: score, level, lives |
| `0x03082302` | 30 | `FrogCrossing_RedrawAll` | Clears the screen, status, scene |
| `0x03082320` | 70 | `FrogCrossing_IsOnLog` | 1 if the frog stands on one of the lane's two logs |
| `0x03082366` | 22 | `FrogCrossing_KillFrog` | FrogCrossing_FrogDies at the frog's position |
| `0x0308237C` | 202 | `FrogCrossing_ReachTop` | Frog in the top row: fills the home bay under it (or dies on the bank); all 5 -> level clear |
| `0x03082468` | 436 | `FrogCrossing_Update` | Service step: moves the objects, carries the frog on logs, drowning / collisions -> FrogCrossing_FrogDies |
| `0x0308261C` | 86 | `FrogCrossing_Service` | Task 39 (overlay 106, menu record 297): entry window +8 service callback |
| `0x03082672` | 388 | `FrogCrossing_Key` | Task 39 (overlay 106, menu record 297): entry window +0xc key callback |
| `0x030827F8` | 304 | `FrogCrossing_Paint` | Task 39 (overlay 106, menu record 297): entry window +0x10 paint callback |

## Section 107: Block Puzzle Plus

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 20 | `BlockPuzzlePlus_Rand` | LCG step on 0x03023c7c, returns the high half |
| `0x030815D8` | 48 | `BlockPuzzlePlus_LightenColour` | (RGB565): adds (16, 32, 16) to the channels, capped |
| `0x03081608` | 10 | `BlockPuzzlePlus_DarkenColour` | (RGB565): halves every channel |
| `0x03081612` | 58 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline as four 1-pixel Gui_FillRect; same code in 2 game overlays |
| `0x0308164C` | 332 | `BlockPuzzlePlus_DrawCell` | (x, y, colour, ?): 9 px block with a lighter top-left and darker bottom-right edge |
| `0x03081798` | 86 | `BlockPuzzlePlus_PieceCells` | (piece, rotation, dx[4], dy[4]): the 4 cell offsets of a piece |
| `0x030817EE` | 88 | `BlockPuzzlePlus_Fits` | (piece, rotation, column, row): 1 if every cell is inside the well and empty |
| `0x03081846` | 100 | `BlockPuzzlePlus_NextFromBag` | Next piece from the 7-bag; a used-up bag is refilled and shuffled |
| `0x030818AA` | 30 | `BlockPuzzlePlus_DropInterval` | (level): fall interval 50 - level \* 0.78, min 5 ticks |
| `0x030818C8` | 58 | `BlockPuzzlePlus_Spawn` | Next -> current at column 4, row 0, new next from the bag; no room -> game over |
| `0x03081902` | 206 | `BlockPuzzlePlus_RemoveRows` | Removes the listed full rows, moving the rows above down |
| `0x030819EE` | 206 | `BlockPuzzlePlus_Lock` | Writes the piece into the well, collects full rows, scores |
| `0x03081ABC` | 52 | `BlockPuzzlePlus_StepDown` | One row down if it fits (no piece -> nothing) |
| `0x03081AF0` | 62 | `BlockPuzzlePlus_HardDrop` | Drops the piece as far as it fits, then locks it |
| `0x03081B2E` | 122 | `BlockPuzzlePlus_NewGame` | Empties the well, new bag, BlockPuzzlePlus_Spawn |
| `0x03081BA8` | 40 | `BlockPuzzlePlus_Init` | Task 40 (overlay 107, menu record 298): entry window +0x14 init callback |
| `0x03081BD0` | 20 | `BlockPuzzlePlus_Deinit` | Task 40 (overlay 107, menu record 298): entry window +0x18 deinit callback |
| `0x03081BE4` | 208 | `BlockPuzzlePlus_DrawStatus` | Top bar: score, lines, level |
| `0x03081CB4` | 42 | `BlockPuzzlePlus_DrawWellFrame` | Grey frame and black well; no direct callers found |
| `0x03081CDE` | 344 | `BlockPuzzlePlus_DrawWell` | Grid lines, every cell and the falling piece |
| `0x03081E52` | 256 | `BlockPuzzlePlus_DrawNext` | "next" box with the next piece |
| `0x03081F52` | 68 | `BlockPuzzlePlus_RedrawAll` | Clears the screen, status, well frame, well, next box |
| `0x03081F96` | 52 | `BlockPuzzlePlus_Redraw` | Status, well frame, well, next box without clearing |
| `0x03081FCA` | 230 | `BlockPuzzlePlus_DrawMessage` | (text, colour): centred message box (pause / game over) |
| `0x030820B0` | 116 | `BlockPuzzlePlus_DrawSparks` | Line-clear sparks: rings at radius 7 / 14 / 21 |
| `0x03082124` | 128 | `BlockPuzzlePlus_Service` | Task 40 (overlay 107, menu record 298): entry window +8 service callback |
| `0x030821A4` | 466 | `BlockPuzzlePlus_Key` | Task 40 (overlay 107, menu record 298): entry window +0xc key callback |
| `0x030823AC` | 154 | `BlockPuzzlePlus_Paint` | Task 40 (overlay 107, menu record 298): entry window +0x10 paint callback |

## Section 108: Space Battle

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x030815FA` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03081624` | 104 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline, vertical edges drawn inline; same code in 2 game overlays |
| `0x0308168C` | 20 | `SpaceBattle_Rand` | LCG step on 0x03023c14, returns the high half |
| `0x030816A0` | 56 | `SpaceBattle_BoxesOverlap` | (x1, y1, w1, h1, x2, y2, w2, h2): 1 if the two centred boxes overlap (hit test) |
| `0x030816D8` | 20 | `SpaceBattle_WaveSize` | Level \* 0.2 + 1, max 4 |
| `0x030816EC` | 22 | `SpaceBattle_SpawnInterval` | 60 - 2 \* level, min 20 |
| `0x03081702` | 18 | `SpaceBattle_FireInterval` | 45 - level, min 20 |
| `0x03081714` | 6 | `SpaceBattle_Times2Plus80` | (n): 2n + 80 |
| `0x0308171A` | 20 | `SpaceBattle_Mod5` | (n): n % 5 |
| `0x0308172E` | 14 | `SpaceBattle_Tier` | (level): level / 5, max 5 |
| `0x0308173C` | 20 | `SpaceBattle_Mod6` | (n): n % 6 |
| `0x03081750` | 10 | `SpaceBattle_Div6Plus3` | (n): n / 6 + 3 |
| `0x0308175A` | 40 | `SpaceBattle_BossFireInterval` | (base): boss fire interval, halved below a third of its health, min 5 |
| `0x03081782` | 20 | `SpaceBattle_LevelSpeed` | (level): (4 + level / 2) \* 5, max 45 |
| `0x03081796` | 78 | `SpaceBattle_RandomEnemyKind` | Enemy kind by a percentage draw that changes with the level |
| `0x030817E4` | 18 | `SpaceBattle_EnemyHitPoints` | (kind): 1 -> 2, 2 -> 4, else 1 |
| `0x030817F6` | 296 | `SpaceBattle_SetupLevel` | (level 0..29, else 0): clears shots, enemies and power-ups, boss on every 5th level |
| `0x0308191E` | 122 | `SpaceBattle_ScrollStars` | Moves the background stars left (2 speeds), wrapping at the edge |
| `0x03081998` | 134 | `SpaceBattle_DrawBanner` | Boxed "STAGE N" banner in the middle of the screen |
| `0x03081A52` | 192 | `SpaceBattle_TransitionStep` | Level transition phases (ship flies in, banner, ship flies out) by a countdown |
| `0x03081B18` | 48 | `SpaceBattle_StartGame` | 3 lives, power 0, SpaceBattle_SetupLevel, ship off-screen left, banner state |
| `0x03081B48` | 54 | `SpaceBattle_Init` | Task 41 (overlay 108, menu record 299): entry window +0x14 init callback |
| `0x03081B7E` | 20 | `SpaceBattle_Deinit` | Task 41 (overlay 108, menu record 299): entry window +0x18 deinit callback |
| `0x03081B92` | 102 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc, sets g_text_fg_color |
| `0x03081BF8` | 92 | `SpaceBattle_DrawHeart` | (x, y, colour): heart from two discs and a narrowing triangle |
| `0x03081C54` | 156 | `SpaceBattle_DrawPowerUpBox` | (x, y): black 15 px box with a white frame |
| `0x03081CF0` | 160 | `SpaceBattle_DrawPowerUps` | The power-up boxes with their icons |
| `0x03081D90` | 80 | `SpaceBattle_DrawStars` | Background stars (two shades); no direct callers found (SpaceBattle_DrawScene has it inline) |
| `0x03081E00` | 400 | `SpaceBattle_DrawShip` | The player's ship at its position; blinks while invulnerable |
| `0x03081F90` | 584 | `SpaceBattle_DrawEnemy` | (x, y, kind): enemy ship by kind, skipped off screen |
| `0x030821D8` | 142 | `SpaceBattle_BossColors` | (boss type, \*c1, \*c2, \*c3): three colours per type (type % 6) |
| `0x0308227A` | 2064 | `SpaceBattle_DrawBoss` | Boss ship by type from ellipses, discs and rectangles; flashes when hit |
| `0x03082A9A` | 136 | `SpaceBattle_DrawBossHealth` | Boss health bar at (0x3c, 0x1a)-(0xec, 0x1f) |
| `0x03082B22` | 112 | `SpaceBattle_DrawShots` | The player's shots |
| `0x03082B92` | 66 | `SpaceBattle_DrawEnemyShots` | Enemy shots as small red discs; no direct callers found |
| `0x03082BD4` | 238 | `SpaceBattle_DrawHitFlash` ? | Flash at the last hit position while its timer runs [?] |
| `0x03082CC2` | 74 | `SpaceBattle_DrawShipBlast` ? | Blast at the ship position while its timer runs [?]; no direct callers found |
| `0x03082D0C` | 78 | `SpaceBattle_DrawRedBand` | Red gradient band under the status bar; no direct callers found |
| `0x03082D5A` | 368 | `SpaceBattle_DrawScene` | Black space, stars, power-ups, enemies, boss, shots, ship, effects, boss health |
| `0x03082EE2` | 488 | `SpaceBattle_DrawStatus` | Top bar: score, stage, lives (hearts) |
| `0x030830CA` | 30 | `SpaceBattle_RedrawAll` |  |
| `0x030830E8` | 12 | `SpaceBattle_AddScore` | (points): adds to the score 0x03023c02, returns 0 |
| `0x030830F4` | 50 | `SpaceBattle_ShipHit` | One life less and 80 invulnerable frames (or game over), power reset |
| `0x03083126` | 46 | `SpaceBattle_AddPlayerShot` | (y): new shot in a free slot at the ship's nose |
| `0x03083154` | 94 | `SpaceBattle_Fire` | One or two shots by power level |
| `0x030831B2` | 112 | `SpaceBattle_SpawnPowerUp` | New power-up in a free of the 3 slots, kind by a percentage draw |
| `0x03083222` | 202 | `SpaceBattle_UpdatePowerUps` | Moves the power-ups, pickup by the ship, spawn timer; tail-called from SpaceBattle_Update |
| `0x03083320` | 144 | `SpaceBattle_SpawnEnemy` | New enemy in a free of the 8 slots: kind, position, speed by level |
| `0x030833B0` | 56 | `SpaceBattle_AddEnemyShot` | (x, y): enemy shot flying straight left |
| `0x030833E8` | 56 | `SpaceBattle_AddEnemyShotDy` | (x, y, dy): enemy shot with a vertical component |
| `0x03083420` | 2258 | `SpaceBattle_Update` | Service step: timers, stars, enemies and boss (movement, fire), shots, collisions, waves, then SpaceBattle_UpdatePowerUps |
| `0x03083D50` | 74 | `SpaceBattle_Service` | Task 41 (overlay 108, menu record 299): entry window +8 service callback |
| `0x03083D9A` | 484 | `SpaceBattle_Key` | Task 41 (overlay 108, menu record 299): entry window +0xc key callback |
| `0x03083F82` | 338 | `SpaceBattle_Paint` | Task 41 (overlay 108, menu record 299): entry window +0x10 paint callback |

## Section 109: Chinese Chess

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 12 | `Game_PutPixel` ? | Game drawing helper (x, y): one pixel in g_text_fg_color (tail call to Gui_SetPixel) |
| `0x030815D0` | 42 | `Game_DrawHLine2` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color; same code in 4 game overlays (second copy in this overlay: it holds two games) |
| `0x030815FA` | 42 | `Game_DrawVLine2` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 4 game overlays (second copy in this overlay: it holds two games) |
| `0x03081624` | 180 | `Game_DrawRectOutline2` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline, edges inline (second copy in this overlay) |
| `0x03081726` | 76 | `MoleHunt_RandomKind` | (level - 4 ..): critter kind by a percentage draw (special kinds from level 4 on) |
| `0x03081772` | 128 | `MoleHunt_PopUp` | (level): a random hole other than the last one, kind by MoleHunt_RandomKind, rise timer |
| `0x030817F2` | 24 | `MoleHunt_HideCritter` | No critter up (0xff), next pop-up delay 24 - level (min 8) |
| `0x0308180A` | 92 | `MoleHunt_SetupLevel` | (level 0..29, else 0): seeds the LCG from the level, target score, 3 lives |
| `0x03081866` | 22 | `MoleHunt_StartLevel` | MoleHunt_SetupLevel, then the level banner for 25 frames |
| `0x0308187C` | 58 | `MoleHunt_Init` | Task 42 (overlay 109, menu record 301): entry window +0x14 init callback |
| `0x030818B6` | 20 | `MoleHunt_Deinit` | Task 42 (overlay 109, menu record 301): entry window +0x18 deinit callback |
| `0x030818CA` | 90 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc |
| `0x03081924` | 134 | `MoleHunt_DrawHole` | (x, y): earth mound (r 21), dark ring and black hole |
| `0x030819C8` | 74 | `MoleHunt_DrawCursor` | (x, y): the cursor, 8 small yellow squares around the hole; no direct callers |
| `0x03081A12` | 404 | `MoleHunt_DrawHammer` | (x, y, stage 1..4): the hammer at its swing stage |
| `0x03081BA6` | 336 | `MoleHunt_DrawMole` ? | (x, y, kind): the mole; gold colours for kind 2, grey otherwise |
| `0x03081CF6` | 124 | `MoleHunt_DrawBomb` | (x, y): dark bomb with highlight and fuse |
| `0x03081D72` | 78 | `MoleHunt_DrawSparkle` | (x, y): yellow cross with a white centre |
| `0x03081DCC` | 66 | `MoleHunt_DrawCross` | (x, y): white X (miss mark); no direct callers found |
| `0x03081E0E` | 106 | `MoleHunt_DrawBurst` | (x, y): red / yellow rays at the burst radius 0x03023d05 |
| `0x03081E78` | 156 | `MoleHunt_DrawLifeIcon` | (x, y, filled): life icon (red / grey) in the status bar |
| `0x03081F14` | 118 | `MoleHunt_DrawFireworks` | Fireworks when the target score is reached; tail-called from MoleHunt_DrawScene |
| `0x03081F8A` | 564 | `MoleHunt_DrawScene` | Grass with tufts, the 12 holes, the mole or a bomb, effects, the cursor, the hammer while it swings, then MoleHunt_DrawFireworks |
| `0x030821D6` | 318 | `MoleHunt_DrawStatus` | Top bar: score / target, level, lives |
| `0x03082314` | 30 | `MoleHunt_RedrawAll` | Clears the screen, status, scene |
| `0x03082332` | 72 | `MoleHunt_AddScore` | (points): adds to the score; target reached -> level clear (next level after 30 frames) |
| `0x0308237A` | 426 | `MoleHunt_Service` | Task 42 (overlay 109, menu record 301): entry window +8 service callback |
| `0x03082524` | 312 | `MoleHunt_Key` | Task 42 (overlay 109, menu record 301): entry window +0xc key callback |
| `0x0308267A` | 398 | `MoleHunt_Paint` | Task 42 (overlay 109, menu record 301): entry window +0x10 paint callback |
| `0x03082834` | 42 | `Game_DrawHLine` ? | Game drawing helper (x0, y, x1): horizontal line in g_text_fg_color, Gui_SetDrawWindow + one Gui_WritePixel per pixel; same code in 18 game overlays |
| `0x0308285E` | 42 | `Game_DrawVLine` ? | Game drawing helper (x, y0, y1): vertical line in g_text_fg_color; same code in 18 game overlays |
| `0x03082888` | 48 | `Game_DrawRectOutline` ? | Game drawing helper (x0, y0, x1, y1): rectangle outline = 2 Game_DrawHLine + 2 Game_DrawVLine; same code in 3 game overlays |
| `0x030828CC` | 132 | `ChineseChess_FillDisc` | (cx, cy, r): filled disc in g_text_fg_color as spans (piece body) |
| `0x03082950` | 84 | `ChineseChess_DrawLine` | (x0, y0, x1, y1): straight line (Bresenham), used for the palace diagonals |
| `0x030829A4` | 14 | `ChineseChess_ColX` | (col): x = 23 \* col + 0x38 |
| `0x030829C0` | 28 | `ChineseChess_InPalace` | (col, row, side): 1 inside the side's palace (columns 3-5; rows 7-9 for side 1, else 0-2) |
| `0x030829DC` | 38 | `ChineseChess_PieceValue` | (type): material value (king 10000, chariot 90, cannon / horse 45 / 40, advisor / elephant 20, soldier 10) |
| `0x03082A0A` | 50 | `ChineseChess_DoMove` | (packed move): moves the piece on the board, returns the captured piece |
| `0x03082A3C` | 42 | `ChineseChess_UndoMove` | (packed move, captured): takes a move back |
| `0x03082A66` | 996 | `ChineseChess_GenMoves` | (side, moves[]): pseudo-legal moves of every piece of the side by xiangqi rules (palace, river, horse leg, elephant eye, cannon screen); returns the count |
| `0x03082E6C` | 478 | `ChineseChess_KingInDanger` | (board): finds both kings: facing each other on an open file, or the king attacked |
| `0x0308304A` | 154 | `ChineseChess_LegalMoves` | (side, moves[]): ChineseChess_GenMoves without the moves that leave the own king in danger |
| `0x030830E4` | 98 | `ChineseChess_IsLegalMove` | (r1, c1, r2, c2): 1 if moving the piece there is among its legal moves |
| `0x03083160` | 170 | `ChineseChess_Evaluate` | Material plus position bonus over the whole board (positive = good for the player) |
| `0x0308321A` | 238 | `ChineseChess_SortMoves` | (moves[], n): captures first, by the captured piece's value (better alpha-beta cut-offs) |
| `0x03083318` | 268 | `ChineseChess_Search` | (side, depth, alpha, beta): recursive alpha-beta search over ChineseChess_LegalMoves with DoMove / UndoMove; stops evaluating after 20000 nodes |
| `0x03083424` | 198 | `ChineseChess_NewGame` | (level): the standard opening position (back rank 5 4 3 2 1 2 3 4 5, cannons, soldiers), player to move |
| `0x030834EA` | 28 | `ChineseChess_StartGame` | ChineseChess_NewGame, then the round banner for 25 frames |
| `0x03083506` | 40 | `ChineseChess_RestartRound` | ChineseChess_NewGame at the current level, round banner, full redraw |
| `0x0308352E` | 48 | `ChineseChess_NextLevel` | After a won round: next level (or all levels done -> msg 0x18b), banner |
| `0x03083578` | 226 | `ChineseChess_MakeMove` | (r1, c1, r2, c2): plays a move, records it, detects a captured king (round over) |
| `0x0308365A` | 392 | `ChineseChess_AiMove` | The AI's move: ChineseChess_Search depth 2 below level 10, else 3; no legal move -> player wins |
| `0x030837E2` | 76 | `ChineseChess_BannerTick` | Counts the round banner down, then starts play |
| `0x0308382E` | 172 | `ChineseChess_DrawPiece` | (row, col): one piece: disc with ring and its character, red or black side |
| `0x030838DA` | 340 | `ChineseChess_DrawBoard` | Wooden board 0xee73, 9 x 10 grid with the river gap and palace diagonals |
| `0x03083A4E` | 188 | `ChineseChess_DrawPieces` | Every piece on the board |
| `0x03083B0A` | 500 | `ChineseChess_DrawMarks` | Cursor corners, selected piece, last move markers |
| `0x03083D00` | 118 | `ChineseChess_DrawSparks` | Round-win sparks spreading with the frame counter 0x03023d33 |
| `0x03083D76` | 160 | `ChineseChess_DrawBanner` | Boxed "ROUND N" banner in the middle of the screen |
| `0x03083E40` | 46 | `ChineseChess_RedrawAll` |  |
| `0x03083E6E` | 110 | `ChineseChess_Service` | Task 43 (overlay 109, menu record 300): entry window +8 service callback |
| `0x03083EDC` | 598 | `ChineseChess_Key` | Task 43 (overlay 109, menu record 300): entry window +0xc key callback |
| `0x03084132` | 238 | `ChineseChess_Paint` | Task 43 (overlay 109, menu record 300): entry window +0x10 paint callback |
| `0x03084240` | 46 | `ChineseChess_Init` | Task 43 (overlay 109, menu record 300): entry window +0x14 init callback |
| `0x0308426E` | 20 | `ChineseChess_Deinit` | Task 43 (overlay 109, menu record 300): entry window +0x18 deinit callback |

## Section 110: Maze Chase

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 20 | `MazeChase_Rand` | LCG step on 0x03023cd0, returns the high half |
| `0x030815D8` | 18 | `Game_PutPixelClip` ? | Game drawing helper (x, y, color): one pixel, nothing when off screen |
| `0x030815EA` | 78 | `Game_DrawHLineClip` ? | Game drawing helper (x0, x1, y, color): horizontal line clipped to the 296x240 screen (x 0..0x127, y &lt;= 0xef); same code in 2 game overlays |
| `0x03081638` | 70 | `Game_DrawVLineClip` ? | Game drawing helper (x, y0, y1, color): vertical line clipped to the 296x240 screen; same code in 2 game overlays |
| `0x0308167E` | 76 | `Game_FillRectClip` ? | Game drawing helper (x0, y0, x1, y1, color): corners ordered, clipped to the screen, then Gui_FillRect; same code in 2 game overlays |
| `0x030816CA` | 62 | `Game_DrawRectOutlineClip` ? | Game drawing helper (x0, y0, x1, y1, color): rectangle outline from the clipped line helpers |
| `0x03081708` | 102 | `Game_FillCircle` ? | Game drawing helper (cx, cy, r, color): filled disc |
| `0x0308176E` | 12 | `Game_DrawTextColour` ? | Game drawing helper (x, y, text, color): sets g_text_fg_color, then Text_DrawAt |
| `0x0308177A` | 34 | `MazeChase_CellOpen` | (row, col): 1 if inside the maze and not a wall |
| `0x0308179C` | 106 | `MazeChase_ResetActors` | Player back to its start cell and direction, chasers to theirs |
| `0x03081858` | 214 | `MazeChase_SetupLevel` | (level 0..29, else 0): maze, dots and pellets, MazeChase_ResetActors, counters |
| `0x0308192E` | 34 | `MazeChase_StartLevel` | (level): MazeChase_SetupLevel, then the stage banner for 30 frames |
| `0x03081950` | 104 | `MazeChase_EatAt` | (row, col): eats what lies there: dot +10, power pellet +50 and the power timer (160 - 4 \* level, min 60); tail-called from MazeChase_MovePlayer |
| `0x030819D8` | 210 | `MazeChase_SetDirection` | (direction 0..3): queues a turn |
| `0x03081AAA` | 148 | `MazeChase_MovePlayer` | Advances the player's step; at a cell takes the queued turn if open, then MazeChase_EatAt |
| `0x03081B3E` | 158 | `MazeChase_ChaserChooseDir` | (chaser): next direction at a junction: a random open direction other than straight back (straight back only at a dead end) |
| `0x03081BDC` | 176 | `MazeChase_MoveChaser` | (chaser): advances its step, picks a new direction at each cell |
| `0x03081C8C` | 96 | `MazeChase_ResetChaser` | (chaser): back to its start cell and state |
| `0x03081CEC` | 48 | `MazeChase_PlayerCaught` | One life less and a 20-frame pause, or game over (state 8, msg 0x18b) |
| `0x03081D1C` | 356 | `MazeChase_CheckCollisions` | Player against every chaser: power mode -> chaser eaten (score), else MazeChase_PlayerCaught |
| `0x03081EAA` | 330 | `MazeChase_DrawCell` |  |
| `0x03081FF4` | 48 | `MazeChase_DrawMaze` | Clears the play area, then every cell |
| `0x03082024` | 304 | `MazeChase_DrawPlayer` | (x, y, direction, mouth): yellow disc (r 6) with the mouth wedge toward the direction; tail-called from MazeChase_DrawActors |
| `0x03082154` | 264 | `MazeChase_DrawChaser` | (x, y, chaser): body in the chaser's colour (blue 0x0210 in power mode) with eyes |
| `0x03082274` | 72 | `MazeChase_DrawLifeIcon` | (x, y, filled): small player icon in the status bar (yellow / grey) |
| `0x030822BC` | 536 | `MazeChase_DrawStatus` | Top bar: score, stage, lives |
| `0x030824D4` | 60 | `MazeChase_RedrawAround` | (row, col, direction): the cell and its neighbours along the direction (erases a moving actor's trail) |
| `0x03082510` | 418 | `MazeChase_DrawActors` | Status, trails, chasers, then MazeChase_DrawPlayer |
| `0x030826B2` | 120 | `MazeChase_DrawBanner` | Boxed "STAGE N" banner in the middle of the screen |
| `0x0308275A` | 90 | `MazeChase_BannerTick` | Counts the stage banner down, then starts play |
| `0x030827B4` | 240 | `MazeChase_Service` | Task 45 (overlay 110, not in the game menu; game identified from its code: dot-eating maze chase): entry window +8 service callback |
| `0x030828A4` | 298 | `MazeChase_Key` | Task 45 (overlay 110, not in the game menu; game identified from its code: dot-eating maze chase): entry window +0xc key callback |
| `0x030829CE` | 288 | `MazeChase_Paint` | Task 45 (overlay 110, not in the game menu; game identified from its code: dot-eating maze chase): entry window +0x10 paint callback |
| `0x03082B18` | 94 | `MazeChase_Init` | Task 45 (overlay 110, not in the game menu; game identified from its code: dot-eating maze chase): entry window +0x14 init callback |
| `0x03082B76` | 20 | `MazeChase_Deinit` | Task 45 (overlay 110, not in the game menu; game identified from its code: dot-eating maze chase): entry window +0x18 deinit callback |

## Section 111: Dig Runner

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815D8` | 18 | `Game_PutPixelClip` ? | Game drawing helper (x, y, color): one pixel, nothing when off screen |
| `0x030815EA` | 78 | `Game_DrawHLineClip` ? | Game drawing helper (x0, x1, y, color): horizontal line clipped to the 296x240 screen (x 0..0x127, y &lt;= 0xef); same code in 2 game overlays |
| `0x03081638` | 70 | `Game_DrawVLineClip` ? | Game drawing helper (x, y0, y1, color): vertical line clipped to the 296x240 screen; same code in 2 game overlays |
| `0x0308167E` | 76 | `Game_FillRectClip` ? | Game drawing helper (x0, y0, x1, y1, color): corners ordered, clipped to the screen, then Gui_FillRect; same code in 2 game overlays |
| `0x030816CA` | 62 | `Game_DrawRectOutlineClip` ? | Game drawing helper (x0, y0, x1, y1, color): rectangle outline from the clipped line helpers |
| `0x03081708` | 12 | `Game_DrawTextColour` ? | Game drawing helper (x, y, text, color): sets g_text_fg_color, then Text_DrawAt |
| `0x03081714` | 146 | `DigRunner_DrawHeart` | Draws a heart (lives) |
| `0x030817A6` | 134 | `Game_Plot8CirclePoints` ? | Game drawing helper (cx, cy, r, color): 8 points on a circle (4 on the axes, 4 diagonal); not an outline |
| `0x0308182C` | 30 | `DigRunner_CellAt` | (row, col): the cell kind, 2 (stone) outside the level |
| `0x0308184A` | 52 | `DigRunner_ChaserAt` | (row, col): 1 if one of the 3 chasers is in that cell |
| `0x0308187E` | 104 | `DigRunner_Supported` | (row, col): 1 if something below holds the actor (bottom row, brick, stone, ladder, a chaser in a hole), else it falls |
| `0x030818E6` | 48 | `DigRunner_OnLadderOrBar` | (row, col): 1 if the cell is a ladder or a bar (outside counts as stone) |
| `0x03081916` | 158 | `DigRunner_CanMove` | (row, col, direction, chaser): 1 if the move is allowed (no wall, ladder needed to go up) |
| `0x030819CE` | 110 | `DigRunner_StepFrom` | (row, col, direction): DigRunner_CanMove, then the next cell |
| `0x03081A3C` | 154 | `DigRunner_PlaceGold` | (count): gold on random free supported cells (max 4000 tries), counts it |
| `0x03081AD6` | 230 | `DigRunner_PlaceChasers` | (count): chasers on free cells away from the player |
| `0x03081BBC` | 346 | `DigRunner_SetupLevel` | (level): builds the platforms, ladders and bars, DigRunner_PlaceGold, DigRunner_PlaceChasers, player at the start |
| `0x03081D16` | 46 | `DigRunner_NewGame` | 3 lives, score 0, level banner, LCG seeded from the tick |
| `0x03081D44` | 92 | `DigRunner_PickUpGold` | Gold on the player's cell: +100; the last one makes the exit ladder appear at the top |
| `0x03081DA0` | 222 | `DigRunner_UpdatePlayer` | Falling, climbing and walking steps of the player |
| `0x03081EA0` | 122 | `DigRunner_PlayerMove` | (direction): starts a move if allowed |
| `0x03081F1A` | 172 | `DigRunner_PlayerStop` | (direction): key released: stops after the current step |
| `0x03081FC6` | 122 | `DigRunner_Dig` | (1 right / 3 left): digs the brick diagonally below on that side (needs a free cell above it) |
| `0x0308207C` | 492 | `DigRunner_UpdateChaser` | (chaser): moves toward the player along platforms and ladders, falls into holes, climbs out |
| `0x03082298` | 218 | `DigRunner_UpdateHoles` | Counts every dug hole's timer down; refilled holes turn back into bricks (a chaser inside dies / respawns) |
| `0x03082372` | 84 | `DigRunner_ActorPixelPos` | (row, col, direction, step, \*x, \*y): pixel position of an actor between two cells |
| `0x030823C6` | 214 | `DigRunner_CheckCaught` | A chaser touching the player -> "CAUGHT!", one life less or game over |
| `0x0308249C` | 392 | `DigRunner_Service` | Task 46 (overlay 111, not in the game menu; game identified from its code: dig-and-climb gold collecting): entry window +8 service callback |
| `0x03082628` | 350 | `DigRunner_Key` | Task 46 (overlay 111, not in the game menu; game identified from its code: dig-and-climb gold collecting): entry window +0xc key callback |
| `0x030827B4` | 530 | `DigRunner_DrawCell` | (row, col): brick, stone, ladder, bar, hole or gold |
| `0x030829CE` | 150 | `DigRunner_DrawActor` | (x, y, ..., colour): the player or a chaser at a pixel position |
| `0x03082A64` | 200 | `DigRunner_DrawBitmap` | (u16 rows[], x, y, ...): draws a small 1-bit bitmap row by row |
| `0x03082B62` | 496 | `DigRunner_DrawStatus` | Top bar: score, level, lives, gold left |
| `0x03082D52` | 70 | `DigRunner_DrawLevel` | Clears the screen, every cell, the status bar |
| `0x03082D98` | 1154 | `DigRunner_DrawActors` | The chasers and the player at their pixel positions (cells under them redrawn) |
| `0x0308324C` | 148 | `DigRunner_DrawHoles` | Dug holes as brick growing back with their timers |
| `0x030832E0` | 504 | `DigRunner_Paint` | Task 46 (overlay 111, not in the game menu; game identified from its code: dig-and-climb gold collecting): entry window +0x10 paint callback |
| `0x03083512` | 60 | `DigRunner_Init` | Task 46 (overlay 111, not in the game menu; game identified from its code: dig-and-climb gold collecting): entry window +0x14 init callback |
| `0x0308354E` | 20 | `DigRunner_Deinit` | Task 46 (overlay 111, not in the game menu; game identified from its code: dig-and-climb gold collecting): entry window +0x18 deinit callback |

## Section 112: BT Music screen

| Address | Bytes | Name | What it does |
|---|---|---|---|
| `0x030815C4` | 68 | `BtLink_PowerOnAndUartInit` | GPIO2_7 high (Bluetooth power/enable), Uart_Setup(UART1A, 115200, 8N1), Uart_SetIer, 50 ms |
| `0x03081608` | 250 | `BtMusic_ModuleOn` | GPIO2_7 high (module power), 100 ms, then waits up to 6000 polls for the module to answer |
| `0x03081702` | 366 | `BtMusic_RestartModule` | Switches the Bluetooth module off and on, then connects again or searches |
| `0x03081870` | 150 | `BtMusic_DecodeUtf8` | (utf8 in, utf16 out, \*len): converts a device name from the module (ASCII and multi-byte sequences) |
| `0x03081906` | 1032 | `BtMusic_DrawScreen` | The whole Bluetooth screen: state line, device list (7 per page) with the selection, icons; BtMusic_Paint is a 2-byte jump here |
| `0x03081D32` | 2 | `BtMusic_Paint` | Task 47 (overlay 112, task 47, BT Music): entry window +0x10 paint callback |
| `0x03081D34` | 116 | `BtMusic_SelectListItem` | (index, ?, count): moves the selection |
| `0x03081DA8` | 58 | `BtMusic_VolumeUp` | Volume + 1 (max 100), applied to the running player (Playback_Command 0xf8), msg 0x2d |
| `0x03081DE2` | 58 | `BtMusic_VolumeDown` | Volume - 1 (min 0), applied to the running player, msg 0x2d |
| `0x03081E1C` | 1094 | `BtMusic_Key` | Task 47 (overlay 112, task 47, BT Music): entry window +0xc key callback |
| `0x0308229E` | 200 | `BtMusic_Init` | Task 47 (overlay 112, task 47, BT Music): entry window +0x14 init callback |
| `0x0308239E` | 58 | `BtMusic_Deinit` | Task 47 (overlay 112, task 47, BT Music): entry window +0x18 deinit callback |
| `0x030823D8` | 2082 | `BtMusic_Service` | Task 47 (overlay 112, task 47, BT Music): entry window +8 service callback |
