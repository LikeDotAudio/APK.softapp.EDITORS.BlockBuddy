# Contracts kept by EDITORS.BlockBuddy

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `schematic_block` | `js/blockHost.js:11` |
| Host link | `connectHost` | `js/blockHost.js:43` |
| Block fields | block type `schematic_block`; the JSON is `BlockDefinitionModel.toJSON()` | `js/blockModel.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/blockBuddyApp.js:32`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| Device block | the CAD (when opened from a drawing), or Open: .json / .txt / .csv / .sch, or its .ifc twin (IFC4X3_ADD2) | 36 |
| Any port list | Ingest (paste JSON, CSV or a wirelist) or a file dropped on the page | 37 |
| Bench devices | the BIM library: /api/bim/instances?state=online and their parts (when the host serves it) | 38 |
| Device library | the BIM library picker (Library button, when the host serves it) | 39 |
| Discovered devices | the bus: things scanners and agents found (kinds in config/discovery.json) | 40 |

### Outputs

| Name | To | Line |
|---|---|---|
| Device block | the CAD on Save and on every edit; standalone, Save Model: the .json and its .ifc twin | 43 |

### Controls

| Name | How | Line |
|---|---|---|
| Device picker / New / Clone / Library | choose, start, copy or import the device being drawn | 46 |
| Name, Make, Model, Kind, RU, W, H | device fields; W and H size the block | 47 |
| Side filters | All / Left / Right / Top / Bottom show one side of ports | 48 |
| + 8 Inputs / + 8 Outputs / + Dante Net / + Power / + Add Port | add ports in bulk or one at a time; edit them in the table | 49 |
| Ingest | paste data (or load a preset) and Parse & Build | 50 |
| Discovered / Open / Save / Close | header buttons | 51 |

Problem codes from `contracts/problems/problems.json`: `bad_input`, `file_unreadable`, `not_in_cad`, `bus_missing`, `http_server_error`, `bad_json`, `save_failed`.

## Files

- `<name>.json`: the native block (`BlockDefinitionModel.toJSON`).
- `<name>.ifc`: IFC4X3_ADD2 twin. One occurrence, one `IfcDistributionPort` for each pin.

The IFC code is `js/blockIfc.js`. It follows ISO 16739-1:2024 (IFC4X3_ADD2) as ISO 10303-21 text.

## HTTP routes used (BIM server)

| Route | Kept at |
|---|---|
| `GET /api/bim/instances?state=online` | `js/blockBuddyApp.js:38` |
| `GET /api/bim/parts?full=1&limit=200&id=…` | `js/blockBuddyApp.js:456` |

## BIM library picker: `apk.bim.library@1`

`window.APKLibrary.pick({filter, multiple})` returns `[{bim, ref}]`. A cancel rejects with `AbortError`. A placed element keeps `bimId` and `bimRef` `{part, url, rev}`. Kept at `js/bimLibrary.js:21` (script address), `js/bimLibrary.js:26` (drag type `application/x-apk-bim`) and `js/bimLibrary.js:27` (Ctrl+Shift+L).

## Bus

`APKSoftapp.discovered()` with the kinds in `config/discovery.json`.

## Configuration files

