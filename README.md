# HIGH MATTER

[![Deploy to GitHub Pages](https://img.shields.io/badge/Deploy%20to%20GitHub%20Pages-live-2ea44f?logo=github&logoColor=white)](https://cappuccino-san.github.io/High-Matter/)
![HTML5](https://img.shields.io/badge/html5-Canvas%202D-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-ES6%2B-d97706?logo=javascript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/tailwindcss-CDN-06B6D4?logo=tailwindcss&logoColor=white)
![Missions](https://img.shields.io/badge/missions-135-3776AB)
![Languages](https://img.shields.io/badge/languages-9-8b5cf6) \
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)
![Architecture](https://img.shields.io/badge/Architecture-Zero%20Dependencies%20%7C%20Single%20HTML-1e4e79)

**HIGH MATTER** is a single-file HTML5 tactical code-compilation defense game with 135 built-in missions across 9 programming languages.

Intercept incoming alien code packets by typing each program line in strict sequence. Protect your three orbital bases (**Alpha, Beta, Gamma**), charge tactical abilities with combos, and watch your code assemble and compile live in the terminal.

---

## Features

- **135 Built-In Missions Across 9 Languages** (15 missions each):

  ![Python](https://img.shields.io/badge/python-15-3776AB?logo=python&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/javascript-15-d97706?logo=javascript&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/typescript-15-3178C6?logo=typescript&logoColor=white)
  ![C](https://img.shields.io/badge/c-15-5C6BC0?logo=c&logoColor=white)
  ![C++](https://img.shields.io/badge/c%2B%2B-15-00599C?logo=cplusplus&logoColor=white)
  ![SQL](https://img.shields.io/badge/sql-15-4479A1?logo=sqlite&logoColor=white)
  ![Rust](https://img.shields.io/badge/rust-15-dea584?logo=rust&logoColor=white)
  ![Go](https://img.shields.io/badge/go-15-00ADD8?logo=go&logoColor=white)
  ![Bash](https://img.shields.io/badge/bash-15-4EAA25?logo=gnubash&logoColor=white)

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

**Zero build step, zero dependencies.** Everything lives in a single standalone `.html` file.

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Cappuccino-san/High-Matter.git
   ```
2. Open `index.html` (or `high_matter.html`) directly in any modern browser (Chrome, Firefox, Edge, Safari).

### Host on GitHub Pages

1. Rename the HTML file to `index.html` in the root of your repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, then click **Save**.

---

## Controls & Shortcuts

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

## Tech Stack

- **HTML5 Canvas** (2D rendering loop, pixel-art sprite engine, particle & laser effects)
- **Vanilla JavaScript** (Web Audio API synth SFX, `localStorage` persistence, custom syntax highlighter)
- **Tailwind CSS** (CDN) + **Inter** & **JetBrains Mono** (ligatures disabled for exact keystroke rendering)

---

## License

MIT License — feel free to fork, customize, and share your own mission packs.
