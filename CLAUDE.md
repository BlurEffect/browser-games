# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Project

Open any `.html` file directly in a modern browser — no build step, server, or dependencies required.

- `tictactoe.html` — Tic Tac Toe game
- `shooter.html` — Pixel Assault top-down shooter (requires internet for the Press Start 2P Google Font; falls back to monospace offline)

## Git & GitHub

All changes should be committed and pushed after each meaningful feature or fix:

```bash
git add <files>
git commit -m "short description"
git push
```

Remote: `https://github.com/BlurEffect/browser-games`

## Architecture

Every game is a **single self-contained HTML file** — CSS, HTML, and JavaScript all in one file with no external dependencies beyond the Google Font import. This is the established pattern for all games in this repo.

---

### shooter.html — Pixel Assault

800×600 HTML5 Canvas game. All rendering is done via the Canvas 2D API; there is no DOM manipulation after page load.

**Game loop:** `requestAnimationFrame` → `gameLoop(ts)` → `computeDeltaTime` (capped at 50ms) → `update(dt)` → `draw()`.

**State machine** — single `gameState` string drives both update and draw:
```
MENU → PLAYING → LEVEL_COMPLETE → PLAYING (next level)
                      ↓
                  GAME_OVER → MENU
```
State transitions are handled by dedicated `enter*()` functions (`enterMenu`, `enterPlaying`, `enterLevelComplete`, `enterGameOver`).

**Entity arrays** — `enemies[]`, `bullets[]`, `particles[]` are plain flat arrays. Items are removed with backwards `splice` to avoid index corruption during iteration.

**Wave/level system:**
- `LEVELS[]` defines 4 hand-crafted levels; `generateLevel(n)` handles level 5+ procedurally.
- Each level has multiple waves (`{ basic, fast, tank, spawnInterval }`).
- `buildSpawnQueue(cfg)` shuffles enemy types and assigns staggered spawn delays.
- `waveSpawnTimer` accumulates dt; enemies spawn when their delay is reached.
- Wave advances when both `enemies[]` and `waveSpawnQueue[]` are empty (`checkLevelClear`).

**Collision:** Pure circle-circle (`circleCollide`) for bullet-enemy and enemy-player. Enemy-enemy overlaps are intentionally ignored. Player gets a 1-second invincibility window (`invincibleTimer`) after taking damage.

**Rendering order:** background grid → enemies → bullets → particles → player → HUD → state overlay → CRT effect.

**CRT effect:** A scanline pattern is drawn once to an offscreen canvas at init and `drawImage`'d each frame (cheap). The vignette is a `createRadialGradient` drawn on top every frame.

**Button hit detection:** Canvas-space click coordinates are checked against hardcoded `BTN_*` rect objects (`inRect`). Canvas coordinates are derived from `getBoundingClientRect` + scale ratio to handle CSS-scaled canvases.

**High score:** Persisted to `localStorage` under key `pixelAssault_highScore`.

**Key constants to know when tuning gameplay:**
| Constant | Location | Purpose |
|---|---|---|
| `BULLET_SPEED` | top of `<script>` | px/sec for player bullets |
| `player.shootRate` | `enterPlaying()` | seconds between shots |
| `player.speed` | `enterPlaying()` | px/sec movement speed |
| Enemy templates | `spawnEnemy()` | per-type radius/speed/hp/score |
| `LEVELS[]` | top of `<script>` | wave counts and spawn cadence |

---

### tictactoe.html — Tic Tac Toe

DOM-based game (no canvas). All state lives in module-level variables; `render()` syncs them to the DOM.

**AI strategy** (`bestMove`): win → block → center → corner → any open cell.

**Key variables:** `board` (9-element array), `currentPlayer`, `vsComputer`, `scores`.
