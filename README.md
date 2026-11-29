# Nihon Ham Shack UI Design Language

A modern, cross-platform UI design system for amateur radio companions, shack telemetry consoles, and personal hardware/web control apps. It distills the ergonomics of classic Japanese touchscreen transceivers—pure-black zero-glare contrast, steel-cyan (`#58A0C8`) active highlights, unmistakable asserted `TX`/`RX` state indicators, and tabular zero-jitter telemetry—into scalable, high-DPI web and desktop patterns.

## Included in This Repository

- **[DESIGN_LANGUAGE.md](./DESIGN_LANGUAGE.md)** — Full specification: color tokens, `3–4px` fillets, `180deg` vertical gradients, `tabular-nums` typography, responsive breakpoints, Touch Assist dimming rules, and asserted-indicator inversion rules.
- **[Interactive Gallery (`index.html`)](./index.html)** — Live overview and launcher for the device demos below.
- **Device Demos (`demos/`):**
  - **[Home Thermostat Control (`demos/thermostat.html`)](./demos/thermostat.html)** — 7-page dual-zone climate cockpit (`MAIN`, `FUNC`, `METERS`, `CURVE/PBT`, `ZONES`, `PRESETS`, `SCHED/SET`) with Touch Assist, Sunlight Light mode, and responsive viewport switching.
  - **[HF/VHF SDR Transceiver Companion (`demos/sdr_transceiver.html`)](./demos/sdr_transceiver.html)** — Dual-VFO (`MAIN`/`SUB`) operating cockpit with animated Spectrum/Waterfall, Left Quick Rail, `FUNCTION` 5×2 matrix, Dual Analog/Segmented Meters, and fictionalized `RX HISTORY` cards.
  - **[Shack Weather & Rotor Console (`demos/weather_station.html`)](./demos/weather_station.html)** — Environmental and antenna-rotor telemetry featuring a vector wind/azimuth compass rose, segmented `Vd`/Baro/Wind meters, 24h scope + waterfall, and asserted wind-alarm states.

## Quick Preview Locally

Open `index.html` directly in any modern browser, or serve the folder with any static HTTP server:

```bash
python -m http.server 8080
```