| File | Keys |
|---|---|
| `config/discovery.json` | `kinds` |
| `config/vocabulary.json` | `connectors`, `formats`, `colors`, `icons` |

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `PICKER_URLS` | const | `js/bimLibrary.js:21` |  |
| `setPickerUrls(urls)` | function | `js/bimLibrary.js:25` | Where this page loads the picker from, in order (a host's config point). |
| `BIM_MIME` | const | `js/bimLibrary.js:26` |  |
| `SHORTCUT` | const | `js/bimLibrary.js:27` |  |
| `loadLibrary({ doc = globalThis.document, urls = pickerUrls } = {})` | function | `js/bimLibrary.js:44` | window.APKLibrary, loading the picker the first time. |
| `bimRefOf(item)` | function | `js/bimLibrary.js:54` | The BIM reference as an element keeps it: {part, url, rev}, plus globalId once ROAD-3579 fills it. |
| `bimFields(item)` | function | `js/bimLibrary.js:63` | {bimId, bimRef} for an element made from a pick or a drop. |
| `pickFromLibrary(opts = {})` | function | `js/bimLibrary.js:69` | Open the library; |
| `isLibraryShortcut(e)` | function | `js/bimLibrary.js:80` | Is this the library shortcut (Ctrl/⌘+Shift+L)? |
| `libraryButton` | function | `js/bimLibrary.js:88` | The 📚 Library button: a click — or Ctrl/⌘+Shift+L anywhere on the page — opens the library and hands each picked {bim, ref} to onItems(items). |
| `readLibraryDrop(e)` | function | `js/bimLibrary.js:121` | {bim, ref} carried by a drop of the picker's drag source, or null. |
| `acceptLibraryDrops(el, onItem)` | function | `js/bimLibrary.js:131` | Let `el` take parts dragged from the library: onItem({bim, ref}, event). |
| `PINS_PER_GROUP` | const | `js/bimPart.js:22` |  |
| `partToBlockDevice(part, bimRef = null)` | function | `js/bimPart.js:32` |  |
| `BlockDefinitionModel` | class | `js/blockApp.js:4` |  |
| `BlockBuddyApp` | class | `js/blockBuddyApp.js:20` |  |
| `EDITOR` | const | `js/blockHost.js:10` |  |
| `BLOCK_TYPE` | const | `js/blockHost.js:11` |  |
| `NETWORK_FORMAT` | const | `js/blockHost.js:14` | What a discovered device's one known port is: it was seen on the network, nothing more is known. |
| `saveMeta(block)` | function | `js/blockHost.js:16` |  |
| `saveBlockModel(S, host, block, { onRetry } = {})` | function | `js/blockHost.js:30` | Save: inside the CAD, the block back to the drawing (host.save); |
| `connectBlockHost(S, { onLoad, current, notice } = {})` | function | `js/blockHost.js:42` | One host@1 link. |
| `deviceFromThing(thing, categories = [])` | function | `js/blockHost.js:63` | A discovered thing as a device. |
| `mergeDiscovered(devices, things, categories = [])` | function | `js/blockHost.js:98` | Fold a fresh discovery list into the device list: new things are added at the top, known ones only get their live state and protocols (the user's edits to their |
| `BLOCK_IFC_SCHEMA` | const | `js/blockIfc.js:33` |  |
| `KIND_IFC` | const | `js/blockIfc.js:45` | The kind words this editor offers (deviceCatalog.js DEVICE_CATEGORIES) as IFC types — the same entity and predefined type the contracts mapping.json gives the B |
| `ifcOfKind(kind)` | function | `js/blockIfc.js:60` | The occurrence entity, its predefined type and the USERDEFINED word for a kind. |
| `systemTypeOf(format, name = '')` | function | `js/blockIfc.js:66` | The IfcDistributionSystemEnum word a signal format reads as. |
| `protocolsOf(format)` | function | `js/blockIfc.js:80` | The transports a network format names (Pset_DistributionPortTypeCable.Protocols); |
| `connectorWords(connector)` | function | `js/blockIfc.js:112` | A connector → its ISO 16739 port words (Pset_DistributionPortTypeCable), read from the connector and its shared vocabulary entry (abbreviation + group first, th |
| `blockToIfc(block, { name } = {})` | function | `js/blockIfc.js:144` | The schematic block (toJSON) as IFC4X3_ADD2 STEP text. |
| `schemaOf(t)` | function | `js/blockIfc.js:273` | The schema an .ifc text declares (FILE_SCHEMA), '' when none. |
| `isIfcText` | const | `js/blockIfc.js:279` | Is this text an ISO 10303-21 file (an .ifc)? |
| `blockFromIfc(t)` | function | `js/blockIfc.js:285` | An IFC model → the schematic block. |
| `BlockDefinitionModel` | class | `js/blockModel.js:6` |  |
| `CAD_CONNECTOR_CATALOG` | const | `js/cadConnectorSymbols.js:12` | The 13 icon symbols below, as data (config/vocabulary.json icons.symbols): id, label, colour, and the CAD catalogue entry each one draws, which gives its descri |
| `CAD_CONNECTOR_SYMBOLS_SVG` | const | `js/cadConnectorSymbols.js:22` |  |
| `CAD_SYMBOLS_SVG_SHEET` | const | `js/cadConnectorSymbols.js:430` |  |
| `getConnectorMeta(id)` | function | `js/cadConnectorSymbols.js:432` |  |
| `SIGNAL_FORMATS` | const | `js/deviceCatalog.js:10` | The port table's format and connector selects are the shared vocabulary — the CAD's catalogue (vendor/apk-vocabulary) through config/vocabulary.json, where this |
| `CAD_CONNECTORS` | const | `js/deviceCatalog.js:11` |  |
| `connectorIconId(connector)` | function | `js/deviceCatalog.js:14` | The icon symbol (js/cadConnectorSymbols.js, `cad-icon-<id>`) a connector is drawn with. |
| `DEVICE_CATEGORIES` | const | `js/deviceCatalog.js:21` |  |
| `createBlankDevice(name = 'NEW_DEVICE', make = 'Generic', model = 'Device')` | function | `js/deviceCatalog.js:39` |  |
| `cloneDevice(device, newName)` | function | `js/deviceCatalog.js:62` |  |
| `formatColorForSignal(format)` | function | `js/deviceCatalog.js:79` | A format's colour: its own (config extra), else its signal class's, else the default — all config data. |
| `interpretToBlock(raw, options = {})` | function | `js/universalBlockInterpreter.js:11` | Universal Block Interpreter Ingests ANY arbitrary object, payload, or text containing inputs, outputs, connections, channels, pins, or wirelists, and normalizes |
| `VOCABULARY` | const | `js/vocabulary.js:10` |  |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).
