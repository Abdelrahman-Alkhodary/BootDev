# Asteroids (Boot.dev tutorial)

A small top-down Asteroids-style game implemented in Python using Pygame. This repository contains the code used in the Boot.dev tutorial series to demonstrate game loops, sprites, collisions, and simple logging.

## Summary

- Language: Python 3.12+
- Main dependency: pygame (pinned in `pyproject.toml`)
- Run: `python main.py`

Control the ship, avoid or split incoming asteroids, and try to survive as long as you can.

## Features

- Player ship with rotation and forward/backward movement
- Shooting with a cooldown
- Procedurally spawning asteroids that split when shot
- Simple logging of game state and events to JSON Lines files (`game_state.jsonl`, `game_events.jsonl`)

## Requirements

- Python 3.12 or newer
- pygame==2.6.1 (see `pyproject.toml`)

On many Linux machines you may also need the SDL dependencies for pygame installed via your package manager (for example `libsdl2` headers and runtime).

## Installation

1. Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Install the dependency from `pyproject.toml` (or install pygame directly):

```bash
python -m pip install -U pip
python -m pip install -e .
# or, if you prefer just the runtime dependency:
python -m pip install pygame==2.6.1
```

## Run the game

Start the game from the repository root:

```bash
python main.py
```

The game opens a Pygame window. Close the window or press the window manager's close button to quit.

## Controls

- A — rotate left
- D — rotate right
- W — move forward
- S — move backward
- SPACE — shoot

## Gameplay notes

- Asteroids spawn from the edges and drift across the screen.
- Hitting an asteroid with a shot will split it into smaller asteroids; the smallest asteroids are destroyed when shot.
- Colliding with an asteroid will log a `player_hit` event and exit the game.
- Game state snapshots are appended (once per second) to `game_state.jsonl` for a short period of time. Events (like `asteroid_shot`, `asteroid_split`, `player_hit`) are written to `game_events.jsonl`.

## Project structure

- `main.py` — Game entry point, loop, and high-level sprite groups
- `player.py` — Player ship implementation and controls
- `asteroid.py` — Asteroid sprite and split behavior
- `asteroidfield.py` — Spawns asteroids at the screen edges
- `shot.py` — Player shot projectile
- `circleshape.py` — Base circle-shaped sprite utilities (position, collision)
- `constants.py` — Tweakable gameplay constants (screen size, speeds, radii, cooldowns)
- `logger.py` — Simple JSONL logger for state snapshots and events
- `game_state.jsonl`, `game_events.jsonl` — runtime logs created by the game (not in source control)

## Configuration & tuning

You can change game behavior by editing `constants.py`. For example:

- `SCREEN_WIDTH`, `SCREEN_HEIGHT` — window size
- `PLAYER_SPEED`, `PLAYER_TURN_SPEED` — movement and rotation
- `ASTEROID_SPAWN_RATE_SECONDS` — how often asteroids appear

## Troubleshooting

- If the game fails with pygame import errors on Linux, ensure system packages for SDL are installed (for Ubuntu/Debian: `libsdl2-dev`, `libsdl2-image-dev`, etc.). Then reinstall pygame.
- If the window opens but input seems unresponsive, ensure the Pygame window has focus.

## Credits

This project is based on the Boot.dev tutorial exercises. The logger and file structure are included for debugging and demonstration.

## License

This repository contains tutorial code. Adjust or add a LICENSE file if you intend to redistribute or change the license.
