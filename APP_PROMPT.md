# Build Prompt: Feeder → DTR → Consumer Network Mapping Web App

Use this as the prompt/spec to hand to an AI coding tool (or to build from directly).

---

## Goal

Build a simple web application for mapping an electrical distribution network across three hierarchical levels:

**Feeder → DTR (Distribution Transformer) → Consumer**

The app must let a user enter data for all three levels, then visualize the complete, connected network on an interactive, zoomable map (Google Maps or an equivalent like Leaflet/OpenStreetMap), with color coding that makes it visually obvious which consumers belong to which DTR, and which DTRs belong to which feeder. Every submission must be saved so it can be reopened later from a history list.

## Data Model

**1. Feeder**
- Feeder Name / Code (text, required, unique)
- Latitude (decimal, required)
- Longitude (decimal, required)

**2. DTR (Distribution Transformer)**
- DTR Name / Code (text, required, unique)
- Latitude (decimal, required)
- Longitude (decimal, required)
- Parent Feeder (dropdown/select — must reference an existing Feeder)

**3. Consumer**
- Consumer Account Number (text, required, unique)
- Latitude (decimal, required)
- Longitude (decimal, required)
- Parent DTR (dropdown/select — must reference an existing DTR)

Relationships: one Feeder → many DTRs → many Consumers. The app should support entering **multiple** feeders, multiple DTRs per feeder, and multiple consumers per DTR in a single session before submitting.

## UI / Workflow

1. **Entry Form (3 sections on one page, or 3 tabs/steps)**
   - Section A: "Add Feeder" — form fields above, plus an "Add" button that appends the feeder to a running list (shown as a small table) so multiple feeders can be added before submitting.
   - Section B: "Add DTR" — same pattern, with the Parent Feeder dropdown populated from feeders added in Section A (or already saved).
   - Section C: "Add Consumer" — same pattern, with the Parent DTR dropdown populated from DTRs added in Section B (or already saved).
   - Each section shows the list of entries added so far, with the ability to edit/remove a row before final submit.

2. **Submit**
   - A single "Submit / Plot Network" button validates all entries (every DTR has a valid parent feeder, every consumer has a valid parent DTR, lat/long are valid numeric ranges) and then renders the map view.

3. **Map View**
   - Plot every Feeder, DTR, and Consumer as a marker at its lat/long.
   - Draw a line from each Feeder to each of its child DTRs, and a line from each DTR to each of its child Consumers — so the full hierarchy is visible as a connected network, not just scattered points.
   - **Color coding:** assign each Feeder a distinct color. Its DTRs and all of that DTR's consumers inherit/derive from that same color family (e.g., Feeder = solid color line/marker, its DTRs = same hue, its Consumers = same hue, lighter/smaller marker) so it's visually unambiguous which consumer traces back to which feeder through which DTR, even with many feeders on screen at once.
   - Differentiate marker **shape or icon** by level (e.g., Feeder = large square/substation icon, DTR = medium triangle/transformer icon, Consumer = small circle/dot) in addition to color, so levels are distinguishable even for colorblind users or when zoomed out.
   - Map must support standard zoom/pan controls; clicking a marker shows a popup/info window with that node's details (name/code or account number, lat/long, and its parent/children).
   - Auto-fit the map bounds to the plotted network on load.

4. **History**
   - Every time a network is submitted, save it (name it automatically with a timestamp, or prompt the user for an optional label).
   - Provide a "History" panel/page listing all past saved networks (label + date).
   - Clicking a history entry reloads that exact saved network back onto the map, with all the same feeders/DTRs/consumers and color coding, without needing to re-enter the data.
   - Allow deleting a saved history entry.

## Persistence

- For a simple/local-only version: store feeders, DTRs, consumers, and history entries in **browser storage (localStorage/IndexedDB)** so data survives page reloads — no backend required.
- For a multi-user or longer-term version: use a small backend + database (e.g., a lightweight API with a SQL/NoSQL store) so the data and history are available across devices/sessions, not just one browser.
- Decide which of the two based on whether this needs to be used by just one person on one device, or shared across people/devices.

## Map Provider

- Preferred: Google Maps JavaScript API (requires an API key).
- Acceptable alternative (no API key / free): Leaflet.js with OpenStreetMap tiles.
- Either way, the map must support zoom, pan, marker clustering if the network is large, and drawing polylines between related markers.

## Non-functional requirements

- Keep the UI simple and functional — plain forms, a results table, and the map; no need for elaborate styling.
- Validate latitude (-90 to 90) and longitude (-180 to 180) on entry.
- Prevent orphaned records: a DTR cannot be added without selecting an existing Feeder; a Consumer cannot be added without selecting an existing DTR.
- Should work responsively on both desktop and tablet/mobile screens.

## Suggested Tech Stack

- Frontend: React (or plain HTML/JS if simplicity is preferred) + Leaflet or Google Maps JS API.
- State/persistence: localStorage for a fully client-side version, or a small Node/Express + SQLite/Postgres backend if multi-device history is needed.
- No authentication required unless the user wants to restrict who can add/view data.

---

**Deliverable:** A single working web app (can be one HTML/JS file or a small React project) implementing the above — data entry for Feeders, DTRs, and Consumers; a color-coded, zoomable map showing the full connected hierarchy; and a persistent history of past submissions that can be reopened on demand.
