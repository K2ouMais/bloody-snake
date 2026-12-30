<p align="center">
  <img src="assets/BloodySnake.png" alt="Bloody Snake Logo" width="364">
</p>

# Bloody Snake

[![CI](https://github.com/K2ouMais/bloody-snake/actions/workflows/ci.yml/badge.svg)](https://github.com/K2ouMais/bloody-snake/actions/workflows/ci.yml)

A modern neon arcade snake game for the terminal, written in Blood.

- Smooth 60 fps interpolation on a sub-cell pixel canvas (`▀` half-blocks, truecolor)
- Two game modes: **Classic** (walls kill) and **Portal** (the edges are tunnels)
- Combo multiplier up to ×5, timed golden bonus, increasing speed
- Particles, screen shake, floating score popups, animated menu, and pixel-font logo
- Persistent best scores per mode
- Automatically growing playfield, row ruler, and compact HUD across the full terminal width

## Running

Requirements: Blood (tested with `0.0.28`), a terminal with Unicode half-blocks and ideally 24-bit color. The minimum is 58×22 cells; 100×30 or larger is recommended.

```sh
blood run
```

Or build and run directly:

```sh
blood build
./bloody_snake
```

## Controls

| Key | Menu | Game |
|---|---|---|
| `←` `→` / `A` `D` / `Tab` | Switch mode | – |
| `↑` `↓` `←` `→` / `W` `A` `S` `D` | – | Steer (inputs are buffered) |
| `Enter` / `Space` | Start game | On the pause / game-over screen: resume or retry |
| `P` / `Esc` | – | Pause / resume |
| `R` | – | Restart immediately |
| `Q` | Quit game | Back to menu |
| `Ctrl+C` | Quit | Quit |

When the terminal loses focus, a running game pauses automatically.

## Playfield & Rows

The playfield is calculated from the current terminal size and uses the available space (2 columns × 1 row per tile, capped at 80×50 tiles):

| Terminal | Playfield |
|---|---|
| 58×22 (minimum) | 25×17 |
| 80×24 | 36×19 |
| 100×30 | 46×25 |
| 120×36 | 56×31 |

So you can spot the snake's row at a glance:

- A **row ruler** runs down the left side with 1-based numbers for every playfield row.
- The head row glows mint and gets the `▸` marker; the fruit row is pink with `·`, and the bonus row is gold with `◆`.
- Each playfield row is exactly one terminal row: alternating light/dark row bands, a clear bright top edge per row, and subtle vertical guides make the grid unambiguous.

Enlarging the terminal window during a running round immediately grows the playfield. When shrinking, the round is preserved as long as the snake and pickups fit; otherwise it restarts cleanly on the new field. If the window is too small (below 58×22), the game freezes and shows a resize hint.

## Rules & Scoring

- Each regular fruit awards `10 × Combo` points and grows the snake by one cell.
- Eating again within 4.5 seconds increases the combo multiplier up to ×5. When the timer expires, it drops back to ×1.
- Every fifth fruit spawns a golden bonus for 7 seconds: `50 × Combo` points, also with growth. The HUD shows its countdown.
- Speed starts at 150 ms per step and drops by 4 ms per fruit down to 62 ms.
- In **Classic**, touching a wall or colliding with your own body costs a life. In **Portal**, you reappear on the opposite side. You may move onto your own tail tip on the same move in which it moves away.

## High Scores

High scores and the last selected mode are stored in:

- `$XDG_DATA_HOME/bloody-snake/save.json`, if `XDG_DATA_HOME` is set,
- otherwise `~/.local/share/bloody-snake/save.json`.

Missing or damaged files are ignored and replaced with defaults.

## Development

```sh
blood check   # types, ownership, effects
blood test    # 34 logic, render, resize, input and persistence tests
blood lint    # style and soundness lints
```

Structure:

- `game.blood` – pure, deterministic game logic (snake, collisions, portal wrap, combo, bonus, speed, RNG, save codec)
- `app.blood` – app state, effect particles, transitions and high-score tracking
- `pixels.blood` – color/pixel primitives, capsule/orb/diamond renderers, 5×7 block font, half-block blitting
- `scene.blood` – dynamic playfield pixel scene with row bands and animated menu background
- `render.blood` – size-dependent layout, HUD, row ruler, menu, countdown, pause/game-over overlays, TUI canvas bridge
- `main.blood` – terminal loop, input mapping, focus pause and file persistence
- `game_tests.blood`, `render_tests.blood` – tests

## License

Bloody Snake is open source software licensed under the [MIT License](LICENSE).