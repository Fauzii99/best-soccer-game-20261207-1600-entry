# Pocket Soccer

[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/Fauzii99/best-soccer-game-20261207-1600-entry/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/Fauzii99/best-soccer-game-20261207-1600-entry/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

Built for the make.fun bounty: https://make.fun/bounty/best-soccer-game-20261207-1600

A complete 2D top-down soccer game, fully self-contained (no network, no libraries).
Harbour FC (blue, you) vs Ember Rovers (red, AI) — 5v5, 2:00 match, real ball physics.

## How to play

- **Move:** WASD or arrow keys — **Sprint:** Shift
- **Shoot:** Space (toward the opposing goal)
- **Pass / shoot toward cursor:** mouse click
- **Start:** Enter or click — **Restart after full time:** R

Score goals, watch the clock, and win before full time. After a goal there is a
kickoff reset; at 00:00 the full-time screen shows the result and R starts a new match.
Sounds (whistle, kick, goal cheer) are synthesized with WebAudio — no audio files.
The AI defends, chases the ball, and shoots when it gets close to your goal; your
goalkeeper tracks the ball along the goal line. The nearest blue outfield player to
the ball is the one you control (gold ring).

## Play it

```sh
node serve.ts
# open http://localhost:8080
```

Deterministic screenshot modes (used for the entry screenshots):

- `?shot=start&seed=1` — title screen
- `?shot=play&seed=1` — mid-match action, 1–0 at 01:12
- `?shot=end&seed=1` — full-time screen, 2–1

## Files

- `game/index.html` — the whole game (canvas, physics, AI, sounds)
- `screenshots/` — 1-start, 2-play, 3-end renders of the game
- `main.ts` — the make.fun entry program (copies game/ + screenshots/, writes dossier.json)

Entry for the [best soccer game bounty](https://make.fun/bounty/best-soccer-game-20261207-1600) — original game, art, sounds, and team names; no commercial game copied.
