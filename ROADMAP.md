# Roadmap

Each stage has checkpoints. A checkpoint is done when it runs. Commit after each one.

---

## Stage 1: ASCII CLI

The world printed with characters; type a direction and press Enter to move.

**Python to learn:** strings, lists, `for` loops, `if`/`elif`/`else`, `while` loops, functions,
importing your own files.

- [ ] **1.1 A world exists.** `world.py` stores a map (e.g. a list of strings using `#` walls,
      `.` floor). `ascii_cli.py` imports it and prints it.
- [ ] **1.2 A player exists.** The player has a position (row, column). The frontend draws
      `@` at that spot. *Question to answer first: is the `@` stored in the map, or drawn on top?*
- [ ] **1.3 Moving.** Read `w`/`a`/`s`/`d` with `input()` and move the player. Loop forever
      until the player types `q`.
- [ ] **1.4 Walls are solid.** The backend refuses moves into `#`.
- [ ] **1.5 Clean split.** Movement logic lives in `player.py` as functions. `ascii_cli.py` only
      reads input, calls the backend, and prints. Check: no `print`/`input` in backend files.
- [ ] **1.6 Something to find.** Add items or tiles that do something when stepped on
      (a key, a door, water that blocks you).

## Stage 2: TUI

Same game, full-screen terminal, instant keypresses, colors.

**Python to learn:** `curses`, game loops, classes (`class World`, `class Player`).

- [ ] **2.1** Draw the map full-screen with `curses`; quit with `q`.
- [ ] **2.2** Move with arrow keys, no Enter needed.
- [ ] **2.3** Colors per tile type; a status bar showing position and items.
- [ ] **2.4** Refactor the backend into classes. Make sure `ascii_cli.py` still works:
      that proves the split is real.
- [ ] **2.5** Load maps from text files instead of hard-coding them.

## Stage 3: 2D GUI

The world as tiles/sprites in a real window.

**Python to learn:** virtual environments and `pip`, `pygame`, event loops, frame rate,
images and coordinates.

- [ ] **3.1** Set up `.venv`, install `pygame`, open an empty window.
- [ ] **3.2** Draw each tile as a colored square.
- [ ] **3.3** Keyboard movement using the same backend.
- [ ] **3.4** Smooth movement / animation between tiles.
- [ ] **3.5** Sprites (images) instead of squares; a camera that follows the player on
      large maps.

## Stage 4: Low-poly 3D

Walk around the same world in 3D.

**Python to learn:** `ursina`, 3D coordinates (x, y, z), entities, lighting.

- [ ] **4.1** Open a 3D scene with a ground plane and a first-person camera.
- [ ] **4.2** Build the map: every `#` becomes a cube, every `.` becomes floor.
- [ ] **4.3** Player movement goes through the backend (walls are solid in 3D too).
- [ ] **4.4** Low-poly look: flat-shaded models, simple trees/rocks, a sky.
- [ ] **4.5** Day/night cycle driven by an in-game clock.

## Stage 5: Real-world APIs

The world reacts to the real world.

**Python to learn:** HTTP requests, JSON, error handling (`try`/`except`), caching, keeping
API keys out of the code.

- [ ] **5.1** `apis.py` fetches the current weather for a location (e.g. Open-Meteo, no key
      needed) and returns it as plain data.
- [ ] **5.2** Weather appears in the game: rain in the 3D world, a status line in the TUI.
- [ ] **5.3** Real sunrise/sunset drives the day/night cycle.
- [ ] **5.4** The game still runs offline (falls back gracefully when the API fails).
- [ ] **5.5** Stretch: generate terrain or landmarks from real map data.
