# Design — Haunted Fleet Control Room

## Architecture
One self-contained index.html:
- A starfield scene layer (planets, seats, flight paths) rendered with vanilla DOM/CSS in 2.5D; no WebGL, no Three.js.
- A state store in plain JavaScript holding the fictional fleet snapshot (43 seats, 8 planets, 3 story actors) embedded in the file.
- A story engine that steps scripted DEMO events on a timer, driving the event log, seat states and progress bar; it pauses on visibilitychange.
- Detail views: side panel on desktop, bottom drawer on mobile.
- Search filters the seat grid and reports a result count.

## Data model
Seat: codename, kind (ship / satellite / beacon), planet, DEMO state.
Event: timestamp offset, actor, kind (help / done / info), text.
All data is invented for the DEMO and ships inside the file.

## Error handling
No network, no storage, no external failure modes. If JavaScript is disabled the page shows its static shell and DEMO badge only.
