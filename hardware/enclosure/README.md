# Wall enclosure v1 (pcb-v1-ed board)

Two-part wall box (base + lid) for the 60 × 46 mm board, outside 93 × 72 × 47 mm, with a 16 mm illuminated
momentary button (Adafruit 1439-type) in the lid, a USB-C window in the right wall and the bus lead out the bottom.
Modelled in CadQuery; everything is in `enclosure-v1.zip`.

| File | Use |
|---|---|
| `fit_test.3mf` | ~15 min coupon: button hole, lid-screw countersink, pillar and boss pilots, USB-C window. Print first |
| `base.3mf`, `lid.3mf` (and `.stl`) | Print files, already oriented: base on its back, lid face-down |
| `base.step`, `lid.step`, `fit_test.step` | Solids for FreeCAD |
| `fitcheck_assembly.step` | Base + lid with board, terminals, ESP32 module, USB-C and button as dummies |
| `preview_*.png` | Quick renders |

**Print:** PETG, 0.4 mm nozzle, 0.2 mm layers, 4 walls, 20–25 % infill, no supports. Two sets.
**Hardware:** 4 × M3 × 10 countersunk self-tappers (lid), 2 × M3 × 6–8 pan self-tappers (board), 2 × 4 mm
countersunk wall screws + plugs, 1 small cable tie.
**Button hole:** D-shaped, 16.2 mm with the flat at 15.2 mm, against Adafruit's barrel of 15.56 mm / 14.89 mm to
the flat. If a real button is tight, file the hole rather than reprint.
