# Shin-chan Tic Tac Toe 🖍️

A Crayon Shin-chan themed tic-tac-toe game that runs entirely in the browser. One HTML file, no build step, no dependencies, no network calls.

[![No build](https://img.shields.io/badge/build-none%20needed-2ecc71)](#run-locally)
[![Offline](https://img.shields.io/badge/offline-ready-e63946)](#features)
[![License: MIT](https://img.shields.io/badge/license-MIT-1b6ec2)](LICENSE)

## Contents

- [Play it](#play-it)
- [How to play](#how-to-play)
- [Features](#features)
- [Run locally](#run-locally)
- [Deploy to GitHub Pages](#deploy-to-github-pages)
- [Project structure](#project-structure)
- [Customize it](#customize-it)
- [Performance](#performance)
- [Fonts and credits](#fonts-and-credits)
- [License](#license)

## Play it

- **Live demo:** `https://<your-username>.github.io/shin-chan-tic-tac-toe/` once Pages is enabled (see [Deploy](#deploy-to-github-pages)).
- **Or just open `index.html`** — double-click it, or drag it into a browser tab.

## How to play

Take turns claiming squares. The first player to line up **three in a row** — across, down, or diagonally — wins; a full board with no line is a draw.

| Piece | Player | Notes |
| :---: | --- | --- |
| **X** (red) | Shin-chan | Always moves first |
| **O** (blue) | Kazama — or Action Kamen vs the computer | Swaps with the game mode |

**Game modes**

- **2 Players** — pass and play on one screen. Shin-chan vs Kazama.
- **vs Action Kamen** — you play Shin-chan against an unbeatable minimax AI. Perfect play from both sides always ends in a draw.

**Controls**

| Action | Input |
| --- | --- |
| Claim a square | Click / tap, or focus it and press <kbd>Enter</kbd> / <kbd>Space</kbd> |
| Move around the board | <kbd>Tab</kbd> to enter, then <kbd>←</kbd> <kbd>→</kbd> <kbd>↑</kbd> <kbd>↓</kbd> |
| Start a new round | **New round** |
| Clear the scoreboard | **Reset score** |
| Mute / unmute | Speaker button (your choice is remembered) |

**Win conditions:** `0-1-2`, `3-4-5`, `6-7-8`, `0-3-6`, `1-4-7`, `2-5-8`, `0-4-8`, `2-4-6`.

## Features

- **Two modes** — local 2-player, or vs the computer with an unbeatable minimax AI.
- **Character avatars** — hand-drawn Shin-chan, Kazama, and Action Kamen, with turn highlighting and win counts.
- **Crayon win line** — the winning row gets drawn over in the winner's color.
- **Sound effects** — synthesized in the browser with Web Audio, no audio files; muting persists.
- **Scoreboard** — wins and draws tracked across rounds in the session.
- **Offline and dependency-free** — fonts are bundled in `fonts/`; nothing is fetched at runtime.
- **Accessible** — labeled grid cells, live status announcements, visible focus rings, keyboard play.
- **Respects `prefers-reduced-motion`** — animations are effectively disabled when requested.

## Run locally

Any static file server works:

```bash
# Python (no install)
python3 -m http.server 8000
# then open http://localhost:8000

# or Node
npx serve .
```

Opening `index.html` directly from disk also works, since everything is bundled.

## Deploy to GitHub Pages

This repo includes [`.github/workflows/pages.yml`](.github/workflows/pages.yml), which publishes the site on every push to `main`.

**One-time setup:**

1. Push the repo to GitHub (see the commands below if you haven't yet).
2. Open **Settings → Pages** in the repo.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. Push to `main` (or run the **Deploy to GitHub Pages** workflow manually from the Actions tab).
5. Your game is live at `https://<your-username>.github.io/<repo-name>/`.

**First push from this folder:**

```bash
gh auth login
gh repo create shin-chan-tic-tac-toe --public --source=. --remote=origin --push
```

No `gh`? Create an empty repo on GitHub, then:

```bash
git remote add origin https://github.com/<your-username>/shin-chan-tic-tac-toe.git
git push -u origin main
```

> Prefer branch-based Pages instead of Actions? In **Settings → Pages**, choose **Deploy from a branch → `main` → `/ (root)`** and skip the workflow.

## Project structure

```
.
├── index.html                 # the whole game: markup, styles, and logic
├── fonts/
│   ├── baloo2-latin.woff2     # display font (OFL)
│   ├── patrick-hand-latin.woff2
│   └── OFL-*.txt              # font licenses
├── .github/workflows/pages.yml# GitHub Pages deployment
├── LICENSE
└── README.md
```

## Customize it

Everything is in `index.html`:

- **Colors** — edit the CSS custom properties at the top of `<style>` (`--x`, `--o`, `--win`, `--paper`, …).
- **Character names** — `nameOf()` and the labels in `.players`.
- **CPU speed** — the `200` in the `setTimeout` inside `place()` controls the computer's "thinking" pause.
- **Difficulty** — replace `minimax()` usage in `cpuMove()` to weaken the AI (e.g. pick a random empty cell).
- **Text** — status messages live in `finish()` and `render()`.

After editing, reload the page; there is nothing to compile.

## Performance

Measured on headless Chromium (3 runs, medians) with a scripted five-move game:

| Metric | Value |
| --- | --- |
| DOM content loaded / load | 9 ms / 46 ms |
| First contentful paint | 60 ms |
| Raster time, whole session | ~125 ms |
| Computer's turn latency | ~210 ms |

Design choices that keep it quick: vector-only crayon strokes (no per-mark SVG filters), self-hosted subset fonts with `preload`, no runtime dependencies, and a ~1 ms minimax search on a 3×3 board.

## Fonts and credits

[Baloo 2](https://fonts.google.com/specimen/Baloo+2) and [Patrick Hand](https://fonts.google.com/specimen/Patrick+Hand) are bundled under the SIL Open Font License; license texts are in [`fonts/`](fonts).

A fan-made project for fun. *Crayon Shin-chan* and its characters belong to their respective rights holders; this project is not affiliated with or endorsed by them.

## License

[MIT](LICENSE) — do what you like with the code.
