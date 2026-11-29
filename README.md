# Nihon Ham Shack UI Design Language

A modern, cross-platform UI design language system for amateur radio companions, shack telemetry consoles, and personal hardware/web control apps. It distills the ergonomics of classic Japanese touchscreen transceivers into scalable, high-DPI web and desktop patterns.

- **[Read the Full Specification (`DESIGN_LANGUAGE.md`)](./DESIGN_LANGUAGE.md)**
- **[Launch Interactive Gallery (Live Preview)](https://htmlpreview.github.io/?https://github.com/DrFrankReade/nihon-ham-shack-ui/blob/main/index.html)** · ([Source](./index.html))

---

## Interactive Gallery & Device Demos

### 0. Design System Gallery
**[▶ Open Live Preview](https://htmlpreview.github.io/?https://github.com/DrFrankReade/nihon-ham-shack-ui/blob/main/index.html)** · [Source (`index.html`)](./index.html)

[![Nihon Ham Shack Gallery](./screenshots/gallery.png)](https://htmlpreview.github.io/?https://github.com/DrFrankReade/nihon-ham-shack-ui/blob/main/index.html)

---

### 1. HF/VHF SDR Transceiver Companion
**[▶ Open Live Preview](https://htmlpreview.github.io/?https://github.com/DrFrankReade/nihon-ham-shack-ui/blob/main/demos/sdr_transceiver.html)** · [Source (`demos/sdr_transceiver.html`)](./demos/sdr_transceiver.html)

Dual-VFO (`MAIN`/`SUB`) operating cockpit with animated Spectrum + Waterfall (click-to-QSY), Left Cyan Quick Rail, 5×2 `FUNCTION` toggle matrix, asserted `TX`/`RX` badges, and fictionalized `RX HISTORY` cards.

[![HF/VHF SDR Transceiver Demo](./screenshots/sdr_transceiver.png)](https://htmlpreview.github.io/?https://github.com/DrFrankReade/nihon-ham-shack-ui/blob/main/demos/sdr_transceiver.html)

---

### 2. 7-Page Home Thermostat Control
**[▶ Open Live Preview](https://htmlpreview.github.io/?https://github.com/DrFrankReade/nihon-ham-shack-ui/blob/main/demos/thermostat.html)** · [Source (`demos/thermostat.html`)](./demos/thermostat.html)

Dual-zone climate cockpit (`MAIN`, `FUNC`, `METERS`, `CURVE/PBT`, `ZONES`, `PRESETS`, `SCHED/SET`) featuring dual analog load needles, Comfort Envelope (`BW`/`SFT`/Notch) curve, 8-room Memory Scope, 3×4 Preset Register + `F-INP` keypad, Touch Assist, Sunlight Light mode, and responsive viewport switching.

[![Home Thermostat Control Demo](./screenshots/thermostat.png)](https://htmlpreview.github.io/?https://github.com/DrFrankReade/nihon-ham-shack-ui/blob/main/demos/thermostat.html)

---

### 3. Shack Weather & Antenna Rotor Console
**[▶ Open Live Preview](https://htmlpreview.github.io/?https://github.com/DrFrankReade/nihon-ham-shack-ui/blob/main/demos/weather_station.html)** · [Source (`demos/weather_station.html`)](./demos/weather_station.html)

Environmental and antenna-rotor telemetry console featuring a vector wind/azimuth compass rose, segmented `Vd`/Baro/Wind meters with threshold under-bars, 24h barometric scope, and asserted wind-alarm states.

[![Shack Weather & Rotor Console Demo](./screenshots/weather_station.png)](https://htmlpreview.github.io/?https://github.com/DrFrankReade/nihon-ham-shack-ui/blob/main/demos/weather_station.html)

---

## Quick Preview Locally

Clone the repository and open `index.html` directly, or serve it with any static HTTP server:

```bash
python -m http.server 8080
```
