# arcade

A small linked hub of minigames I've built. `index.html` is a single static
page with cards linking out to each game's own deployment — no game code
lives in this repo.

## Games

- [Tic-Tac-Toe](https://zergoss.github.io/tictactoe/) — deployed from
  [zergoss.github.io](https://github.com/Zergoss/zergoss.github.io)
- [Clucky's Catch](https://zergoss.github.io/egg-catcher/) — deployed from
  [zergoss.github.io](https://github.com/Zergoss/zergoss.github.io)

## Adding a new game

If a new game gets built directly in this repo rather than in the
portfolio repo, add a `apps/<name>/` Vite project (see the pattern used in
[zergoss.github.io](https://github.com/Zergoss/zergoss.github.io)) and link
to its deployed build from a new card on `index.html`. Until then, this
repo stays a plain static page with no build step.

## Deploy

Hosted on **GitHub Pages**, deployed straight from the repo root by
`.github/workflows/pages.yml` on every push to `main`.

> **One-time setup:** set **Settings → Pages → Build and deployment →
> Source** to **GitHub Actions**.
