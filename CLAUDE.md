# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Project

Open `tictactoe.html` directly in any modern web browser — no build step, server, or dependencies required.

## Architecture

This is a single-file HTML/CSS/JavaScript Tic Tac Toe game (`tictactoe.html`). All code lives in one file:

- **CSS** (lines 7–116): Dark theme UI with a 3×3 grid layout, hover effects, and a pulse animation on winning cells.
- **HTML** (lines 117–131): Game board (9 cells), status text, New Game / vs Computer buttons, and score display.
- **JavaScript** (lines 132–253): All game logic.

### JavaScript State & Key Functions

| Variable/Function | Purpose |
|---|---|
| `board` | 9-element array representing cell values (`''`, `'X'`, `'O'`) |
| `currentPlayer` | Whose turn it is (`'X'` or `'O'`) |
| `vsComputer` | Boolean toggling human vs computer mode |
| `scores` | Object tracking wins/ties across games |
| `init()` | Reset board state and re-render |
| `play(i)` | Execute a move at index `i`, check win/tie |
| `checkWin(player)` | Test all 8 winning combinations |
| `computerMove()` / `bestMove()` | AI: win > block > center > corner > any open cell |
| `render()` | Sync DOM cells to `board` array |
