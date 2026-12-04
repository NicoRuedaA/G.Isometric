# Isometric Tactics — 2D Turn-Based Strategy (Godot 3.6)

[English](README.md) | [Español](README.es.md)

[![Play Live Demo](https://img.shields.io/badge/▶_Play_Web_Demo-nicorueda.dev-ff4f4f?style=for-the-badge)](https://nicorueda.dev/juegos/isometric/)

[![Godot](https://img.shields.io/badge/Godot-3.6-blue?logo=godot-engine)](https://godotengine.org/)
[![GDScript](https://img.shields.io/badge/Language-GDScript-478CBF)](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/)
[![Status](https://img.shields.io/badge/Status-Playable_Demo-brightgreen)](https://nicorueda.dev/juegos/isometric/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[![Isometric Tactics Preview](docs/preview.gif)](https://nicorueda.dev/juegos/isometric/)

> **Playable HTML5 Demo:** [https://nicorueda.dev/juegos/isometric/](https://nicorueda.dev/juegos/isometric/)

A two-player turn-based tactical strategy game on an 8×8 isometric board built with **Godot Engine 3.6** and **GDScript**. Features a custom isometric grid, `AStar2D` pathfinding, data-driven abilities, and turn-order resolution.

---

## Features

- **Isometric Grid (`grid.gd`, `Grid_father.gd`, `getCell.gd`)** — 8×8 isometric tilemap, coordinate conversion, and tile occupancy tracking
- **AStar2D Pathfinding & Range Highlighting (`ranges.gd`)** — Shortest-path movement calculation and reachable-tile previews
- **Turn-Based Combat (`gameController.gd`, `actor.gd`, `pawn.gd`)** — Initiative / turn-order management for two-player tactical matches
- **Extensible Ability System (`Script/Habilities/`)** — Data-driven ability base classes and tactical skill execution
- **HUD & Camera Controls (`hudController.gd`, `player_hud_cointroller.gd`)** — Action HUD, unit state feedback, and mouse-wheel zoom

---

## Project Structure

```text
G.Isometric/
├── Escena/          # Godot scenes (board, HUD, units, menus)
├── Script/          # GDScript gameplay core (grid, actors, pathfinding, turns)
│   └── Habilities/  # Extensible ability scripts
├── Sprite/          # Pixel-art spritesheets and graphic assets
├── fuentes/         # Custom UI fonts
├── PDF/             # Game design documentation
├── Explicacion/     # Architecture notes and diagrams
├── docs/            # README preview media
├── project.godot    # Godot 3.6 project entry point
└── LICENSE          # MIT License
```

---

## Controls

| Input | Action |
|---|---|
| Left Click | Select unit / confirm tile or target |
| Mouse Wheel | Zoom in / out |
| Escape | Pause |

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/NicoRuedaA/G.Isometric.git
   ```
2. Open **Godot Engine 3.6** → **Import** → select `project.godot`.
3. Press **Play (F5)** to launch the game, or play directly in the browser at [nicorueda.dev/juegos/isometric](https://nicorueda.dev/juegos/isometric/).

---

## License

Distributed under the [MIT License](LICENSE).

Developed by [Nico Rueda](https://github.com/NicoRuedaA)
