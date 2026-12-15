# Star Catcher

## Rules

| # | Rule |
|---|------|
| 1 | Do not include real names, face photos, school names, or contact details. |
| 2 | When an error happens, do not fix it right away. Give 3 hints first. |
| 3 | Explain every change in 3 lines of simple words that a 6th grader can understand. |
| 4 | Make phone buttons at least 52px big. |
| 5 | Do not touch files or features that were not requested. |
| 6 | Keep everything in English: the game text, README, CLAUDE.md, code comments and commit messages. Do this even when the user writes in Korean. |

## About

A mini web game where you catch falling stars in a basket. The source is a single `index.html` with no build step.

## Structure

- `index.html`: the whole game (HTML, CSS and JS). No external libraries, servers or logins.
- `README.md`: game link, QR code, screenshot, rules, potions and controls.
- `star-catcher-qr.png`: QR code for the deployed address.
- `screenshot.png`: a staged gameplay screenshot used in the README.

## Game rules (keep in sync with the constants in the code)

- 90-second limit (`DURATION`), 3 lives.
- Normal star +10, golden star +30, bomb -1 life.
- Catching 5 stars (normal or golden) in a row gives 2x score for 5 seconds ("FEVER x2!"). A bomb or a missed star resets the streak. (`FEVER_STREAK`, `FEVER_TIME`)
- The best score is saved in `localStorage` under the key `starCatcherBest`.

## Things to keep

- All text shown in the game is **English**, and so is every project file.
- Keep keyboard (← →), the on-screen ◀ ▶ buttons, and touch movement all working.
- Do not send data to any external server.
- Sound effects are made with WebAudio. Do not add sound files.

## Deployment

- Repository: https://github.com/MessiGOAT-best/star-catcher (public)
- Game address: https://messigoat-best.github.io/star-catcher/
- GitHub Pages serves the root of the `main` branch as it is. A push to `main` goes live in 1 to 2 minutes.
- Commit and push only when the user asks.

## Tool notes

- `brew`, `gh` and `qrencode` are in `/opt/homebrew/bin`. They may not be on the shell PATH, so run them with the full path.
- The git author is set for this folder only (the GitHub account name and a noreply email). The global git config was not changed.
- If the deployed address changes, make the QR code again:
  `/opt/homebrew/bin/qrencode -s 12 -m 4 -o star-catcher-qr.png "<address>"`
- When testing in a browser preview, create temporary files inside the project folder and delete them afterwards. Page tools do not work on files outside the project folder.
