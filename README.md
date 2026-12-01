# pseudo-game

A pseudo-game written entirely in Python, built in stages so the same world can be shown in
more and more advanced ways:

**ASCII in the terminal → full-screen TUI → 2D GUI window → low-poly 3D world → real-world data from APIs**

This is also a learning project: I'm learning Python by building it, one stage at a time.

## The core idea: one game, many frontends

The game is split into a **backend** (the world, its rules, its data) and **frontends** (the ways of
looking at and controlling it). Each new stage adds a new frontend. The backend stays the same.

```
        ┌─────────────── BACKEND (the game itself) ───────────────┐
        │  world.py   – the map, what's at each spot              │
        │  player.py  – where you are, moving around              │
        │  apis.py    – (later) real weather, time, places        │
        └──────────────────────────┬──────────────────────────────┘
                                   │ frontends ask: "what's the world like?"
                                   │ and tell it: "player moved north"
     ┌──────────────┬──────────────┼──────────────┬──────────────┐
  ascii_cli.py    tui.py        gui2d.py       world3d.py
  (print/input)   (curses)      (pygame)       (ursina)
```

### The one rule

> **Backend files never use `print()` or `input()`.**
> They only hold data and make decisions. Everything on screen comes from a frontend.

Following this rule means every frontend can use the backend without changing it.

## Stages

| # | Stage | Frontend file | Libraries | Status |
|---|-------|---------------|-----------|--------|
| 1 | ASCII CLI | `ascii_cli.py` | built-in only | 🚧 in progress |
| 2 | TUI | `tui.py` | `curses` (built-in) | ⬜ |
| 3 | 2D GUI | `gui2d.py` | `pygame` | ⬜ |
| 4 | Low-poly 3D | `world3d.py` | `ursina` | ⬜ |
| 5 | Real-world APIs | (all frontends) | `urllib` / `requests` | ⬜ |

See [ROADMAP.md](ROADMAP.md) for the steps and checkpoints in each stage.

## Running it

Requires Python 3.12+.

```sh
python3 ascii_cli.py
```

Stages 3 and later need third-party libraries, installed in a virtual environment:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install pygame ursina
```
