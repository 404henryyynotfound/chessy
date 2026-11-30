# ♟️ Chessy

**Chessy** is a sleek, browser-based chess game inspired by Chess.com—featuring charismatic AI opponents, live opening & strategy detection, move-by-move coaching, multiple chess variants, and post-game performance reviews.

Playable directly in the browser with zero build tools or backend dependencies required.

---

## ✨ Features

- **🤖 Charismatic AI Personalities**
  Play against 5 distinct AI bots ranging from beginner to Grandmaster-level strength, each with unique playstyles and live in-game commentary:
  - **Botty (400)** – Friendly beginner bot
  - **BlunderBear (850)** – Aggressive and unpredictable
  - **TacticalTina (1350)** – Sharp tactical player
  - **GambitGreg (1750)** – Loves sacrifices and open lines
  - **GM Magnus-Bot (2250)** – Positional & endgame powerhouse

- **📖 Live Opening & Strategy Encyclopedia**
  - Automatically detects **30+ openings and variations** with ECO codes as you play.
  - Includes a collapsible **Plan 💡** drawer that explains the core strategic ideas, pawn breaks, and piece targets for the current opening.

- **🧠 Real-Time Move Classification & Coach Hints**
  - Evaluates and badges every move on the board:
    - `!!` **Brilliant** | `!` **Great** | `★` **Best** | `📖` **Book** | `?!` **Inaccuracy** | `?` **Mistake** | `??` **Blunder**
  - **Coach Hint** button highlights the strongest move and explains the tactical or positional reasoning behind it.

- **🎮 Multiple Game Modes & Time Controls**
  - **Standard Chess:** 1+0 Bullet, 3+2 Blitz, 10+0 Rapid, or Unlimited
  - **Chess960 (Fischer Random):** Randomized back-rank starting positions
  - **King of the Hill:** Win by bringing your King to the center four squares
  - **Three-Check:** Win by delivering check three times
  - **Queen Odds:** Challenge yourself starting down a Queen
  - **Tactical Puzzles:** Curated mate-in-1, mate-in-2, and tactical combination puzzles

- **📊 Post-Game Analysis & Stats**
  - **Accuracy Percentage (%)** for both White and Black
  - **Estimated Performance Rating**
  - Interactive **Advantage Evaluation Graph**
  - Full move-quality breakdown table

- **🎨 Polished UI & Audio**
  - Custom crisp SVG chess pieces & responsive dark-mode interface
  - Procedural **Web Audio API** sound effects (moves, captures, checks, castling, and game-end fanfares—no external MP3 files needed!)

---

## 🚀 Getting Started

### Play in the Browser
Download the game.html file and double-click in file manager to open in browser.

### Play Locally
Because Chessy is built as a self-contained web application, running it locally takes seconds:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/chessy.git](https://github.com/404henryyynotfound/chessy.git)
   cd chessy
