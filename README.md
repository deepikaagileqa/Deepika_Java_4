# Battle Game (Global Rescue Mission)

A turn-based hero vs. villain combat web application built with HTML5, CSS3, and modular ES6 JavaScript classes. Players select their rivals, customize their gear and suit loadout in the Armory, and battle through turn-based rounds tracked in a live Battle journal.

---

## How to Run Locally

Because the project uses ES6 JavaScript modules (`import` / `export`), open it through a local HTTP server rather than opening `index.html` directly via `file://` (browsers block ES6 module imports over `file://`):

1. Clone the repository or extract the project folder so all files and subdirectories remain intact.
2. Open the project folder in **VS Code**.
3. Click **Go Live** (Live Server) in VS Code, or run any local HTTP server/extension.
4. Open `http://127.0.0.1:5500/index.html` in your browser.

---

## Project Structure

```text
battle-game/
├── index.html
├── assets/
│   └── audio/
│       ├── bgm.wav
│       ├── click.wav
│       ├── launch.wav
│       ├── attack.wav
│       ├── victory.wav
│       └── defeat.wav
├── css/
│   └── app.css
├── js/
│   ├── app.js
│   └── classes/
│       ├── AudioManager.js
│       ├── Fighter.js
│       ├── Gear.js
│       └── Suit.js
└── NOTES.md

Gameplay Phases
1. Rival Selection (setup)
• Pick a Hero (Captain Nova, Electra Storm, or Shadow Phoenix) and a Rival Villain (Dark Titan, Cyber Queen, or Venom Shadow).
• Preview the matchup and lock in rivals to enter the Armory.

2. Armory Loadout (armory)
• Equip Rescue Gear (Energy Blade, Rescue Lance, or Power Hammer) and a Hero Suit (Stealth Suit, Titanium Suit, or Quantum Suit).
• A live loadout status banner updates when gear or suit selections change, while the Battle journal remains hidden until combat starts.
• Click Start Fight to begin combat.

3. Combat & Outcome (fighting & finished)
• Choose Quick Strike, Heavy Surge, Overdrive Blast, or Defend on your turn.
• Combat resolution uses Gear.strike(), Suit.damageReduction(), Suit.setSuitEffectiveness(), and Fighter.takeDamage().
• Every action is logged in the Battle journal, and match completion opens the outcome screen with options to review the journal, rematch, or start over.

Architecture & Naming Conventions
• Core Modules (js/classes/): Fighter.js, Gear.js, Suit.js, and AudioManager.js (using PascalCase for classes and camelCase for methods/variables).
• Application Controller (js/app.js): Manages game phases, rendering, animations, popups, and turn execution (using UPPER_SNAKE_CASE for constant asset maps/configs).
• Styling (css/app.css): Uses kebab-case for CSS custom properties and classes, and camelCase for @keyframes animations, including a scrollable, contained Battle journal card.
