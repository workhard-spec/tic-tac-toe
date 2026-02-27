# Tic-Tac-Toe

A full-featured, single-file Tic-Tac-Toe game built with HTML5, CSS Grid, and Vanilla JavaScript.

## Features

| Feature | Details |
|---|---|
| **2-Player Mode** | Player X always goes first; turns alternate automatically |
| **AI Mode** | Unbeatable AI using Minimax algorithm with Alpha-Beta pruning |
| **Win Detection** | Detects rows, columns, and diagonals; highlights winning line |
| **Draw Detection** | Shows draw modal when board is full with no winner |
| **Confetti** | Canvas-based confetti animation on every win |
| **Scoreboard** | X wins / O wins / Draws — persisted in `localStorage` |
| **Dark/Light Theme** | Toggle via header switch; preference saved to `localStorage` |
| **Sound Effects** | Web Audio API beeps for moves, win, and draw (toggle-able) |
| **Responsive** | Mobile-first CSS Grid; adapts from small phones to desktop |

## How to Play

### 2-Player Mode (default)
1. Open `index.html` in any modern browser.
2. Player **X** (blue) goes first — click any empty cell.
3. Player **O** (red) goes next.
4. First player to get 3 in a row (horizontal, vertical, or diagonal) wins!
5. If all 9 cells are filled with no winner, it's a **Draw**.

### AI Mode
1. Flip the **🤖 AI Mode** toggle at the bottom of the card.
2. You play as **X**; the AI plays as **O**.
3. The AI uses Minimax + Alpha-Beta pruning — it will never lose.
   Best you can achieve is a draw!

## Controls

| Control | Action |
|---|---|
| Click a cell | Place your mark (X or O) |
| **New Game** button | Start a fresh game (scores preserved) |
| **Reset Score** button | Clear all scores from localStorage |
| **🤖 AI Mode** toggle | Switch between 2-player and AI opponent |
| **🌙 Theme** toggle | Switch between Light and Dark mode |
| **🔊 Sound** button | Toggle sound effects on/off |
| `Enter` / `Space` on cell | Place mark (keyboard navigation) |

## Running Locally

### With Python
```bash
python3 -m http.server 8080
# Then open http://localhost:8080
```

### With Node.js / npx
```bash
npx serve .
# Then open the URL shown in terminal
```

### Without a server
Just double-click `index.html` — it works as a plain file in any modern browser.

## Tech Stack

- **HTML5** — semantic markup, ARIA roles for accessibility
- **CSS Grid** — responsive 3×3 board, CSS custom properties for theming
- **Vanilla JavaScript** — zero dependencies
- **Web Audio API** — procedural sound effects (no audio files needed)
- **Canvas API** — confetti particle animation
- **localStorage** — persist scores and preferences

## AI Implementation

The AI uses the classic **Minimax algorithm** with **Alpha-Beta pruning**:

- Minimax explores all possible future game states recursively.
- It picks the move that maximizes AI's score while minimizing the human's.
- Alpha-Beta pruning skips branches that cannot affect the final decision, making it faster.
- Score is depth-adjusted so the AI prefers winning faster and losing slower.

Result: the AI is **provably unbeatable** — you can only draw or lose against it.
