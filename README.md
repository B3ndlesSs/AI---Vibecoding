**Overclock Resonance** is a fast, browser-based 2.5D fighting game prototype. Choose one of 15 combat archetypes, learn four core move types, control Overclock Resonance, and fight a CPU opponent across 10 cinematic stages.

![HTML5 Canvas](https://img.shields.io/badge/engine-HTML5%20Canvas-62c9e8)
![JavaScript](https://img.shields.io/badge/language-JavaScript-f7df1e)
![Status](https://img.shields.io/badge/status-playable%20prototype-ff718f)

## Features

- **15 fighting archetypes** — Shoto, Rushdown, Grappler, Zoner, Vortex, Puppet, Stance-Switcher, Pixie, Whiff Punisher, Install fighter, Trap Master, Counter specialist, Bruiser, Hit-and-Run, and RNG chaos
- **Four-move combat base** — Light, Medium, Heavy, and Unique actions
- **Health-bar matches** — no stock or ring-out rules
- **Simplified one-button Parry** — blocks strikes and projectiles with no chip damage, builds Resonance, and opens an immediate counter opportunity
- **Throw counterplay** — throws beat parry attempts
- **Overclock Resonance** — a 12-second comeback state unlocked below 35% health when the Resonance meter is full
- **10 arena selections** — from the Resonance Foundry to the Final Horizon
- **15 round modifiers** — including Turbo Speed, Low Gravity, Shrapping? Arena, Hot Potato, No Blocking, and Mirror Moveset
- **Adaptive CPU opponents** — randomized fighters with archetype-inspired neutral, pressure, and defense behavior
- **Touch support** — mobile-friendly on-screen movement and attack controls

## Play

The game is dependency-free and runs entirely in the browser.

### Option 1: Open directly

Open `index.html` in a modern desktop or mobile browser.

### Option 2: Run a local server

```bash
cd AI---Vibecoding
python3 -m http.server 8080
```

Visit:

```text
http://localhost:8080
```

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move left/right | Arrow keys or A/D | Left/Right buttons |
| Jump | Up, W, or Space | Up button |
| Light | J | L |
| Medium | K | M |
| Heavy | U | H |
| Unique / Archetype action | O | U |
| Parry | I | P |
| Throw | T | — |
| Overclock shortcut | N | — |
| Overclock | Hold M + H together: K + U | — |

## Match flow

1. Select a fighter archetype.
2. Choose an arena and optional round modifier.
3. Reduce the opponent's health to zero.
4. Use throws, pokes, attacks, and parries to gain Resonance.
5. Activate Overclock Resonance at 35% health or below after your meter reaches 100%.

## Overclock Resonance

Overclock activates only when:

- The fighter has **35% health or less**
- The **Resonance meter is at 100%**

While active for 12 seconds:

- Movement and recovery are improved
- The fighter gains a style-specific Overdrive effect
- The fighter takes more counter-hit damage

After Overclock ends, the fighter enters 3 seconds of exhaustion with no dash and no EX-special access.

## Simplified Parry

Hold **I** for a short defensive window:

- Deflects strikes and projectiles
- Prevents chip damage
- Builds Resonance
- Pushes the attacker back
- Opens a counter opportunity

Parries have whiff recovery. A throw defeats a parrying opponent.

## Round modifiers

The match menu includes:

- Standard
- Overdrive / Turbo Speed
- Sudden Death
- Vampiric Drain
- Hyper Meter
- Low Gravity
- Heavy Gravity
- Guard Crush Overload
- Slippery Floor
- Reverse Controls
- Danger Time
- Shrinking Arena
- Invisible / Flicker
- Hot Potato
- No Blocking
- Mirrored Moveset

## Arenas

- The Resonance Foundry
- Neo-Port Harbor Freighter
- Sky-Vault Observatory
- Subterranean Magma Crucible
- Clockwork Automata Theater
- Shattered Mirror Sanctum
- Scrapyard Roulette Coliseum
- Zero-Point Reactor Core
- Bamboo Monsoon Ridge
- Final Horizon: Collapse Dimension

## File structure

```text
index.html  — complete game, styles, UI, canvas renderer, combat, and CPU logic
README.md   — game overview and controls
```

## Notes

This repository contains a compact single-file prototype intended for rapid iteration. It uses the HTML5 Canvas API and requires no package installation or external runtime.

## Development

Serve the project locally and edit `index.html` directly. A modern browser with Canvas and JavaScript support is sufficient.
