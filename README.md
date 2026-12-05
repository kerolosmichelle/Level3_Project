# Level3_Project

Four small browser games I built while learning JavaScript at DECI (Digital Egypt Cubs Initiative, Level 3 web development).

Live: https://level3project-xi.vercel.app

## The games

- **Snake** — arrow keys, WASD, swipe or the on-screen buttons. Gold food is worth more but disappears quickly.
- **Memory** — a card matching game.
- **Tic-Tac-Toe** — two players on the same screen.
- **Reaction** — click as soon as the colour changes.
- **Kidcalc** — a small calculator page I added for younger kids.

Best scores are saved in the browser, so they stay after a refresh.

## How it is built

Plain HTML, CSS and JavaScript. No framework and no libraries.

- `index.html` — the page and the game menu.
- `arcade.css` — all the styling.
- `snake.js`, `memory.js`, `xo.js`, `reaction.js` — one file per game.
- `main.js` — switches between the games and handles the score storage.

## Running it

Open `index.html`, or serve the folder with `python -m http.server`.
