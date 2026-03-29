[🇹🇷 Click here for Turkish](README.tr.md)

# Neon Logic: Retro Edition

**Neon Logic** is a retro-styled, browser-based **logic puzzle** inspired by classic “Lights Out” mechanics.

Your goal is to make the **CONTROL** grid match the **TARGET** grid.  
Tapping a cell toggles **that cell + its 4 neighbors** (up, down, left, right). Levels become harder as the target pattern is generated with more random moves.

---

## Features

### 1. Lights-Out Style Puzzle (5×5)
- Two 5×5 grids:
  - **TARGET (HEDEF):** pattern to replicate
  - **CONTROL (KONTROL):** your interactive grid
- Clicking/tapping a cell flips:
  - the cell itself
  - up/down/left/right neighbors (if within bounds)

### 2. Endless Level Progression
- Level counter increases after each win
- Each new level generates a fresh target pattern
- Difficulty scales by increasing the number of random “scramble moves”

### 3. Hint System (“X-Ray”)
- **Röntgen (Hold)** shows hint markers on cells that are part of the current solution map
- Hint is only visible while the button is held down (mouse/touch)

### 4. Reset & Skip Controls
- **Reset (Sıfırla):** clears only the player grid (keeps the same target)
- **Skip (Pas Geç):** advances to a new level immediately

### 5. Audio
- Background music via `retro-gaming-271301.mp3`
- Simple click/win sound effects generated with **Web Audio API**
- Dedicated music toggle button (♪)

---

## Project Structure

- `index.html` — the full game (UI, styles, and logic in a single file)
- `retro-gaming-271301.mp3` — background music

---

## Getting Started

To run locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/miyigun/neonlogic.git
   ```
2. Enter the folder:
   ```bash
   cd neonlogic
   ```
3. Run a local server (recommended):
   ```bash
   python -m http.server 8000
   ```
4. Open:
   - `http://localhost:8000`

> Tip: Audio playback often requires a user interaction and can be more reliable when served via a local server.

---

## 🛠️ Technologies Used
- HTML / CSS / JavaScript (single-page)
- Google Fonts (Orbitron)
- Web Audio API (sound effects)
- MP3 audio playback (background music)

---

## 📌 Notes
- This is essentially a “Lights Out” variant where the objective is **pattern matching** (CONTROL must equal TARGET).
- The “solution map” is tracked and updated as you play; the hint button displays the current required presses.
- Mobile-friendly layout with responsive cell sizing.

---

## 📜 License
MIT License (see `LICENSE`).