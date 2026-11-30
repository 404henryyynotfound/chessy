# ♟️ Chessy — Play, Learn & Master Chess (Grandmaster Edition v4.0)

**Chessy** is an all-in-one interactive chess arena, tactical academy, and multi-variant arcade featuring an alpha-beta search engine with quiescence evaluation, an **18-tier move classifier**, real-time **Strategy & Checkmate Radar**, **Coach Chessy Interactive Practice Mode**, **Grid64 Territory Conquest**, and honest FIDE-style Elo tracking.

---

## ✨ Key Features

### 1. 🌐 New Game Mode: **Grid64** (Territory Domination)
- Every square on the 8×8 board begins neutral except each player's initial starting squares.
- Moving a piece onto any square claims and paints that square in your territory color (**Emerald/Cyan** for White, **Rose/Amber** for Black), tracked live on the **Grid64 Territory HUD Bar**.
- **Victory Conditions:** Deliver standard **Checkmate**, OR be the first player to conquer **40 out of 64 squares**! If a stalemate or draw occurs, the player controlling more territory wins on tiebreak.
- The AI engine actively evaluates territory control in `grid64` mode.

### 2. 🏅 18-Tier Move Quality & Reward System
Every move is evaluated by comparing pre-move and post-move expected win percentages against the engine's #1 and #2 best continuations:

| Badge | Tier Name | Criteria | Rewards |
| :---: | :--- | :--- | :--- |
| **✦** | **Divine / Celestial** | Forced Checkmate or ≥ +25% Miracle Gap | `+35 🪙 • +60 XP` |
| **⚡⚡** | **Mythic / Godlike** | ≥ +20% Win% Miracle Strike | `+40 🪙 • +65 XP` |
| **⚡** | **Legendary** | Unique ≥ +15% Win% Surge | `+25 🪙 • +40 XP` |
| **👑** | **Grandmaster** | Sole Top Move (≥ 12.5% Gap over #2) | `+15 🪙 • +25 XP` |
| **!!** | **Brilliant** | Daring Tactical / Sacrifice Strike (≥ 7.5% Gap) | `+12 🪙 • +20 XP` |
| **✨** | **Theoretical Novelty** | First new move out of ECO Book (≤ 1.5% Loss) | `+10 🪙 • +18 XP` |
| **!** | **Great Move** | Crucial Only-Move (≥ 5.5% Gap) | `+5 🪙 • +10 XP` |
| **★+** | **Excellent Move** | 0.5% – 1.5% Win% Loss | `+3 XP` |
| **★** | **Best Move** | 0% – 0.5% Win% Loss (#1 Engine Choice) | `+2 XP` |
| **✓** | **Good Move** | 1.5% – 2.8% Win% Loss | `+1 XP` |
| **📖** | **Book Move** | Recognized Opening Theory (40+ ECO Variations) | Theory |
| **?!-** | **Dubious Move** | 2.8% – 4.5% Win% Loss | `0 🪙` |
| **?!** | **Inaccuracy** | 4.5% – 7.5% Win% Loss | `0 🪙` |
| **?** | **Mistake** | 7.5% – 14.0% Win% Loss | `0 🪙` |
| **⊘** | **Missed Win / Tactic** | Failed to play a ≥ 82% winning knockout | `0 🪙` |
| **??** | **Blunder** | 14.0% – 26.0% Win% Loss | `0 🪙` |
| **💥** | **Throw / Collapse** | Swung a ≥ 82% winning position down to ≤ 50% | `0 🪙` |
| **💀** | **Game-Costing Move** | > 26.0% Win% Loss | `0 🪙` |

### 3. 🎓 Interactive Practice Mode with Coach Chessy (28 Guided Lessons)
- Type any opening, strategy, or checkmate name into Coach Chessy's Practice bar (or browse the 28 interactive drills) to play through real variations step-by-step with instant feedback and visual arrows.
- **13 Openings:** Italian Giuoco Piano, Evans Gambit, Ruy Lopez, Sicilian Najdorf, Sicilian Dragon, Queen's Gambit, Catalan, London System, French Defense, Caro-Kann, King's Indian Defense, Scotch Game, King's Gambit.
- **5 Strategies & Tactics:** Royal Knight Fork, Absolute Pin & Pile-Up, Greek Gift Sacrifice (`Bxh7+`), Central Knight Outpost, Open-File Rook Invasion.
- **10 Checkmate Patterns:** Back-Rank Mate, Philidor's Smothered Mate, Scholar's Mate, Légal's Mate, Morphy's Opera Mate, Epaulette Mate, Arabian Mate, Boden's Two-Bishops Mate, Anastasia's Mate, Rolling Ladder Mate.

### 4. 🧭 Live Strategy, Opening (40+ ECO) & Checkmate Radar (14+ Patterns)
- Automatically recognizes **40+ ECO openings & sub-variations** (including Najdorf, Dragon, Sveshnikov, Alapin, Fried Liver, Morphy Defense, Grünfeld, Catalan, Nimzo-Indian, Modern Benoni, Dutch, Bird's, Nimzo-Larsen, and Bongcloud) with live W/D/B statistics and strategic plans.
- Live **Checkmate Pattern Detector** scans the board every move for **14+ mating nets** (Back-Rank, Smothered, Scholar's/f7, Fool's Diagonal, Arabian, Boden's, Légal's, Opera, Epaulette, Dovetail/Cozio, Hook/Corridor, Queen & Knight Kiss, Rolling Ladder, and Anastasia's Mate).

### 5. 🎮 Additional Modes, Bullet Clocks & Tools
- **7 Game Variants:** Standard (Rated), **Grid64**, Chess960 (Fischer Random), King of the Hill, Three-Check, Fog of War, and Boss Queen Odds.
- **Time Controls:** `0.5+0` Ultrabullet, `1+0` & `1+1` Bullet, `3+2` Blitz, `10+0` Rapid, and Unlimited.
- **Move Scheduler / Premove Queue:** Queue up to 3 moves ahead during AI's turn or with **Plan Mode**, plus Auto-Queen promotion.
- **Multi-Account FIDE Elo & Rewards Shop:** Create saved local profiles, unlock 15 career trophies, and spend earned Chessy Coins on 8 board themes and 4 piece sets.
