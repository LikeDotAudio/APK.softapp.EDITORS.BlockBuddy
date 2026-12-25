# Architecture of EDITORS.BlockBuddy

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/blockBuddyApp.js  (the page)
    -> js/blockModel.js  (model)
    -> js/blockHost.js  (CAD link)
    -> js/blockIfc.js  (IFC twin)
  parent window (CAD)  <-- cad.like.audio/host@1: schematic_block -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/bimLibrary.js` | 138 | 📚 THE BIM LIBRARY, CALLED UP HERE (ROAD-3572). The owner, 2026-11-06: "anytime there |
| `js/bimPart.js` | 71 | A BIM library part (DATABASE.server.BIM, apk.bim.part/1) as a Block Buddy device. |
| `js/blockApp.js` | 28 | No header comment |
| `js/blockBuddyApp.js` | 917 | No header comment |
| `js/blockHost.js` | 113 | The schematic block in and out of the CAD over cad.like.audio/host@1, through |
| `js/blockIfc.js` | 338 | blockIfc.js — THE SCHEMATIC BLOCK'S .IFC TWIN (ROAD-3583). Save Model writes the native block |
| `js/blockModel.js` | 170 | No header comment |
| `js/cadConnectorSymbols.js` | 452 | Authentic Vector Connector Icons Extracted Directly from EDITORS.CAD.Like.audio |
| `js/deviceCatalog.js` | 83 | The port table's format and connector selects are the shared vocabulary — |
| `js/universalBlockInterpreter.js` | 366 | Universal Block Interpreter |
| `js/vocabulary.js` | 11 | The connector and signal-format vocabulary this editor offers (ROAD-3501): |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.
