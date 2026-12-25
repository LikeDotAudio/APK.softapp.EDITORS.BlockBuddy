# Block & Symbol Editor: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor draws the schematic block of one device. A block has pins on four sides. Each pin has a side, a direction, a signal format and a connector. The source contains no built-in device. Devices come from the BIM library, a file or the bus.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.

## Start the editor

1. In the APK.audio OS, open **Design → Schematic & CAD → Block Buddy & Symbol Editor**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.BlockBuddy/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![Block & Symbol Editor](../%F0%9F%93%B8Shots/block-buddy.png)

*Standalone page with the blank custom device that the editor starts with.*

- The center shows the symbol. Inputs are on the left. Outputs are on the right.
- Control pins are on top. Power pins are at the bottom.
- Click a pin on the symbol to select its table row.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Choose a device

1. Select one in **Active Device**.
2. Press **📚 Library** to add a part from the BIM library.
3. Press **Clone** to copy the current device.
4. Press **Sync Discovered** to add devices that the bus found.

### Edit pins

1. Press **+ Add Port** for one pin.
2. Press **+ 8 Inputs**, **+ 8 Outputs**, **+ Dante Net** or **+ Power** for groups.
3. Edit the pin table below the drawing.
4. Use the side filters to show one side.

### Ingest a port list

1. Press **Ingest I/O**.
2. Paste JSON, CSV or a wire list, or select a preset.
3. Press **Parse & Build Schematic Block**.

### Save and open

1. Press **Save & Return**.
2. Outside the CAD, it writes the block `.json` and its `.ifc` twin.
3. Press **Open** to load `.json`, `.txt`, `.csv`, `.sch` or `.ifc`.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The header shows "No bus here" | The page is not in the APK.audio OS | Open it from the OS, or work from files |
| No bench devices appear | The host has no BIM library | Run DATABASE.server.BIM; a static copy stays quiet |
| Ingest keeps the window open | The text cannot be read | Read the problem card, correct the text, parse again |
| A drop on the page does nothing useful | The file holds no ports | Give inputs, outputs or connections |

## Limits

- A port group of more than 32 ports shows 32 pins. The last pin label names the rest.
- A discovered device gets one network port only. Nothing more is known about it.
