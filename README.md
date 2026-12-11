# Ashen Sanctum

A story-driven dark gothic Diablo-style browser Action RPG built as a self-contained single-page web app (`index.html`).

## Features

- **2.5D Dark Gothic Canvas Engine**: Extruded stone walls, flickering torches & dynamic lighting, fog of war, floating damage/crit numbers, screen shake, particle effects, minimap, procedural Web Audio SFX (with mute toggle), and `localStorage` auto-save.
- **Classic Diablo HUD & Controls**: Crimson Health Orb, Sapphire Mana Orb, 4 class skill slots (`LMB`/`1`, `2`/`Q`, `3`/`E`, `4`/`R`), Spacebar Dash, Crimson Health Flask (`F`), segmented XP bar, Inventory (`I`), Character Stats (`C`), Lore Chronicle (`J`), and Town Portal (`T`). Supports both `WASD`/Arrow Keys + mouse aim/click **and** Diablo-style Right-Click-to-Move.
- **3 Playable Classes**:
  - **Oathbreaker** — Crimson Cleave, Shield Bash (stun), Whirlwind, Blood Pact
  - **Pyromancer** — Firebolt, Frost Nova, Chain Lightning, Meteor
  - **Nightblade** — Twin Fang, Shadowstep (blink-crit), Fan of Knives, Venom Nova
- **Full Story Campaign + Endless Abyss**:
  - **Hollowmire Camp** — Elder Maren (quests & rewards), Bram the Forgemaster (wares, mystery curio gambling, selling), Sister Vael (free full healer), Waypoint Gate
  - **Act I: Sunken Catacombs** → Boss: **Warden Kael**
  - **Act II: Blood-Forged Reliquary** → Ignite 2 Soul Braziers, rescue **Orin the Captive Cartographer**, Boss: **Inquisitor Morvath**
  - **Act III: The Ashen Sanctum** → Multi-phase Boss: **Malakor, the Hollow Sovereign** + branching final choice at the **Hollow Bell**
  - **Post-Game: The Endless Abyss** — Procedural dungeons with infinitely scaling **Torment** tiers
  - **10 Recoverable Lore Tomes** across Camp, all 3 Acts, and the Abyss
- **Diablo-Style Loot & Progression**: Common, Magic, Rare, and Legendary drops with vertical loot beams, 12 unique Legendary passives, 5 equipment slots, and level-up allocatable attribute points.

## Running Locally

Open `index.html` directly in any modern desktop browser, or serve with any static HTTP server:

```bash
python3 -m http.server 8000
```