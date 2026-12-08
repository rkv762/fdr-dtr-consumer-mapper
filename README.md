# Feeder → DTR → Consumer Network Mapper

A single-page web app for mapping an electricity distribution network across its three levels: **Feeder → Distribution Transformer (DTR) → Consumer**. You enter each asset with its coordinates and parent, and the app draws the connected network on an interactive map, colour-coded so you can see at a glance which consumers hang off which DTR and which DTRs belong to which feeder.

## Why it exists

Feeder-to-consumer indexing is the backbone of energy accounting, loss analysis and smart-meter rollout planning at a DISCOM, but the mapping usually lives in spreadsheets that no one can visualise. This is a lightweight tool to capture that hierarchy and see it on a map.

## Features

- Enter multiple feeders, multiple DTRs per feeder and multiple consumers per DTR in one session
- Parent–child validation: a DTR must reference an existing feeder, a consumer an existing DTR
- Interactive, zoomable map (Leaflet + OpenStreetMap) with colour-coded feeder groups and connecting lines
- Every submission is saved in the browser (`localStorage`) and can be reopened from a history list

## Run it

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Files

| File | What it is |
|---|---|
| `index.html` | The complete app: HTML, CSS and JavaScript in one file |
| `APP_PROMPT.md` | The build specification the app was written from |

All sample data is illustrative; no real utility or consumer data is included.
