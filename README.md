# Magneto's Helmet — X-Men: First Class (3D Print)

![Magneto First Class helmet render](images/preview.jpg)

A wearable, fan-made 3D model of Magneto's helmet from *X-Men: First Class*, split into four parts that fit on a standard printer bed.

> **Tip:** Click any `.stl` link below. GitHub opens it in an interactive 3D viewer (drag to rotate, scroll to zoom).

## How to use this repo

Follow the folders in order:

| Step | Folder | What's inside |
|---|---|---|
| 1 | [`1-fit-test/`](1-fit-test) | [Brow fit ring](1-fit-test/brow-fit-ring.stl). Print this first to check the size |
| 2 | [`2-print-parts/`](2-print-parts) | The four helmet pieces you actually print |
| 3 | [`3-full-model/`](3-full-model) | The whole helmet as one piece, for viewing or rendering |

### Print parts

| Part | View in 3D | Size (X × Y × Z mm) |
|---|---|---|
| 01 · Upper front | [01-upper-front.stl](2-print-parts/01-upper-front.stl) | 196 × 182 × 121 |
| 02 · Upper rear | [02-upper-rear.stl](2-print-parts/02-upper-rear.stl) | 196 × 179 × 112 |
| 03 · Lower left | [03-lower-left.stl](2-print-parts/03-lower-left.stl) | 150 × 186 × 110 |
| 04 · Lower right | [04-lower-right.stl](2-print-parts/04-lower-right.stl) | 150 × 186 × 110 |

### Full model

- [magneto-helmet-full.stl](3-full-model/magneto-helmet-full.stl): single-piece mesh (mm)
- [magneto-helmet-full.glb](3-full-model/magneto-helmet-full.glb): colored model for Blender, web viewers, etc.

## Quick start

1. **Fit check.** Print the brow fit ring at 100%. Its inside opening is about 184 × 217 mm. Lower it to brow level and check the clearance.
2. **Scale (if needed).** Apply the *same* uniform scale to every part.
3. **Print.** Use a 0.4 mm nozzle, 0.2 mm layers and 3–4 perimeters. Add supports under the crown blades and brow.
4. **Assemble.** Join the parts with eight ~10 mm pins cut from 1.75 mm filament, plus glue.

Full instructions: **[PRINTING.md](PRINTING.md)**

## Repo layout

```
├── 1-fit-test/
│   └── brow-fit-ring.stl
├── 2-print-parts/
│   ├── 01-upper-front.stl
│   ├── 02-upper-rear.stl
│   ├── 03-lower-left.stl
│   └── 04-lower-right.stl
├── 3-full-model/
│   ├── magneto-helmet-full.stl
│   └── magneto-helmet-full.glb
├── images/
│   └── preview.jpg
├── PRINTING.md
└── README.md
```

---

*Fan-made model for personal use. Not affiliated with or endorsed by Marvel or 20th Century Studios.*
