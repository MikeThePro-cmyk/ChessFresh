# ♞ Fresh Chess

**A fresh take on chess.** Learn iconic openings, sharp gambits, tactical forks, and endgame exercises with crisp guided SVG arrows pointing straight from each piece to its target square.

---

## ✨ Features

* **Guided SVG Arrows:** Visual arrow overlays highlight the exact path from a piece's current square to its destination, with a Quiz Mode toggle to hide arrows and test your board vision.
* **Smooth Drag & Drop:** Interactive chessboard with responsive drag-and-drop piece movement, legal move indicators, capture rings, destination ripples, and shake feedback on incorrect moves[cite: 1, 2].
* **Live Stockfish Evaluation Bar:** Real-time position evaluation bar and score pill (`SF 0.0`) integrated directly alongside the board[cite: 1, 2].
* **Interactive Coach & Move History:** Step-by-step coach feedback banners, progress tracking bars, and a live move history strip[cite: 1, 2].
* **Points & Mastery Tracking:** Earn **25 pts** for each mastered line across the curriculum.
* **Dedicated Lesson Studio:** Open any line in a focused full-screen studio (`trainer.html`) or launch a random tactical/endgame drill (`trainer.html?random=1`)[cite: 1, 3].
* **Rich Board Controls:** Toggle arrows, animate the next move, reset lines, flip board orientation, toggle sound effects, and get hints via the floating **Ask Freshly** coach pill.

---

## 📚 Curriculum (16 Curated Lines & Drills)

Fresh Chess covers **4 core disciplines** searchable by name, ECO code, or tactical motif[cite: 1]:

| Category | Featured Lines & Motifs |
| :--- | :--- |
| **Openings** | Italian Game, Ruy Lopez, Sicilian Najdorf, London System, Queen's Gambit |
| **Gambits** | Fried Liver Attack, Stafford Gambit, King's Gambit |
| **Tactics** | Royal Knight Fork, Absolute Pin, Discovered Check, Greek Gift (`Bxh7+`), Back Rank Mate, Smothered Mate |
| **Endgame Exercises** | Opposition, Lucena Bridge |

---

## 🗂️ Project Structure

```text
fresh-chess/
├── index.html              # Main landing hub, curriculum directory & embedded live trainer
├── trainer.html            # Dedicated full-page Lesson Studio with lesson switcher
├── styles.css              # Custom theme variables, grid layouts, board UI & keyframe animations
└── js/
    ├── chess-engine.js     # Core chess rules, move validation & board state
    ├── lessons.js          # 16 structured openings, gambits, tactics & endgame lines
    ├── stockfish-eval.js   # Live Stockfish evaluation bar integration
    ├── board-ui.js         # Board rendering, drag-and-drop handlers & SVG arrow layer
    ├── hero-fx.js          # Hero starfield canvas & 3D orbiting notation chips
    └── app.js              # Main application state, coach logic & audio/UI controls
