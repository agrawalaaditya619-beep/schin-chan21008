# Shin-chan Tic Tac Toe 🖍️

A single-file, Crayon Shin-chan themed tic-tac-toe game. No build step, no dependencies — just open `index.html`.

![Static site](https://img.shields.io/badge/static-single%20file-ffb703)

## Play

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Features

- **Two modes**: local 2-player, or vs **Action Kamen** (unbeatable minimax AI)
- Shin-chan draws the crayon-red **X**, his rival draws the crayon-blue **O**
- Hand-drawn paper look with crayon-textured strokes and a speech-bubble status
- Scoreboard for wins and draws, with a reset button
- Keyboard support: Tab into the board, arrow keys move between cells
- Responsive layout and reduced-motion support

## Publishing to GitHub

The repo is initialized locally. To create the GitHub repo and push:

```bash
gh repo create shin-chan-tic-tac-toe --public --source=. --remote=origin --push
```

To host it with GitHub Pages, enable Pages for the `main` branch (root folder) in
**Settings → Pages**. Because everything lives in `index.html`, it deploys as-is.

## Disclaimer

A fan-made project for fun. Crayon Shin-chan and its characters belong to their
respective rights holders; this project is not affiliated with or endorsed by them.
