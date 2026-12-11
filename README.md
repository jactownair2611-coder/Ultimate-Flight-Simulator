# SKYREACH FLIGHT SIM

A browser-based Three.js flight-simulator project.

## Current build — Version 1.1 Atmosphere Overhaul

This update expands the existing simulator with:

- A smoother 24-hour day/night cycle with blue hour, sunrise, golden hour, sunset, and night colors.
- Weather presets: clear, cloudy, drizzle, rain, heavy rain, and storms.
- Variable rain density, streak length, fall speed, and wind-driven slant.
- Visible lightning bolts with short atmospheric light flashes during storms.
- A turbulence control scale from 1 to 100, with stronger disturbance around the simulator's cloud layer and in harsher weather.
- Live weather and turbulence readouts in the HUD.

## Controls

| Key | Action |
|---|---|
| W / S | Pitch |
| A / D | Roll |
| Q / E | Rudder |
| Arrow Up / Down | Throttle |
| F | Flaps |
| C | Cockpit / external camera |
| P | Autopilot |
| J / K | Autopilot heading |
| N / M | Autopilot altitude |
| Y | Cycle weather |
| [ / ] | Move simulator time backward / forward |
| - / = | Decrease / increase turbulence by 5 |
| R | Reset aircraft |

## Project files

- `index.html` — simulator page and HUD
- `style.css` — HUD styling
- `main.js` — simulator scene, airport, aircraft, weather, flight model, and main loop
- `aircraft/a320.js` — procedural A320 fallback and cockpit

## Development note

The 1.1 update is the first phase of the realism roadmap. The larger AI flight-control, airport/runway, aircraft fleet, passenger/cargo traffic, cabin-camera, and aircraft-specific physics work remains a separate follow-on phase.
