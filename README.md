# Scale-pcb

Battery-powered Wi-Fi scale that weighs chickens as they step on and off a platform, and sends the weights by MQTT. It reads two load cells and runs from one LG HG2 18650 cell.

![Top side of the board](docs/board.png)

> **Status: Rev A, not built yet.** The board itself is printed "CHICKEN SCALE REV A". The design passes ERC, DRC and an independent check of the fabrication files, but no board has been made or measured. Battery life, sleep current and reversed-battery protection are calculated. There is no firmware yet.

## Main data

| | |
|:--|:--|
| Controller | ESP32-C6-WROOM-1-N8, Wi-Fi |
| Weighing | 2 independent 4-wire load cells, 24-bit ADS122C04 |
| Battery | 1 x LG HG2 18650, 3000 mAh, in an on-board holder |
| Battery life | 69 days at 500 visits a day, 51 days in winter (calculated) |
| Charging | USB-C, 491 mA, stops outside about 3 to 41 °C |
| Board | 100 x 70 mm, 4 layers, ENIG, 76 parts, all on the top side |

## Wiring

![Wiring example with two Zemic L6D load cells](docs/wiring.png)

| Terminal J3 / J4 | Label | Zemic L6D wire |
|:--|:--|:--|
| 1 | E+ | Red |
| 2 | E− | Black, and the cable shield |
| 3 | S+ | Green |
| 4 | S− | White |

**Other load cells use other colours.** Check the datasheet of your own cell first.

## Files

| Path | Contents |
|:--|:--|
| [Scale-pcb_Datasheet.pdf](Scale-pcb_Datasheet.pdf) | Datasheet: pinouts, wiring, mounting, calibration, firmware reference, parts list, schematics |
| [DESIGN_SPEC.md](DESIGN_SPEC.md) | Design decisions, power budget, open items |
| `Scale_MainPCB.PrjPcb` | Altium Designer 26 project. Open this one |
| [Schematic](Schematic), [PCB](PCB), [Libraries](Libraries) | Altium source files |
| [Project Outputs for Scale_MainPCB](<Project Outputs for Scale_MainPCB>) | Gerber, drill, pick and place, BOM, netlist, DRC report |

The schematics link to their footprints by full path, `F:\scale_pcb\Libraries\Scale.PcbLib`. If you clone to another folder, point those links to your copy of `Scale.PcbLib` before you update the PCB from the schematics.

## Ordering boards

1. Read [FAB_NOTES.txt](<Project Outputs for Scale_MainPCB/FAB_NOTES.txt>).
2. Zip the `Gerber` and `NC Drill` folders and upload them.
3. For assembly, add `Scale_MainPCB_BOM.csv` and `Scale_MainPCB_CPL.csv`.
4. In the preview, check that J1 has 4 plated **slots** and that the mounting holes are not plated.

## Safety

- Use one cell only, and never two in parallel.
- Do not charge in the barn. Nothing on the board stops an overcharge if the charger chip fails.
- Test the reversed-battery protection with a current-limited supply before you fit a real cell.
