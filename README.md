# The Astronomer's Study

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/jiazhenqian11-lab/astronomers-study/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/jiazhenqian11-lab/astronomers-study/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

An original point-and-click escape room game, built for the make.fun bounty
"Make the best escape room game". One candlelit Victorian observatory study,
one locked door, three locks between you and the dawn.

## How to play

Open `game/index.html` in a desktop browser (or serve the folder with
`node serve.ts` and visit http://localhost:8080). No network, no assets:
every pixel is Canvas 2D, every sound is synthesised with WebAudio.

- **Click** objects in the room to search and examine them; hover shows a label.
- Collected items appear in the **inventory bar**; click an item to select it,
  click the torn note to re-read it.
- **Hint** button (or `H`) gives a nudge; `↺` restarts. The safe keypad accepts
  mouse clicks and number keys; `Esc` steps back.
- Three **moon coins** are hidden around the room for collectors.

## The puzzle chain (spoilers)

1. Slide the top star atlas on the desk aside — a **brass key** hides beneath it.
2. Unlock the **desk drawer** and read the torn note: the safe combination is
   the year the comet came, hanging on the wall in plain sight.
3. The painting's plaque reads **1887** — enter it on the safe **keypad**.
4. Take the **iron key** from the safe and open the padlocked study door.

## Layout

- `game/index.html` — the whole game (static, offline).
- `main.ts` + `vendor/makefun-game.ts` — the make.fun kit entrypoint: copies
  `game/` and `screenshots/` to `/output` and writes `dossier.json`.
- `screenshots/` — real renders of the game (title, room, keypad, escape).
- `shots.json` — the `?shot=` states used to take them.

Run the entrypoint locally with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
(Node 22.18+).
