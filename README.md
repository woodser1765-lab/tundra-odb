# Tundra OBD

A live data and diagnostics web app for a 2018 Toyota Tundra, using an ELM327-compatible OBD adapter
(Bluetooth LE such as the OBDLink CX, or USB on Windows).

Open it at: https://woodser1765-lab.github.io/tundra-odb/

- Android / Windows: open in Chrome or Edge.
- iPad: open in the Bluefy browser (Safari has no Web Bluetooth).

The app stores settings, manuals and logs only in the browser on each device. Nothing is uploaded.

## Mustang OBD (2021 Mustang 2.3L EcoBoost, 10-speed)

A separate app for the Mustang lives in the `mustang/` folder:
https://woodser1765-lab.github.io/tundra-odb/mustang/

It keeps its own settings, logs and manuals, separate from the Tundra app.

Syncs with the Garage Maintenance Tracker through the private garage-data repo (Trip & maintenance → Set up sync).
