# Isometric Tactics — Estrategia Táctica 2D por Turnos (Godot 3.6)

[English](README.md) | [Español](README.es.md)

[![Jugar Demo Web](https://img.shields.io/badge/▶_Jugar_Demo_Web-nicorueda.dev-ff4f4f?style=for-the-badge)](https://nicorueda.dev/juegos/isometric/)

[![Godot](https://img.shields.io/badge/Godot-3.6-blue?logo=godot-engine)](https://godotengine.org/)
[![GDScript](https://img.shields.io/badge/Lenguaje-GDScript-478CBF)](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/)
[![Estado](https://img.shields.io/badge/Estado-Demo_Jugable-brightgreen)](https://nicorueda.dev/juegos/isometric/)
[![Licencia](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[![Vista previa de Isometric Tactics](docs/preview.gif)](https://nicorueda.dev/juegos/isometric/)

> **Demo HTML5 jugable en el navegador:** [https://nicorueda.dev/juegos/isometric/](https://nicorueda.dev/juegos/isometric/)

Juego táctico por turnos para dos jugadores en un tablero isométrico de 8×8 desarrollado en **Godot Engine 3.6** con **GDScript**. Incluye rejilla isométrica propia, búsqueda de caminos con `AStar2D`, habilidades definidas como datos y gestión del orden de turnos.

---

## Características

- **Grid isométrico (`grid.gd`, `Grid_father.gd`, `getCell.gd`)** — Tablero isométrico de 8×8, conversión de coordenadas y control de ocupación por casilla
- **Pathfinding con AStar2D y rangos (`ranges.gd`)** — Cálculo de caminos óptimos y resaltado de casillas alcanzables
- **Combate por turnos (`gameController.gd`, `actor.gd`, `pawn.gd`)** — Gestión de turnos y actores para partidas tácticas entre dos jugadores
- **Sistema de habilidades (`Script/Habilities/`)** — Clases base extensibles de habilidades en GDScript
- **HUD y cámara (`hudController.gd`, `player_hud_cointroller.gd`)** — Interfaz de acciones, feedback de unidades y zoom con la rueda del ratón

---

## Estructura del Proyecto

```text
G.Isometric/
├── Escena/          # Escenas de Godot (tablero, HUD, unidades, menús)
├── Script/          # Núcleo de juego en GDScript (grid, actores, pathfinding, turnos)
│   └── Habilities/  # Scripts de habilidades extensibles
├── Sprite/          # Spritesheets en pixel art y recursos gráficos
├── fuentes/         # Fuentes tipográficas personalizadas
├── PDF/             # Documentación de diseño
├── Explicacion/     # Notas de arquitectura y explicaciones
├── docs/            # Media de vista previa para el README
├── project.godot    # Punto de entrada del proyecto Godot 3.6
└── LICENSE          # Licencia MIT
```

---

## Controles

| Input | Acción |
|---|---|
| Click Izquierdo | Seleccionar unidad / confirmar casilla u objetivo |
| Rueda del ratón | Zoom in / out |
| Escape | Pausar |

---

## Inicio Rápido

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/NicoRuedaA/G.Isometric.git
   ```
2. Abrir **Godot Engine 3.6** → **Importar** → seleccionar `project.godot`.
3. Pulsar **Play (F5)** o jugar directamente en el navegador en [nicorueda.dev/juegos/isometric](https://nicorueda.dev/juegos/isometric/).

---

## Licencia

Distribuido bajo la [Licencia MIT](LICENSE).

Desarrollado por [Nico Rueda](https://github.com/NicoRuedaA)
