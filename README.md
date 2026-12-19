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

## Download

No public build yet. The installer will appear on the [Releases](../../releases) page.

## Requirements

- Windows x64
- Houdini 22.0.508 — each build is tied to one Houdini version

## Third-party components

| Component | Licence |
|---|---|
| [Open CASCADE Technology](https://dev.opencascade.org/) 8.0.1 | LGPL 2.1 with Open CASCADE exception |
| [PlaneGCS](https://github.com/FreeCAD/FreeCAD) (from FreeCAD) | LGPL 2.1 or later |
| [Eigen](https://eigen.tuxfamily.org/) | MPL 2.0 |

Houdini is a trademark of Side Effects Software Inc. This project is not affiliated with SideFX or Plasticity.