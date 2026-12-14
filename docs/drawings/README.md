# Drawings

The String Lights Controller plate: the controller drawn apart, layer by layer, with the string it drives, in the manner of an antique patent drawing. The standard is in `constitution/DOCUMENTATION.md`, "Drawings". For the precise picture, see [`../wiring.md`](../wiring.md), [`../case.md`](../case.md) and [`../ARCHITECTURE.md`](../ARCHITECTURE.md).

![Plate: the case lid, matrix, plunger, proto shield, Arduino Uno and case base drawn apart along one axis, with the power lead and the light string](plate.svg)

A decorative plate. It is not a patent or a patent application.

Solid lines are parts that are built and working. The case is drawn in general form: v1 is the one printed and in use, and v2 and v3 keep the same layout (`docs/case.md`). The dashed part is not working yet. The plate is not to scale and is not a build drawing.

## Key

One row per reference numeral on the plate. Numerals go up in twos so a part can be added later without renumbering.

| No. | Part |
| --- | --- |
| 10 | Case lid, printed PETG, with the matrix window, the hole for the plunger, and vent slots (`hardware/case/`) |
| 12 | 8x8 LED matrix module (MAX7219, HW-109), which shows an icon for the current effect |
| 14 | Plunger: a printed rod that passes through the lid and presses button S1 |
| 16 | Prototype shield (HW-086), which carries the soldered parts and plugs onto the Uno |
| 18 | Switching parts: a 2N2222 transistor, its 1 kΩ base resistor, and a 1N4007 diode that drops the supply for the string (`docs/wiring.md`) |
| 20 | Button S1: short press for on or off, long press for the next effect |
| 22 | IR receiver. Not working: the kit module is faulty and a replacement is awaited (`docs/ir-receiver.md`) |
| 24 | Arduino Uno R3 clone, running `firmware/string_lights/string_lights.ino` |
| 26 | Power lead: USB, or a 9 V adapter into the barrel jack |
| 28 | Case base, printed PETG, with four standoffs for the Uno and a slot for the string's leads |
| 30 | The LED string with heart lenses, formerly run from a 3xAA battery box |

Left off the plate: the IR remote, the matrix's five leads in detail, the screws, and the press-fit plugs of case v2 and v3.

## How it is made

`plate.svg` is drawn by hand as SVG: there is no generator in this repository. It loads no external fonts, images, or scripts. When a part the plate shows is added, removed, or renamed, edit the figure and the key in the same change.

```bash
bash constitution/scripts/check_drawings.sh .
```

## Drawing set

None yet. This repository holds CAD for the printed case: the generators `uno_case.py`, `uno_case_v2.py` and `uno_case_v3.py` and their STL files in `hardware/case/`. The standard asks for a dimensioned drawing set generated from that CAD (`constitution/DOCUMENTATION.md`, "The Drawing Set"), and none has been generated. Until it is, `check_drawings.sh` reports one `physical` finding. The open item is in `TODO.md`.
