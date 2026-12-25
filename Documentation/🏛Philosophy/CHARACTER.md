# Character of EDITORS.BlockBuddy

The quotes are lines from this repository.

## Voice

### It accepts almost anything

> Ingests ANY arbitrary object, payload, or text containing inputs, outputs, connections, channels, pins, or wirelists, and normalizes it into a complete Schematic Block Definition.
>
> `js/universalBlockInterpreter.js:8`

### A scar: the editor that never started

> DOMContentLoaded — a listener added then never fires, and the editor never started. Start now when the document is already parsed.
>
> `js/blockBuddyApp.js:913`

### Quiet when quiet is normal

> No library on this host (a static copy: unreachable or 404) is normal and stays quiet;
>
> `js/blockBuddyApp.js:445`

### A device is what the bus says it is

> A discovered thing as a device. Identity is the thing's id (MAC, else serial, else agent — never an IP). Only what the bus said goes in: vendor, model, its category when one of its kinds names one, and a single network port, because being seen on the network is all that is known about its connectors.
>
> `js/blockHost.js:58`

## Odd choices and why

- The interpreter supplies a default stereo input, output and power when it finds no port at all.
- The connector icons are copied from the CAD connector art and kept as an SVG sheet in `js/cadConnectorSymbols.js`.

## Scars shared with the family

- The editor uses the one softapp client. It replaced a private block bridge in each editor (see the header of `vendor/apk-softapp/apk-softapp.js`).
- The client shows a problem as a card with a code, a cause, steps and Retry (`showProblem`).
