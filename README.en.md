# Museum Heist

[Español](README.md) · **English** · [简体中文](README.zh-Hans.md)

A desktop stealth game developed as an academic project. Collect artifacts and reach the exit before you run out of time or moves, while avoiding cameras and guards.

## Run locally

Install Python and put a C++17-capable `g++` on your PATH. Run these commands from the repository root. The game compiles the C++ engine on startup and opens a desktop window.

```sh
python -m pip install -r requirements.txt
python game/ui/main.py
```

## How to play

| Key | Action |
| --- | --- |
| `1`, `2`, `3` | Choose a difficulty |
| `Enter` | Start |
| `WASD` or arrow keys | Move |
| `H` / `B` | Open the tutorial / go back |
| `R` | Restart |
| `M` | Return to the menu |

A wall collision raises the alarm. Stepping into a monitored area ends the run. Difficulty changes the board size, alarm limit, move budget, and timer.

## Architecture and documentation

Pygame renders the map and controls. The C++ engine resolves movement, surveillance, alarms, and score. Both sides exchange state as JSON. Python algorithms use the new state to suggest routes and artifacts.

[Game documentation](docs/README_DOCS.md) · [Academic poster](docs/Museum_Heist_Academic_Poster.pdf) · [Technical report](docs/Museum_Heist_Technical_Report_11.pdf) · [MIT license](LICENSE)
