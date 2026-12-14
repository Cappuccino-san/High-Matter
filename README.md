# HIGH MATTER

[![CI](https://github.com/Cappuccino-san/High-Matter/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Cappuccino-san/High-Matter/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Cappuccino-san/High-Matter)](https://github.com/Cappuccino-san/High-Matter/releases)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Platform](https://img.shields.io/badge/Platform-Browser%20%2F%20Web-0EA5E9)](https://github.com/Cappuccino-san/High-Matter)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Tactical Code Compilation Defense** — A single-file HTML5 Canvas and vanilla JavaScript arcade typing and coding-defense game featuring 135 built-in missions across 9 programming languages.

Intercept incoming alien code packets by typing each program line in strict sequence. Protect your three orbital bases (**Alpha, Beta, Gamma**), charge tactical abilities with combos, and watch your code assemble and compile live in the terminal.

---

## Key Systems & Features

- **135 Built-In Missions Across 9 Languages** (15 missions each):
  - **Python** · **JavaScript** · **TypeScript** · **C** · **C++** · **SQL** · **Rust** · **Go** · **Bash**
- **Guided Curriculum Playlists & Filters**: Search and filter by language, difficulty (`Easy`, `Medium`, `Hard`), uncleared status, or curated tracks (*Interview Prep*, *Systems & Memory*, *SQL Mastery*, *Async & Concurrency*, *First-Day Foundations*).
- **4 Animated Alien Ship Classes**: Line length and symbol density dynamically scale incoming threats:
  | Class | Speed | Score | Visual |
  | :--- | :--- | :--- | :--- |
  | **Interceptor Drone** | `1.15x` | `1.15x` | Fast amber scout (short lines) |
  | **Vanguard Invader** | `1.00x` | `1.00x` | Standard cyan invader |
  | **Armored Dreadnought** | `0.82x` | `1.50x` | Heavy fuchsia cruiser (`+8` bonus charge) |
  | **Overlord Mothership** | `0.72x` | `2.00x` | Crimson boss ship (`+16` bonus charge) |
- **Multiple Gameplay Modes**:
  - **Standard** — Classic orbital defense using your configured speed, spawn interval, and base HP.
  - **Zen Study** — Zero-damage practice (`0.62x` fall speed; ships safely re-queue at the perimeter).
  - **Endless Gauntlet** — Back-to-back survival run carrying base HP & Tactical Charge with `+8%` faster waves each stage.
  - **Recall (Cloze) Mode** — Masks a key keyword or type with `?` blocks (`+25%` score & `+120` bonus XP) to train real syntax recall.
  - **Daily Challenge** — Deterministic mission of the day for `+200` bonus Pilot XP.
  - **Weakness Drill** — Auto-generated wave built from your most-missed trouble lines.
- **Combo-Charged Tactical Abilities**:
  - `Alt+1` **EMP Slow (50%)** — Reduces alien velocity by 65% for 6 seconds.
  - `Alt+2` **Base Repair (75%)** — Restores `+1 HP` to your most damaged orbital base.
  - `Alt+3` **Auto-Compile (100%)** — Instantly vaporizes and compiles the active target ship.
- **Emergency Shield Lockout**: Prevents unfair wave pileups when you get stuck on a tricky line—bases cap at 1 hit and deploy deflecting shields until the stuck line is cleared.
- **Live Compiler & JS Sandbox**: Syntax-highlighted Source Buffer, live runtime output, one-click copy, and an interactive **Tweak & Run** in-browser JavaScript sandbox on mission completion.
- **Pilot Telemetry & Stats**: XP & Rank progression, 9-language mastery tracker, local Top-25 Leaderboard, 24-symbol accuracy heatmap, and trouble-line tracking.
- **Custom Mission Studio & Portability**: Create custom drills, switch between 4 terminal themes (*Obsidian*, *Amber CRT*, *Matrix*, *Synthwave*), enable optional IDE Auto-Close Pairs, and export/import `.json` profile & mission packs.

---

## Quick Start

**Zero build step, zero dependencies.** Everything lives in a single standalone `.html` file (`high_matter.html`).

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Cappuccino-san/High-Matter.git
   ```
2. Open `high_matter.html` directly in any modern browser (Chrome, Firefox, Edge, Safari).

### Controls & Shortcuts

| Key / Action | Effect |
| :--- | :--- |
| **Type exact line** | Auto-fires laser when matched (or press `Enter` if Auto-Fire is disabled in Admin) |
| `Alt + H` | Highlight the next character (also peeks through Recall/Cloze masks) |
| `Alt + 1` | Activate **EMP Slow-Mo** (50% Tactical Charge) |
| `Alt + 2` | Activate **Base Repair** (75% Tactical Charge) |
| `Alt + 3` | Activate **Auto-Compile Strike** (100% Tactical Charge) |
| `Esc` | Pause / Resume mission, or toggle the post-mission summary modal |
| **Double-click card** | Launch any mission directly from the catalog |

---

## Verification & Testing

- **Automated CI**: GitHub Actions (`.github/workflows/ci.yml`) validates HTML structure, runs `node --check` on all inline `<script>` blocks, and verifies the 9-language mission catalog on every push and pull request to `main`.
- **Manual Smoke Test**: Open `high_matter.html` in a modern browser, launch a mission, and confirm Canvas rendering, keystroke matching, Web Audio SFX, and `localStorage` persistence work without console errors.

---

## Latest Release Highlights (`v0.1.0`)

- Initial public release of **High-Matter** (`high_matter.html`) with 135 missions across 9 languages, 6 gameplay modes, 4 alien ship classes, tactical abilities, and an in-browser JS sandbox.
- Added GitHub governance, Dependabot, security policy, MIT license, and automated HTML/JS CI validation.

---

## Roadmap

- GitHub Pages deployment (`index.html` alias or workflow) for instant browser play
- Additional mission packs and community-contributed language tracks
- Expanded automated browser/DOM smoke tests in CI

---

## License

[MIT License](LICENSE) — feel free to fork, customize, and share your own mission packs.
