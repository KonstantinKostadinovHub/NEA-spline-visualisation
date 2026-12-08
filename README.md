# Splines Playground

An interactive sandbox for building, reshaping and studying parametric curves. Place control points with the mouse, drag them around, and watch the curve, its derivatives and its curvature update in real time.

Built in C++ with [SFML](https://www.sfml-dev.org/) for rendering and [Dear ImGui](https://github.com/ocornut/imgui) (via [ImGui-SFML](https://github.com/SFML/imgui-sfml)) for the interface.

---

## Features

### Curve types

| Tool | Description |
| --- | --- |
| **Line** | A polyline through each point you place. |
| **Bézier Curve** | A single Bézier curve of any degree, evaluated by repeated linear interpolation (De Casteljau's algorithm). |
| **Bézier Spline** | A chain of cubic Bézier segments joined at knots. New segments get sensible control handles automatically, and moving a knot carries its handles along with it. |
| **Hermite Spline** | A cubic Hermite spline. Each knot has a tangent handle that sets the direction and speed of the curve through that point. |

### Analysis tools

The vertical bar on the left shows properties of the most recently edited curve:

- **First Derivative**: plots the velocity along the curve.
- **Second Derivative**: plots the acceleration along the curve.
- **Osculating Circle**: shows the radius of curvature along the curve.
- **Perpendiculars**: draws tangent and normal vectors along the path.
- **Control Point Graph**: shows how much each control point affects the curve.
- **Agent**: sends a sprite along the curve to show how it moves over time.

### Info cards

**Ctrl + click** any tool or analysis button to open an info card that explains the concept behind it.

---

## Controls

| Action | Input |
| --- | --- |
| Start the playground | Click the button in the middle of the menu |
| Select a curve tool | Click it in the top toolbar |
| Add a control point | Left click on empty canvas |
| Move a control point | Left click and drag |
| Mirror a Bézier handle across its knot | Hold **Left Shift** while dragging a handle |
| Delete a control point | Hold left click on a point, then right click |
| Toggle an analysis view | Click it in the left bar |
| Open an info card | **Ctrl** + click a tool or analysis button |

Switching to a different curve tool and clicking the canvas starts a new curve. The cursor's coordinates are shown in the bottom-right corner.

---

## Getting started

### Requirements

- Windows (x64)
- Visual Studio 2022 with the **Desktop development with C++** workload (platform toolset `v143`)

You don't need to install anything else. SFML 2.5.1 headers, libraries and DLLs and the ImGui sources are already in the repository.

### Build and run

1. Clone the repository:
   ```sh
   git clone https://github.com/KonstantinKostadinovHub/NEA-spline-visualisation
   ```
2. Open `NEA.sln` in Visual Studio.
3. Select the **x64** platform and either **Debug** or **Release**.
4. Press **F5** to build and run.

The application loads its assets from `img/` with relative paths, so it must run with the project root as the working directory. This is the default when you launch it from Visual Studio. If you run the `.exe` directly, copy the `img/` folder and the SFML `.dll` files next to it.

> The application opens as a 1920×1080 fullscreen window. Close it with **Alt + F4**.

---

## Project structure

```
NEA/
├── main.cpp                 Entry point
├── World.*                  Window, scene switching and global draw calls
├── Game.*                   Playground scene: owns the background, geometry and UI
├── Menu.*                   Start menu scene
├── Input.*                  Mouse and keyboard state
├── Config.*                 Shared configuration singleton
│
├── Shape.*                  Base class for every curve
├── Line.*                   Polyline
├── BezierCurve.*            Single Bézier curve of any degree
├── BezierSpline.*           Piecewise cubic Bézier spline
├── Hermite.*                Cubic Hermite spline
├── ControlPointArray.*      Control point storage helpers
├── GeometryManager.*        Creates, selects, edits and deletes shapes
│
├── Plotter.*                Derivative graphs, tangent vectors, control point graph
├── Agent.*                  Sprite that travels along a curve
│
├── PlaygroundUI.*           Top toolbar for choosing a curve tool
├── StatsUI.*                Left bar for choosing an analysis view
├── InfoCard.*               Explanation cards
├── Button.h                 ImGui image button wrapper
├── Background.*             Dotted grid background
├── defines.h                Enums, constants and maths helpers
│
├── img/                     Textures, UI icons and info cards
├── imgui/                   Dear ImGui and ImGui-SFML sources
├── include/  lib/           SFML 2.5.1 headers and libraries
└── NEA.sln                  Visual Studio solution
```

### How it fits together

- Every curve type inherits from `Shape`. A curve stores its control points, rebuilds its sampled points in `Recalculate()` whenever a point changes, and then works out derivatives and curvature for the analysis tools.
- `GeometryManager` turns mouse input into shape operations: adding, selecting, dragging and deleting points. It always tracks the most recently edited shape, which is the one the analysis tools use.
- `World` owns the `sf::RenderWindow` and switches between the `Menu` and `Game` scenes.

---

## Maths reference

- **Bézier curves**: built by repeatedly interpolating between neighbouring control points (De Casteljau).
- **Cubic Hermite**: for knots $p_0, p_1$ with tangents $m_0, m_1$:

  $$p(t) = (2t^3 - 3t^2 + 1)\,p_0 + (t^3 - 2t^2 + t)\,m_0 + (-2t^3 + 3t^2)\,p_1 + (t^3 - t^2)\,m_1$$

- **Curvature**: the osculating circle's radius is $1/\kappa$, where

  $$\kappa = \frac{|x'y'' - y'x''|}{(x'^2 + y'^2)^{3/2}}$$

---

## Acknowledgements

- [SFML](https://www.sfml-dev.org/): graphics, windowing and input
- [Dear ImGui](https://github.com/ocornut/imgui) and [ImGui-SFML](https://github.com/SFML/imgui-sfml): immediate-mode UI
