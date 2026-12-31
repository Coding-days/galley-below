# Galley Below

A first-person kitchen rush on a submarine. Runs in any modern browser, on a computer or a phone. No build step.

## Controls

| Command | Computer | Phone |
|---|---|---|
| Move and look | WASD and mouse, Shift to dash | Drag left side to move, right side to look |
| Grab | Click or E | Grab button |
| Work | Hold F | Hold Work button |
| Toss | Q | Toss button |
| Pause / mute | P / M | Pause button |

## Put it online with GitHub Pages

1. Upload everything in this folder to a public repository, with `index.html` at the top level.
2. Open Settings, then Pages. Under "Deploy from a branch", choose `main` and `/ (root)`, then Save.
3. After a minute or two the game is at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Change the game

Everything is in `index.html`. Recipes, timers, speeds and kitchen maps are in the `TUNING` block at the top of the script.

Uses [three.js](https://threejs.org) r160 (MIT licence, included in `lib`).
