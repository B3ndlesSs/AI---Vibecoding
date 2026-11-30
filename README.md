# Overclock Resonance

**Overclock Resonance** is a fast-paced, browser-based 1-player fighting game. Choose from 15 unique fighter archetypes, customize controls, select a stage and match modifier, then battle a CPU opponent in a self-contained HTML5 Canvas experience.

## Features

- 15 playable fighter styles with different stats and move names
- 1-on-1 CPU battles with four difficulty modes
- 1 default attack, 4 special moves, and 1 ultimate move
- Health and resonance meter systems
- Double jumping, air-dashing, fast-falling, throws, and parries
- Overclock mode for low-health fighters with 100% resonance
- 12 stages and numerous match modifiers
- Desktop keyboard controls and on-screen mobile controls
- Fully remappable key bindings
- Responsive single-file implementation in `index.html`

## How to Play

Open `index.html` in a modern desktop or mobile browser, then:

1. Select a fighter.
2. Choose a stage and match modifier.
3. Select the CPU difficulty.
4. Start the match.
5. Reduce the CPU fighter's health to zero before the timer expires.

## Controls

The default key bindings are:

| Action | Key |
|---|---|
| Move Left | A / Left Arrow |
| Move Right | D / Right Arrow |
| Fast-Fall / Crouch | S / Down Arrow |
| Jump / Double Jump | Space |
| Air-Dash | Left Shift |
| Default Attack | J |
| Move 1 | K |
| Move 2 | U |
| Move 3 | O |
| Move 4 | R |
| Ultimate | F |
| Parry | I |
| Throw | T |
| Overclock | G |

You can remap every action through **Keybinds** in the menu. Left and right movement also accept arrow keys. Mobile layouts display touch controls directly beneath the game canvas.

## Combat Basics

- **Damage:** Use attacks and special moves to reduce your opponent's health.
- **Resonance:** Successful hits build meter for both fighters. Reach 100% to activate an ultimate.
- **Ultimate:** Spend 100% resonance on a fighter-specific super move.
- **Overclock:** At 35% health or less with 100% resonance, activate Overclock for increased speed, damage, and movement for a limited time.
- **Parry:** Attempt to block an incoming attack and gain a counter boost.
- **Throw:** Grab a nearby opponent for instant damage.
- **Air Movement:** Double jump, air-dash, and fast-fall to control the match vertically.

## Match Options

- **CPU Modes:** Chill, Standard, Aggressive, and Ruthless
- **Modifiers:** Turbo speed, Sudden Death, Vampiric Drain, Hyper Meter, low/heavy gravity, guard crush overload, slippery floor, reversed controls, and other match-changing effects
- **Stages:** Select from the Resonance Foundry, Neo-Port Harbor, Sky-Vault Observatory, Magma Crucible, Automata Theater, Mirror Sanctum, and more

## Running Locally

No build step or package installation is required.

```bash
# Clone the repository
git clone https://github.com/B3ndlesSs/AI---Vibecoding.git
cd AI---Vibecoding

# Open directly
open index.html
```

Alternatively, serve the directory with any local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project Structure

```text
.
├── index.html  # Complete game, styling, canvas rendering, and logic
└── README.md   # Project documentation
```

## Browser Notes

Use a current browser with HTML5 Canvas and JavaScript enabled. Keyboard and touch input are supported. For the most consistent results, use a recent version of Chrome, Edge, Firefox, or Safari.