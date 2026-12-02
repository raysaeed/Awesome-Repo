# HAIRPIN // Top-Down Drift

A tactile top-down drifting game set on **Mt. Kurobe · Hairpin 01** — a single tight mountain switchback with 240 Hz fixed-timestep physics, interpolated rendering, procedural Web Audio SFX, persistent tire marks, ghost replay, and configurable FPS caps.

## Controls

| Key | Action |
| --- | --- |
| `W` / `↑` | Gas |
| `S` / `↓` | Brake / Reverse |
| `A` `D` / `←` `→` | Steer |
| `Space` | Handbrake |
| `R` / `Enter` | Reset run |
| `M` | Toggle sound effects |
| `G` | Toggle best-run ghost |
| `C` | Clear tire marks |

Touch controls appear automatically on touch devices.

## Scoring & Bonuses

- **Drift combo**: Hold slip angle through the hairpin to build score and multiplier (up to `×4.0`).
- **Apex Clip (`+300`)**: Clip the inner curb through the apex.
- **Outer Zone (`+350`)**: Sweep the rear wide through the exit clipping zone.
- **Wall Kiss (`+400`)**: Tap the outer guardrail with the rear while drifting.

## Run it

Open [`index.html`](index.html) directly in a browser or serve the folder with any static server:

```sh
python3 -m http.server 8000
```
