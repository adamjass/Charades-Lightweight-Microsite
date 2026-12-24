# Kage-Sensei's Charade Dojo

A lightweight charades game for two teams, run from one laptop in a desktop browser. The whole game is `index.html` (HTML, CSS and JavaScript in one file). No build step, no dependencies, no server. Hosted on GitHub Pages.

## Files

- `index.html`: the whole site.
- `README.md`: title and how to run it.
- `CLAUDE.md`: this file.

## How the game works

- **Setup tab:** up to 2 teams (`MAX_TEAMS`). Each team creates a name and a password, then unlocks with that password to add and remove prompts. There is no limit on prompts. "Lock & pass the laptop" hides the team's prompts again. A team's prompts can only be removed while they are unused.
- **Play tab:** pick the acting team. Pull a slip from the hat, which the Kage-Sensei ninja animation shows. The slip is drawn from the **other** team(s)' unused prompts. The timer starts when the prompt is revealed.
  - **Got it (+1):** point awarded, the prompt is removed from circulation (`used = true`).
  - **Didn't get it (0):** no point, the prompt is removed from circulation.
  - **Pass (back in hat):** no point, the prompt goes back in the hat.
  - Every result records the time in the round log.
- **Scores tab:** per team: points, rounds (finished attempts: got or missed), picks (every pull, including passes), prompts written and prompts left. Plus the round log.
- **Save state:** everything saves to `localStorage` under `charadeDojo.v1`. A refresh keeps the game. A running timer across a refresh restarts from the reload.
- **New Game:** clears everything after a confirm.

## Rules

- Passwords are a light lock only. Hashed with a simple, non-secure hash so the team prompts are hidden from casual browsing. Anyone who inspects the page can get around them.
- Unlocked state lives in memory only. A refresh re-locks the teams.
- Points: 1 per "Got it", 0 otherwise. Timing is recorded but does not affect points.
- Team's own prompts are never drawn by that team.

## Code map (`index.html`)

- `state`: `teams` (`{id, name, hash, prompts: [{id, text, used}]}`), `scores`, `picks`, `rounds`, `log`, `current`.
- `ui`: current tab, unlocked teams, acting team. Not saved.
- Setup: `setupView`, `createTeam`, `unlock`, `lockTeam`, `addPrompt`, `removePrompt`.
- Play: `playView`, `poolFor`, `setActor`, `pull`, `result`. `current.phase` is `pulling`, then `acting`.
- Scores: `scoresView`.
- `render()` re-draws the page from `state` and restarts the timer tick.
- Art: `NINJA` and `HAT` SVG strings.

## Working on this repo

- Open `index.html` in a browser to test. No install.
- Keep the Setup, Play and Scores rules in sync with this file. If you change a rule, change both.
- Default branch: `main`. Push there directly, no pull requests unless asked.
- Commit messages: no model names.
