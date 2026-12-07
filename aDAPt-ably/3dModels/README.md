# Third-party 3D models

The CERN-OHL-S v2 license of the project does **not** apply to the files in this folder. They belong to their authors, and the conditions of their publication continue to apply. They are here only to show the connectors in the KiCad 3D viewer. The files are not modified. The footprints in `../aDAPt-ably.pretty/` set the position and the rotation of each model.

| File | Component | Used by | Source | License |
|---|---|---|---|---|
| `HANXIA_HX-JN1.27-2x5-TP-H4.9_C42372555.step` | hanxia HX JN1.27-2x5 TP H4.9, LCSC [C42372555](https://www.lcsc.com/product-detail/C42372555.html) | J2, footprint `BoxHeader_2x05_P1.27mm_SMD` | EasyEDA 3D model for the LCSC part number | Not given in the file: the EasyEDA/LCSC terms of use apply |
| `HANXIA_HX-JN1.27-2x10-TP-H4.9_C42455947.step` | hanxia HX JN1.27-2x10 TP H4.9, LCSC [C42455947](https://www.lcsc.com/product-detail/C42455947.html) | J3, footprint `BoxHeader_2x10_P1.27mm_SMD` | EasyEDA 3D model for the LCSC part number | Not given in the file: the EasyEDA/LCSC terms of use apply |

Data from the STEP headers, to find the origin of each file:
- `HANXIA_HX-JN1.27-2x5-TP-H4.9_C42372555.step`: internal name `IDC-SMD_10P-P1.27-3220-10-0300-00.STEP`, SolidWorks 2020. This is the name of a CNC Tech part (3220-10-0300-00). EasyEDA also made the footprint of C42372555 from this part. Thus the geometry can come from CNC Tech, not from hanxia.
- `HANXIA_HX-JN1.27-2x10-TP-H4.9_C42455947.step`: internal name `CONN-TH_16P-P1.27`, SolidWorks 2021.

## RP2040-Zero module (not in this folder)

Waveshare publishes a STEP model of the RP2040-Zero, but without a license. Thus the file is not in this repository (`.gitignore`). To see the module in the KiCad 3D viewer:

1. Download https://files.waveshare.com/upload/f/f7/RP2040_Zero_stp.zip (link in the "Resources" section of https://www.waveshare.com/wiki/RP2040-Zero).
2. Extract `RP2040_Zero.stp` into this folder. Do not change the file name.

The footprint `RP2xxx-Zero_Castellated_THT` has five 3D models:

| Model | Shown | Mounting |
|---|---|---|
| `RP2040_Zero.stp`, 1.09 mm above the board | yes | module soldered flat on the castellated pads, over the milled slot |
| `RP2040_Zero.stp`, 3.63 mm above the board | no | module on 2.54 mm pin headers |
| `PinHeader_1x09_P2.54mm_Vertical.step` (two) and `PinHeader_1x05_P2.54mm_Vertical.step` | no | the pin headers, from the KiCad library (`${KICAD10_3DMODEL_DIR}`) |

To see the pin-header mounting, open the properties of A1, tab "3D Models": clear "Show" on the first model and set it on the other four. The RP2350-Zero has the same outline and the same edge pins; the model shows the RP2040-Zero.

Without `RP2040_Zero.stp`, KiCad opens the board and the 3D viewer does not show the module. The images in `../../img/` show the board from the front and from the rear, with the module soldered flat on the castellated pads.

If the models are not available, KiCad still opens the board. The 3D viewer then does not show J2 and J3.
