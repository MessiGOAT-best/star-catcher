# ⭐ Star Catcher

A mini web game where you catch falling stars in a basket.

<img src="screenshot.png" alt="Star Catcher gameplay" width="300">

## Play

👉 **https://messigoat-best.github.io/star-catcher/**

You can also scan the QR code with your phone to open it right away.

<img src="star-catcher-qr.png" alt="Star Catcher QR code" width="200">

## Run locally

Open `index.html` in a browser and start playing. No server or login is needed.

## Rules

- 90 seconds on the clock, 3 lives
- ⭐ Normal star: +10 points
- 🌟 Golden star: +30 points
- 💣 Bomb: -1 life
- The game ends when time runs out or you reach 0 lives.
- During the first 30 seconds, stars fall faster and more often.

### 🔥 Fever mode

Catch **5 stars in a row** (normal or golden) to get **double points** for 5 seconds. "FEVER x2!" appears at the top of the screen. Catching a bomb or missing a star resets your streak. Potions do not affect the streak.

## Magic potions 🧪

Potions fall from the sky now and then. Catch one with your basket to get its effect.

| Potion | Look | Effect |
|--------|------|--------|
| 🟢 Green | Round flask with a `+` | Basket gets **bigger** for **8 seconds** |
| 🟣 Purple | Tall thin vial with a `−` | Basket gets **smaller** for **8 seconds** |
| 🔵 Blue | Triangle flask with a shield mark | **Bomb immunity** for **5 seconds** (no life lost) |
| 🟠 Orange | Hourglass | **+15 seconds** on the clock |

- Only one size potion (green or purple) works at a time. Catching another replaces the current one.
- A blue bubble appears around your basket while the shield is active, and it blinks just before it ends.
- Orange potions stack, so catching several keeps adding time.

## Controls

- Keyboard: ← → arrow keys
- Phone: the ◀ ▶ buttons at the bottom, or touch and drag on the screen

Your best score is saved in your browser (localStorage).
