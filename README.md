<h1 align="center">Landau Solid Node</h1>

<p align="center">
  <b>Procedural CAD modelling inside Houdini</b><br>
  Exact solid bodies, a history you can rewire, and a clean mesh for your game engine.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20x64-blue">
  <img alt="Houdini" src="https://img.shields.io/badge/Houdini-22.0-orange">
  <img alt="Kernel" src="https://img.shields.io/badge/kernel-OpenCascade%208-green">
  <img alt="Status" src="https://img.shields.io/badge/status-in%20development-yellow">
</p>

<p align="center">
  <img src="img/plate-zebra.png" alt="A plate with 400 holes under Zebra analysis" width="100%">
</p>

## What it is

Landau Solid Node (LSN) adds real CAD solids to Houdini. Every operation is a native SOP node, so a model is an ordinary Houdini network: change a number upstream and everything downstream rebuilds.

- **Exact geometry.** Bodies are B-rep solids on the OpenCascade kernel, not polygons. Fillets stay fillets, holes stay round.
- **Direct modelling in the viewport.** Pick a face or an edge and drag: extrude, fillet, chamfer, move. Hotkeys follow Blender and Plasticity.
- **History as a node network.** Each step is one node. Insert a step in the middle, swap boolean operands, roll back.
- **Surface analysis.** Zebra, curvature and X-Ray shading, plus length, radius and continuity measurements.
- **VEX control.** Read faces and edges of a solid from VEX and drive operations with attributes.
- **Game-ready output.** Convert the final body to a mesh with per-fillet segment counts and UVs.
- **STEP exchange.** Import and export exact solids to work with Plasticity and other CAD programs.

## Gallery

| Zebra on a filleted body | Fillets driven by VEX |
|---|---|
| ![Zebra stripes on a rounded cube](img/fillet-zebra.png) | ![Fillet radius set from VEX by height](img/vex-fillet.png) |

## Tools

| Group | Nodes |
|---|---|
| Solids | Box, Cylinder, Sphere, Extrude, Revolve, Sweep, Pipe, Mirror |
| Edits | Boolean, Cut, Fillet, Chamfer, Shell, Offset Face, Draft, Delete Face, Project, Imprint |
| Curves and sketches | CAD Curve, Fillet, Offset, Trim, Bridge, sketch regions with constraints |
| Arrays | Rectangular, Radial, Copy to Points |
| Scripting | Topology, Tags, LSN Script |
| Output | Mesh, UV |
| Exchange | Import STEP, Export STEP |

## Download

Get the installer from the [Releases](../../releases) page: `LandauSolidNode-<version>-houdini22.0.508-win64.exe`.

This is an early development build. Expect rough edges; scenes made with it may need fixing in later versions.

## Requirements

- Windows x64
- Houdini 22.0.508 — each build is tied to one Houdini version

## Install

1. Close Houdini.
2. Run the installer. It needs no administrator rights and installs for the current user.
3. Start Houdini. The **Landau Solid Node** shelf appears; press **CAD Mode** on it or `Ctrl+Shift+C`.

The installer puts the plugin in the folder you choose and adds one file, `LandauSolidNode.json`, to `Documents\houdini22.0\packages`. Uninstall from Windows "Installed apps"; both are removed.

OpenCascade and PlaneGCS are installed as separate DLLs in `houdini\dso\lsn_deps` and can be replaced with your own builds of the same versions.

## Navigation and controls

### Camera

Camera navigation is standard Houdini: hold `Alt` (or `Space`) and drag with the left button to tumble, middle button to pan, right button to dolly; the mouse wheel zooms.

### CAD mode

`Ctrl+Shift+C` turns CAD mode on and off. While it is on, a command bar sits at the bottom of the viewport, and the keys below replace Houdini's viewport keys. When you turn the mode off, Houdini's own keys come back.

`Tab` in the viewport opens the command search: type a name in English or Russian, `Enter` runs the command.

The keys work in any keyboard layout. `Enter` in the viewport opens the handles of the current node.

### Selecting

With no tool active you are in **LSN Select**.

