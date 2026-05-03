# 坦克大战 - Tank Battle

## 1. Project Overview
- **Type**: Single HTML file game (Canvas-based)
- **Core functionality**: Classic tank battle game inspired by NES Battle City
- **Target users**: Casual gamers

## 2. Visual & Rendering

- **Canvas**: 800x600 fixed size, centered
- **Style**: Pixel art aesthetic, top-down view
- **Color palette**:
  - Background: dark olive green (#2d4a2d) for battlefield
  - Player tank: military green (#4a7c4a) with darker turret
  - Enemy tanks: rust red (#8b3a3a) with darker turret
  - Bullets: bright yellow (#f0e68c) for player, red (#ff4444) for enemy
  - Walls/bricks: brick red (#a0522d), steel (#708090)
  - UI: dark background with white/yellow text

## 3. Game Elements

### Player Tank
- Controlled by WASD (move) + mouse (aim + shoot on click)
- 3 lives, respawns at bottom center
- Brief invincibility after respawn

### Enemy Tanks
- 3 types: basic (slow, 1 HP), fast (quick, 1 HP), heavy (slow, 2 HP)
- Spawn from top of screen in waves
- Basic AI: move toward player, fire periodically
- Wave-based: each wave has more/tougher enemies

### Map
- Brick walls (destroyable)
- Steel walls (indestructible)
- River/water (blocks movement, bullets pass)
- Trees (camouflage effect, blocks bullets partially)
- Base (flag) at top center - protect it!

### Bullets
- Travel in straight line
- Destroy on wall collision
- Player bullet vs enemy tank: destroy/damage tank
- Enemy bullet vs player: lose life

## 4. Interaction

- **WASD**: Move tank (8-directional)
- **Mouse**: Aim turret
- **Left Click**: Fire
- **R**: Restart game
- **Space**: Start game from title screen

## 5. UI

- Top bar: Score | Lives | Wave number
- Title screen: "坦克大战" with "Press SPACE to Start"
- Game Over screen: Final score, "Press R to Restart"
- Victory screen: All waves cleared

## 6. Audio
- No audio (keep simple for single HTML)

## 7. Acceptance Criteria
- [x] Player tank moves smoothly with WASD
- [x] Turret follows mouse cursor
- [x] Bullets fire on click, travel and collide
- [x] Enemy tanks spawn in waves and AI-chase player
- [x] Walls are destroyable (brick) or indestructible (steel)
- [x] Score increases on enemy kill
- [x] Lives system works (3 lives)
- [x] Wave progression (wave 1 → wave 2 → ...)
- [x] Game over when lives = 0
- [x] Title screen and game over screen functional
- [x] Runs in browser as single HTML file