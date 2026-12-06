# Magnetic Skate Fidget

A palm-sized fidget toy designed in Fusion 360 and 3D printed: a skateboard slides along a dovetail rail on a funbox-shaped base and snaps onto three magnetic detents.

<p align="center">
  <img src="images/fusion-model.png" alt="Fusion 360 model: the board on its base" width="58%">
  <img src="images/dovetail-rail.png" alt="End view showing the dovetail rail" width="40%">
</p>
<p align="center"><sub>Left: Fusion 360 model of the board on the base. Right: end view of the dovetail rail that keeps the board from lifting.</sub></p>

## How it works

- The board, with a kick at each end, slides on a dovetail rail built into the base.
- Four Ø10 × 3 mm neodymium magnets (one in the board, three in the base) create three detents spaced 15 mm apart, over a 30 mm stroke.
- A small pin in the board runs in a groove of the rail to limit the stroke; the dovetail profile stops the board from lifting off.

## Design

- Modeled in Fusion 360 with named, fully constrained sketches driven by user parameters
- Tools used: parameters and timeline, section analysis, interference check, mirror, rectangular pattern, offset planes
- Main design iterations:
  - over-constrained sketches cleaned up
  - interference between the slider and the rail removed
  - rail turned into a dovetail so the board can no longer lift
  - magnet pockets added to the base after they were first left out

## Fabrication

| | |
|---|---|
| Process | FDM 3D printing, Prusa MK4, PrusaSlicer |
| Material | PLA (base and board), PETG (pin tests) |
| Print | about 15 g and 30 min (slicer estimate) |
| Magnets | embedded during print pauses at 4.00 mm (board) and 5.60 mm (base) |
| Pin | a range of pins printed lying flat, Ø1.0 to 1.4 mm; Ø1.0 mm retained |

The first pins, printed upright in PETG, were too wide and broke between layers. Printing them lying flat and testing a diameter range solved it.

## Files

| Folder | Content |
|---|---|
| [`cad/`](cad/) | Fusion 360 source model (`.f3d`) |
| [`print/`](print/) | Print-ready plates (`.3mf`) and pin files (`.stl`), including the Ø1.0–1.4 mm pin test |
| [`docs/`](docs/) | One-page design report (in French) |

## Author

Mehdi Krifa, robotics engineering student at Polytech Nice Sophia (November 2026).