| Action | Result |
|---|---|
| Move the mouse | The part under the cursor gets a white outline |
| Click a part | Select the whole part: blue outline and move arrows |
| Click the selected part again | Select its face or edge under the cursor |
| Double click | Select the whole part |
| `Shift`+click / `Ctrl`+click | Add / remove |
| Buttons at the top of the viewport | Choose what can be picked: edges, faces, bodies |
| Drag on empty space | Box select: left to right takes what is fully inside, right to left takes what is touched |
| `L` | Switch box to lasso |
| `2` `3` `4` `5` | The same buttons from the keyboard: edges / faces / bodies / everything |
| `Ctrl`+`2`…`4` | Convert the selection (edge → its faces, faces → body, …) |
| `V` | Visible only / through the body; in X-Ray (`Alt+Z`) hidden edges and faces can be picked |
| `Esc`, right click or a click on empty space | Clear the selection, also in the scene tree |
| `Delete` | Delete the selected body, face, fillet or chamfer |

### Direct editing

Select and drag — no tool has to be started first.

| Selected | Handle | Drag |
|---|---|---|
| Parts | Move arrows | Move all selected parts together |
| Edges | Blue dot on the edge | Outward — fillet; through zero — chamfer |
| Faces | Dot on the face normal | Push or pull the face |
| An existing fillet or chamfer | Its size dot | Change the size of that same step |

While dragging: type a number for an exact size, `D` — fillet, `C` — chamfer. Release, then right click or `Enter` to accept, `Esc` to cancel. `Ctrl+Z` removes the whole step. The mouse pointer is hidden while a handle is dragged, so the handle stays under your hand.

### Tool keys (CAD mode)

| Key | Tool |
|---|---|
| `K` | Sketch |
| `P` | Profile |
| `E` | Extrude |
| `H` | Hole |
| `F` / `Shift+F` | Fillet / Chamfer |
| `Q` / `W` / `Shift+E` | Boolean union / subtract / intersect: select the base body, then the tool bodies, then press the key |
| `T` / `Shift+T` | Boolean: keep the tool bodies / swap base and tool |
| `G` / `R` / `S` | Move / Rotate / Scale |
| `C` | Radial menu |
| `Alt+Z` | X-Ray |

Inside a tool: `Enter` or right click accepts, `Esc` cancels.

### Move, rotate, scale

Press `G`, `R` or `S`; every selected part follows the mouse, in one undo step. Left click, right click or `Enter` accepts, `Esc` cancels. With several parts in the scene and nothing selected, LSN asks you to pick one.

| Key | Action |
|---|---|
| `X` `Y` `Z` | Lock to an axis; press again to switch world → local → free |
| `Shift`+`X` `Y` `Z` | Lock to the plane without that axis |
| Digits | Exact value, for example `G` `X` `2.5` `Enter` |
| `Ctrl` | Snap in steps |
| `Shift` | Fine movement |

### Drawing shapes

The command bar has two box buttons: **Box from corner** and **Box from centre**. The same choice is in the box tool's panel (By corners / From centre / Cube).

### STEP import and export

Put the mouse over the viewport, press `Tab` and type `import` or `export`.

- **Import STEP** asks for a `.step` / `.stp` file. Every solid becomes a separate body in its place, with its name; sizes follow the units of the file (1 Houdini unit = 1 m).
- **Export STEP** opens a window: the file, the whole scene or the selected parts, the up axis, units and scale. It shows the final size before you write.
- **Up axis.** Z by default for both, as in Plasticity and most CAD programs, so parts stand upright. If an imported part lies on its side, set **Up Axis in File** of the import node to Y.

## Known limitations

- STEP: colours, layers, materials, dimensions and the assembly tree are not read or written. Curves and polygons are not written.
- No surface tools (Patch, Loft, Thicken) yet.
- Filleting several hundred edges at once takes seconds; the interface waits for it.
- In a four-view layout, part of the blue outline may turn black in the Front view while a part is moved.
- Orbiting very heavy bodies in CAD mode is slower than in plain Houdini.
- After typing a value into a parameter field, click in the viewport before pressing `Ctrl+Z`; until then the field may keep the key.
- At 150 % interface scale the right end of the history timeline may be cut off.

## Third-party components

| Component | Licence |
|---|---|
| [Open CASCADE Technology](https://dev.opencascade.org/) 8.0.1 | LGPL 2.1 with Open CASCADE exception |
| [PlaneGCS](https://github.com/FreeCAD/FreeCAD) (from FreeCAD) | LGPL 2.1 or later |
| [Eigen](https://eigen.tuxfamily.org/) | MPL 2.0 |
| [FreeType](https://freetype.org/) | FreeType License |
| [zlib](https://zlib.net/), [bzip2](https://sourceware.org/bzip2/), [Brotli](https://github.com/google/brotli) | zlib, bzip2, MIT |

Houdini is a trademark of Side Effects Software Inc. This project is not affiliated with SideFX or Plasticity.