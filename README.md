# Awesome-Repo

A multi-project collection of small standalone web apps and games. No build step required.

## Projects

| Project | Description | Entry Point |
| --- | --- | --- |
| [**Megacity Weather**](megacity-weather/) | Live weather dashboard for the world's five most populated cities using the keyless Open-Meteo API. | [`megacity-weather/index.html`](megacity-weather/index.html) |
| [**HAIRPIN // Top-Down Drift**](hairpin-drift/) | Tactile top-down touge drifting game with 240 Hz physics, procedural Web Audio SFX, tire marks, and ghost replay. | [`hairpin-drift/index.html`](hairpin-drift/index.html) |

## Repository Structure

```text
Awesome-Repo/
├── index.html              # Project hub landing page
├── README.md
├── megacity-weather/       # Live weather web app
│   ├── README.md
│   ├── index.html
│   ├── app.js
│   ├── style.css
│   ├── megacity-weather.html
│   └── preview.png
└── hairpin-drift/          # Top-down drifting game
    ├── README.md
    └── index.html
```

## Run Locally

Serve the repository root with any static HTTP server to browse all projects from the hub page:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000` (or open any project's `index.html` directly).
