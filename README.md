# MeanChess
Discrete, dishonourable, and semi-automatic Lichess cheat engine. Especially optimized for blitz and bullet games.

I wrote this on a whim in high school. Check out [zonalraid45's](https://github.com/zonalraid45/mean-chess) fork that's easier to work with.

## Install
- `meanChess.js` is a Tampermonkey userscript.
- `chess_server.py` is a Flask server using `python-chess`.

### Local backend setup
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Install Stockfish (example paths):
   - Linux: `/usr/games/stockfish`
   - macOS (Homebrew): `/opt/homebrew/bin/stockfish`
   - Windows: full path to `stockfish.exe`
3. Export the engine path (optional if `stockfish` is already on your `PATH`):
   ```bash
   export STOCKFISH_PATH=/usr/games/stockfish
   ```
4. Run server:
   ```bash
   python chess_server.py
   ```

## Usage
The control panel will appear at the bottom during a Lichess game. MeanChess supports **Discrete mode**:
- green arrow = best move
- blue arrow = decent but not always best move

You can also click **Get move** for a one-time best move.

MeanChess does not work when playing anonymously.

## Depth recommendation ("depth thing")
In this project, the depth value is actually **analysis time in seconds** (not fixed ply depth).

Higher value = stronger move quality, but slower response.

| Gamemode | Suggested value |
| ------:| -----------:|
| Bullet       | `0.1` |
| Blitz        | `1` |
| `>=` Rapid   | `3+` |

If your position updates slowly, lower the value. If you want stronger moves and have time, raise it.

## GitHub Actions workflow
This repo now includes a workflow at `.github/workflows/ci-stockfish.yml` that:
1. Installs Stockfish on Ubuntu runner
2. Installs Python dependencies
3. Runs a quick backend check that calls `get_best_move`

You can run it manually from **Actions → MeanChess backend check → Run workflow**, or let it run on push/PR for backend changes.

## Bugs
1. May stop working when making many premoves in succession. Solution: Press "Stop" followed by "Start Cheat".
2. Arrows may not have arrowheads. Solution: Draw an arrow.
3. The first suggestion might show best move for opponent. This only happens once.

The mentioned bugs occur in Chrome, and I have yet to see 1 and 2 in Firefox and Firefox forks.

## Demo
[mean-chess-demo.webm](https://github.com/sanglantes/mean-chess/assets/101125878/942a80c3-8ea4-4c80-91e6-7f7392106fe3)
