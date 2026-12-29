# 📚 Library Manager

A cozy, fast-paced top-down 2D HTML5 Canvas game where you step into the shoes of a neighborhood librarian. Sort misplaced books, fulfill visitor requests, navigate around shifting library obstacles, and beat the clock across three progressive levels!

---

## 🎮 Live Demo

Play the game right in your browser:
**[https://samisomu07-prog.github.io/library-manager-game/](https://samisomu07-prog.github.io/library-manager-game/)**

---

## 📖 About the Game

**Library Manager** is a single-file browser game built around organization, time management, and friendly customer service. Your main objective is to keep the library running smoothly by locating misplaced books on the floor, placing them on their matching category bookshelves, and delivering requested books to waiting visitors before time runs out.

---

## 🕹️ Game Description

Step onto a colorful top-down library floor featuring five genre bookshelves (**Fiction**, **Science**, **History**, **Technology**, and **Literature**), reading tables, a reception counter, a **Misplaced Books** zone, a **Waiting Area**, a **Visitor Area**, and a **Book Storage** room.

Each level challenges you to balance two core tasks:
1. **Shelving Misplaced Books** — Pick up stray books from around the library and place them onto the matching color-coded shelf.
2. **Fulfilling Visitor Requests** — Watch the numbered request chips (`REQ-001`, `REQ-002`, etc.) in the HUD and the speech bubbles above waiting visitors, then deliver the right book to earn bonus points.

As you progress through the three levels, the library becomes busier with more books, more visitor requests, tighter countdown timers, and smoothly moving bookshelves and partitions that change your walking routes!

---

## ✨ Features

- **Single-File Architecture**: Complete game built cleanly inside a single `index.html` file with zero external dependencies.
- **Responsive `960 × 600` Canvas**: Preserves a crisp 16:10 aspect ratio across screen sizes with high-DPI (`devicePixelRatio`) support.
- **Smooth Player Controls & Animations**: `WASD` / Arrow key movement with diagonal normalization, smooth turning, idle breathing, walking stride, and carrying-book animations.
- **Accurate Collision Detection**: Two-pass circle-vs-AABB collision solver against outer walls, bookshelves, reading tables, reception counter, storage walls, crates, and moving obstacles.
- **Interactive Books & Shelves**: 5 color-coded categories (**Fiction**, **Science**, **History**, **Technology**, **Literature**) with unique IDs, proximity highlights, and borrow-back support so you can never get soft-locked.
- **Visitor Request System**: Unique sequential request IDs (`REQ-001`, ...), speech bubble indicators, live HUD request chips (which highlight when you carry a matching book), and duplicate-reward prevention.
- **3 Progressive Levels**:
  - **Level 1 — Library Basics**: 5 misplaced books, 3 visitor requests, unlimited time, calm learning environment.
  - **Level 2 — Busy Library**: 8 misplaced books, 5 visitor requests, 180-second countdown timer (with 30s warning), and 2 moving obstacles.
  - **Level 3 — Library Rush**: 10 misplaced books, 6 visitor requests, 150-second countdown timer (with 30s and final 20s rush warning that speeds up obstacles by 1.35×), 4 moving obstacles, and varied visitor waiting positions.
- **Web Audio API Sound Effects**: Original synthesized SFX for pickup, placement, delivery, warnings, level completion, and timeout—with a quick mute toggle (`M`).
- **Complete Game States**: Start/Title screen, Playing, Paused, Level Complete, Grand Win, and Time's Up (Game Over) with full state resets on restart.

---

## 🛠️ Technologies Used

- **HTML5** — Semantic document structure and `<canvas>` element
- **CSS3** — Responsive layout, warm library framing, and viewport scaling
- **JavaScript (ES6+)** — Game loop, rendering, physics/collision, state management, and Web Audio API sound effects

---

## 🎯 How to Play

| Control | Action |
| :--- | :--- |
| **`W` `A` `S` `D` / Arrow Keys** | Move the librarian around the library |
| **`E`** | Pick up a nearby book, place a carried book on a shelf, borrow a book from a shelf (empty-handed), or deliver a book to a waiting visitor |
| **`P`** | Pause / Resume the game |
| **`M`** | Toggle Sound Effects (SFX ON / OFF) |
| **`R`** | Restart the current level (on completion / timeout screens) |
| **`Enter` / `Space`** | Start game from the title screen / advance to next level |
| **`Esc`** | Return to the title screen |

---

## 📜 Game Rules & Winning Conditions

- You can carry **only one book at a time**.
- Placing a book on its **matching category bookshelf** awards **+10 points** (counted once per book). Placing it on the wrong shelf shows a warning and keeps the book in your hands.
- Delivering a **matching requested book** to a waiting visitor awards **+20 points** and completes that request ID (duplicate completions are prevented).
- **Level Complete Bonus**: Finishing a level awards a one-time **+50 bonus points**.
- **Winning a Level**: Arrange **all misplaced books** (none left on the floor or in your hands) and complete **all visitor requests** before the countdown timer reaches `00:00`.
- **Game Over**: In timed levels (Levels 2 & 3), if the timer reaches `00:00` before all tasks are complete, the level ends and you can retry immediately.
- **Grand Victory**: Complete all 3 levels (**Library Basics**, **Busy Library**, and **Library Rush**) to win the game!

---

## 📁 Project Structure

```text
library-manager-game/
├── index.html   # Complete single-file game (HTML5, CSS3, Canvas rendering & JavaScript)
└── README.md    # Project documentation and instructions
```

---

## 💻 How to Run Locally

You can open `index.html` directly in any modern browser, or run it with **VS Code Live Server**:

1. Clone or download this repository:
   ```bash
   git clone https://github.com/samisomu07-prog/library-manager-game.git
   ```
2. Open the `library-manager-game` folder in **Visual Studio Code**.
3. Install the **Live Server** extension (by Ritwick Dey) if you don't already have it.
4. Right-click `index.html` and select **"Open with Live Server"**.
5. The game will launch automatically in your default web browser.

---

## 👤 Developer Information

- **Developer**: samisomu07-prog
- **GitHub**: [https://github.com/samisomu07-prog](https://github.com/samisomu07-prog)
- **Live Game**: [https://samisomu07-prog.github.io/library-manager-game/](https://samisomu07-prog.github.io/library-manager-game/)
