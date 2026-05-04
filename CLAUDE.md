# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Games

No build step. Open any `.html` file directly in a browser:

```
start tic-tac-toe.html
start top-down-shooter.html
```

Every game is a single self-contained `.html` file — inline CSS, inline JS, no external dependencies.

## Repository Structure

Each game is one file. All logic, styles, and assets live inside that file with no imports.

| File | Game |
|------|------|
| `tic-tac-toe.html` | Two-player Tic Tac Toe with score tracking |
| `top-down-shooter.html` | Retro Assault — top-down shooter |

## Retro Assault Architecture (`top-down-shooter.html`)

The script is organized into clearly labeled sections in this order:

1. **Constants** — `W=800`, `H=600`, `PX=3` (logical pixel size in canvas pixels)
2. **Palette** — `PAL[]`, a 16-entry indexed color array; all sprite colors are palette indices
3. **Sprites** — 2D arrays of palette indices; `PL_BODY[4]` (player walk frames), `GUN_SPRITE`, and per-enemy frame arrays built by `makeGruntFrames(color)` / `makeTankFrames()`
4. **Enemy config** — `ENEMY_TYPES` object keyed by `grunt | fast | tank | zigzag`; defines HP, speed, score, color, radius, frame count
5. **Level config** — `LEVELS[]` array + `getLevelConfig(lvl)` which scales counts and intervals beyond level 5
6. **Game/player state** — `game{}` singleton and `player{}` singleton; `enemies[]`, `bullets[]`, `particles[]` arrays
7. **Input** — `keys{}` map (keydown/keyup) + `mouse{x,y,down}`; processed each frame in `processInput()`
8. **Spawn system** — `buildSpawnQueue()` flattens level config into a time-sorted queue; `processSpawns()` pops entries each frame
9. **Enemy class** — `Enemy` constructor + `update()` (AI movement) + `draw()` (rotated sprite + HP bar)
10. **Sprite renderer** — `drawSprite(grid, ox, oy)` iterates a 2D palette-index grid and calls `fillRect` per non-zero cell
11. **Particles** — `spawnParticles()`, `updateParticles()`, `drawParticles()`; used for death bursts, muzzle flash, hit sparks
12. **Collision** — `circleHit()` circle-circle test; `checkCollisions()` handles bullet↔enemy and enemy↔player
13. **Rendering** — `drawBG()`, `drawBullets()`, `drawPlayer()`, `drawHUD()`, overlay screens
14. **State machine** — `game.state` string (`MENU | PLAYING | LEVEL_COMPLETE | GAME_OVER`); `setState()`, `startLevel()`, `startMenu()`
15. **Game loop** — single `loop()` via `requestAnimationFrame`; applies screen shake via `ctx.translate`, then switches on `game.state`

### Key patterns

- **Sprite encoding**: every sprite is a 2D array where each number is a `PAL[]` index (0 = transparent). To edit a sprite, change the numbers in the grid; each cell renders as a `PX×PX` block.
- **Enemy rotation**: enemies rotate toward the player using `ctx.save/rotate/restore` around the sprite center. The player body does NOT rotate — only the `GUN_SPRITE` sub-sprite rotates with `ctx.rotate(player.angle)`.
- **Level scaling**: `getLevelConfig(lvl)` clamps to the last `LEVELS[]` entry and applies a multiplier for levels beyond the defined set — edit `LEVELS[]` to change fixed content, or the formula in `getLevelConfig` to change infinite scaling.
- **High score**: persisted to `localStorage` under key `retroHS`.

## Git Workflow

**After every meaningful unit of work, commit and push immediately.** This is required — not optional. The goal is that no progress is ever lost and the GitHub repo always reflects the current state of the project.

What counts as a commit point:
- A new feature or mechanic is working
- A bug is fixed
- A file is created or deleted
- Any change the user would want to be able to revert to

```
git add <files>
git commit -m "concise description of what changed and why"
git push
```

Commit message rules:
- Present tense, imperative ("Add enemy health bars", not "Added" or "Adding")
- First line ≤ 72 characters
- Describe the *why* when it isn't obvious from the what
