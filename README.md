# Snake Game

The classic Snake arcade game on an HTML canvas.

**Live demo:** https://itzsomnath.github.io/Snake-Game/

## Overview

Guide the green snake to the red apples. Every apple makes it one cell longer; crossing an edge wraps you to the other side, and hitting your own body restarts the game.

## Features

- 16 px grid on a 400 × 400 canvas
- Wrap-around edges
- Growing snake and random apples
- Automatic restart on self-collision

## How it works

A `requestAnimationFrame` loop moves the snake one cell every fourth frame. The snake is a list of cells: a new head is added at the front and the tail is removed unless an apple was eaten.

## Controls

Arrow keys to steer.

## Built with

- HTML5 Canvas
- JavaScript
- CSS

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
Snake-Game/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Credits

- Based on Steven Lambert's “Basic Snake HTML Game”.

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
