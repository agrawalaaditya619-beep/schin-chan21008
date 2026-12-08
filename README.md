# Shin-chan Tic Tac Toe 🖍️

A Crayon Shin-chan themed tic-tac-toe game. No build step, no dependencies, no network calls — just open `index.html`.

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
- **Player avatars**: hand-drawn Shin-chan, Kazama, and Action Kamen (swaps with the mode), with live turn highlighting and win counts
- **Crayon win line**: the winning row gets drawn over in a matching crayon stroke
- **Sound effects**: synthesized in the browser with Web Audio (place, CPU move, win, loss, draw) and a mute toggle that remembers your choice
- Hand-drawn paper look with crayon-textured strokes and a speech-bubble status
- Self-hosted fonts in `fonts/`, so the game is fully playable offline
- Keyboard support: Tab into the board, arrow keys move between cells
- Responsive layout and reduced-motion support

## Publishing to GitHub

The repo is initialized locally. To create the GitHub repo and push:

```bash
gh repo create shin-chan-tic-tac-toe --public --source=. --remote=origin --push
```

To host it with GitHub Pages, enable Pages for the `main` branch (root folder) in
**Settings → Pages**. Because everything lives in `index.html`, it deploys as-is.

## Fonts

`fonts/` contains the latin subsets of [Baloo 2](https://fonts.google.com/specimen/Baloo+2) and
[Patrick Hand](https://fonts.google.com/specimen/Patrick+Hand), both under the SIL Open Font License.
The license texts are included alongside the font files.

## Disclaimer

A fan-made project for fun. Crayon Shin-chan and its characters belong to their
respective rights holders; this project is not affiliated with or endorsed by them.
