# Smart Family Hub

IoT-Based Multi-Asset & Resource Management System for Smart Families (IITP mid-semester prototype).

**Author:** Saptarshi Mukherjee, Roll 508 (BWU/BTA/23/508), B.Tech CSE-AI, Brainware University

## What it does

A browser dashboard that simulates the sensor nodes described in the report:

- **Asset tracking:** BLE-tag style room-level location for keys, wallet, laptop and documents, with a missing-item alert after 20 seconds.
- **Electricity:** live power draw, session kWh, overload alert.
- **Water:** tank level, automatic pump, night-time leak detection.
- **LPG:** cylinder weight with a linear-regression estimate of days left.
- **Pantry:** weights with an automatic shopping list.
- **Safety:** gas leak alert in the kitchen.
- **Family roles:** Admin, Adult, Child and Guest see different parts of the dashboard.
- **MQTT log:** messages follow the topic pattern `home/<home_id>/<room>/<device>/<measurement>`.

All data is generated in the browser. To use real hardware, replace the simulated values in `tick()` with readings from an MQTT broker (for example Mosquitto over WebSockets).

## Run locally

Open `index.html` in a browser. No install or build step is needed.

## Deploy on GitHub Pages

1. Create a new public repository and upload `index.html` and `README.md`.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then save.
4. After a minute, the site is live at `https://<your-username>.github.io/<repository-name>/`.
