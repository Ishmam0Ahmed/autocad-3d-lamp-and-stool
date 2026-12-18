# 3D Lamp and Stool, Modeled in AutoCAD

[![AutoCAD](https://img.shields.io/badge/AutoCAD-3D%20solid%20modeling-E51050)](model/Lamp_and_Stool.dwg)
[![Format](https://img.shields.io/badge/DWG-AutoCAD%202018%2B-555555)](model/Lamp_and_Stool.dwg)
[![Course](https://img.shields.io/badge/CSE200-Computer%20Aided%20Engineering%20Drawing-1f6feb)](docs/CSE200_Project_Report.pdf)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

A table lamp and a wooden stool, built as 3D solids in AutoCAD from dimensioned specifications, assembled, and rendered with materials. Course project for **CSE200 Computer Aided Engineering Drawing** at East West University (Fall 2024).

### ▶️ [View the project page](https://ishmam0ahmed.github.io/autocad-3d-lamp-and-stool/)

<p align="center">
  <img src="assets/lamp_and_stool_render.jpg" width="85%" alt="Rendered AutoCAD model of a table lamp with a dark fabric shade and turned wooden stem, next to a wooden stool with a round top and tapered legs"/>
  <br><sub>Final render from AutoCAD, with fabric and wood materials applied.</sub>
</p>

## What this project shows

- **2D profiles to 3D solids:** sketching with `LINE`, `CIRCLE` and rectangles, turning the sketches into `REGION`s, then building solids with `EXTRUDE` and `REVOLVE`
- **Boolean solid modeling:** `SUBTRACT` to cut the cross-shaped opening out of the stool top and `UNION` to join the finished parts
- **Working in 3D space:** `ROTATE3D` to tilt the stool legs to 84° and position them symmetrically under the top
- **Shells with wall thickness:** `OFFSET` to give the lampshade a 10-unit wall before revolving it into a hollow shade
- **Materials and rendering:** wood and fabric textures from the Materials panel and a final rendered view
- **Working to a specification:** every part built to the dimensions below

## The models

### Table lamp

The lamp has three parts: a round base plate, a turned stem with rounded sections, and a hollow conical shade.

| Part | Dimensions (drawing units) | How it was built |
|---|---|---|
| Whole lamp | Total height 190, base width 100 | Assembled from the three parts below |
| Base plate | Ø100 circle, 15 thick, R20 curved edges | Circle extruded to a 15-unit solid |
| Stem | R15 rounded sections, central section 95 high | Two overlapping R15 circles plus a vertical rectangular section, made into a region and extruded |
| Lampshade | Height 75, widths of 60 and 80, 60° side angle, 10-unit wall | Trapezoid profile drawn with `LINE`, offset inward by 10 for the wall, then made into a region and revolved into a hollow shade |

### Stool

The stool has a round top with a cross-shaped cut-out, supported by angled legs that taper towards the top.

| Part | Dimensions (drawing units) | How it was built |
|---|---|---|
| Top plate | Radius 146.7, cross-shaped cut-out with 30 × 30 arms | Circle minus two crossing rectangles (`SUBTRACT`), then extruded for thickness |
| Legs | Height 360, 84° from horizontal, 60 thick at the base and narrowing towards the top, top cut-out 100 wide × 56.7 deep | Tapered leg profile extruded, then tilted with `ROTATE3D` |
| Assembly | Legs placed symmetrically under the top | Parts joined with `UNION` |

**Finishing:** wood textures on the stool, and a fabric texture for the lamp, applied from the Materials panel before rendering.

The full write-up, with the construction steps for each part, is in the [project report (PDF)](docs/CSE200_Project_Report.pdf).

## Opening the model

The drawing is saved in the **AutoCAD 2018 DWG format**, so it opens in AutoCAD 2018 or any later version.

No AutoCAD? Either of Autodesk's free viewers will do:

- **[Autodesk Viewer](https://viewer.autodesk.com/)** runs in a web browser: upload `model/Lamp_and_Stool.dwg` and orbit around the model.
- **DWG TrueView** is Autodesk's free desktop viewer for Windows.

In AutoCAD, switch to a 3D view (for example **SE Isometric** from the ViewCube) and the **Realistic** visual style to see the solids with their materials.

## Repository structure

```text
autocad-3d-lamp-and-stool/
├── model/
│   └── Lamp_and_Stool.dwg          # the AutoCAD drawing with both 3D models
├── docs/
│   └── CSE200_Project_Report.pdf   # project report: dimensions and construction steps
├── assets/
│   └── lamp_and_stool_render.jpg   # rendered image used above
├── index.html                      # project page (GitHub Pages)
├── LICENSE
└── README.md
```

## Team

| Name | Contribution |
|---|---|
| [Ishmam Ahmed](https://github.com/Ishmam0Ahmed) | 50% |
| Hasnat Abdullah | 50% |

Course: **CSE200 Computer Aided Engineering Drawing**, Department of Computer Science and Engineering, East West University, Dhaka. Fall 2024, Section 07, taught by MD. Mafiul Hasan Matin. Submitted on 22 January 2025.

*The student ID numbers on the report's cover page have been blacked out in this public copy.*

## License

The model, render and report are shared under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE). You may reuse and adapt them if you credit the authors.
