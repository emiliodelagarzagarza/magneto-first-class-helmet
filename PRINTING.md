# Printing & Assembly Guide

All STL coordinates are in millimeters. Each part is already laid flat on a seam, ready to slice.

## 1. Fit check

Print [`1-fit-test/brow-fit-ring.stl`](1-fit-test/brow-fit-ring.stl) at **100%** first.

- Its inside opening is about **184 × 217 mm**.
- Lower it over your head to brow level. Check the clearance at the sides, forehead and back.
- Leave room for any padding you plan to add.
- The ring checks only one cross-section. Jaw length and face clearance depend on the wearer.

If you need to resize, apply the **same uniform scale to every part**. Then check that the new sizes still fit your printer bed, with room for a brim.

## 2. Print the four parts

The parts are in [`2-print-parts/`](2-print-parts). Print each one as a separate job.

| Part | Size (X × Y × Z mm) |
|---|---|
| 01 · Upper front | 196 × 182 × 121 |
| 02 · Upper rear | 196 × 179 × 112 |
| 03 · Lower left | 150 × 186 × 110 |
| 04 · Lower right | 150 × 186 × 110 |

**Starting profile (0.4 mm nozzle)**
- 0.2 mm layers
- 3–4 perimeters
- Preview the supports under the raised crown blades, the brow and the inside overhangs.
- Add a brim if the thin edges lift.

## 3. Assemble

1. Dry-fit the **upper front** to the **upper rear**.
2. Join the two **lower sections** to the assembled upper shell. Left and right are from the wearer's point of view.
3. **Pins:** there are eight paired sockets, 2.25 mm wide and 6.4 mm deep on each side. Cut eight pieces of **1.75 mm filament**, each about **10 mm** long. If you changed the scale, test the new socket width and trim the pins to fit.
4. Use an adhesive that works with your filament. Seat the pins, line up the outside surfaces, and hold the seams together while the adhesive cures.
