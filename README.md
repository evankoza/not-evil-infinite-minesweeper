# Infinite Minesweeper

A single-file, text-based infinite Minesweeper. The world is one endless board sliced
into 8×8 chunks — each chunk is its own little Minesweeper puzzle, but the numbers count
mines **across** the chunk borders, so the whole thing is one continuous minefield.

## How to play

Open `index.html` in any browser. No build step, no dependencies.

- **Left-click** — reveal a cell
- **Right-click** — place / remove a flag (`X`)
- **Click a number** whose flags are satisfied — chord-reveal its neighbors
- **Drag**, or **WASD** / **arrow keys** — pan around the infinite board

## Rules

- **Progression:** you can only reveal cells you've made your way toward. A fresh chunk
  is entered from a cleared cell across its border; once a chunk has *any* revealed cell,
  the whole chunk unlocks.
- **Death is chunk-scoped:** hit a mine and only that chunk flashes, wipes, and
  re-randomizes — the neighboring chunks' edge numbers update to match. Everything you've
  cleared elsewhere stays put.
- **Progress is saved** to your browser's `localStorage`, so revisiting picks up right
  where you left off.

## Tech

Plain HTML/CSS/JS in one file. Chunks are generated lazily as you explore and cached per
session; the board is a windowed grid that oversizes past the viewport for a seamless,
edge-to-edge infinite feel.
