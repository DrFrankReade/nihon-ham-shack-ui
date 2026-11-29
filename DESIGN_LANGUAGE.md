# Nihon Ham Shack UI Design Language

> **Source Basis:** Distilled from 124 direct framebuffer screen captures (`480×272` WQVGA TFT from embedded transceiver displays) and cross-checked against multi-generation Japanese amateur radio display architectures: dual-receiver `7"` `800×480` HF base cockpits (including split-head systems with a `2.4"` `320×240` secondary utility display), refined-contrast compact HF rigs with HDMI mirroring, SHF/microwave transceivers (GNSS/1PPS + ATV), portable battery/GPS all-mode rigs, dual-band mobile/handheld radios (Touch Assist & daylight themes), and wideband SDR receivers (calibrated dBm RSSI & filter/PBT overlays).  
> **Color Calibration Policy:** **All color tokens are strictly sampled from our direct framebuffer PNG captures from embedded transceiver displays**, never from camera photographs of physical LCD panels (which introduce white-balance, glare, and backlight skew).  
> **Design Goal:** Create a cohesive, modern, cross-platform design system for personal amateur radio control and companion software (desktop, web, tablet, mobile, and small embedded displays) that feels **immediately familiar** to a classic Japanese shack transceiver operator **without being a literal 1:1 copy** of legacy hardware UIs.

---

## 1. Core Design Philosophy: "Familiar, Not a Copy"

Classic Japanese amateur radio touchscreen UIs succeed in the shack because every pixel is engineered for **zero-glare legibility**, **instantaneous TX/RX state recognition**, and **muscle-memory navigation**. However, a fixed `480×272` bitmap layout, heavy 2010s bevel gradients, and 4-row/5-column pagination are artifacts of low-resolution resistive displays.

To preserve the **DNA** while modernizing for any screen size:

| Legacy Hardware Trait | Keep the DNA (What Makes It Familiar) | Modernize (Avoid Being a Copy) |
| :--- | :--- | :--- |
| **Pure `#000000` canvas** | Deep obsidian/black instrument background for night & shack comfort | Add subtle elevated surface tiers (`#0F1215`, `#171B20`) instead of flat black everywhere |
| **Steel-Cyan `#58A0C8` selection** | Signature cerulean/steel-cyan active row & teal-cyan toggle glow | Use crisp 1.5–2px semantic focus rings and tonal fills rather than heavy 3D bevels |
| **Tabular frequency & meter clarity** | Dominant, jitter-free frequency readout + segmented bar meters | Use vector SVG/Canvas meters and `tabular-nums` sans-serif instead of bitmap fonts |
| **Unmistakable `TX` Red / `RX` Green** | High-contrast RF state badges anchored at top-left | Pair color with shape/label (`TX` crimson pill, `RX` emerald pill) for colorblind safety |
| **5-button softkeys & 5×2 grids** | Predictable, shallow-hierarchy action bars and function tiles | Adapt grid/bar density fluidly across mobile, tablet, and desktop breakpoints |

---

## 2. Color System & Design Tokens

All base colors below are sampled directly from the `480×272` framebuffer captures (originally RGB565-quantized) and paired with modernized, accessible equivalents for high-DPI displays. Camera photos of screens from external sources are explicitly excluded from palette sampling.

### 2.1 Surface & Structural Tokens

| Token | Legacy Hex | Modern Token Hex | Role & Usage |
| :--- | :--- | :--- | :--- |
| `--bg-canvas` | `#000000` | `#000000` | Primary instrument & scope canvas; preserves OLED/shack contrast |
| `--bg-surface-1` | `#101010` | `#0F1215` | Header bars, meter tracks, inactive softkey/tile bottom stop |
| `--bg-surface-2` | `#181C18` | `#171B20` | Elevated panels, modal dialogs, quick-adjust drawers |
| `--bg-surface-3` | `#282C28` | `#222830` | Interactive button/tile top-gradient stop, hover states |
| `--border-subtle` | `#383C38` | `#2C333B` | Scope graticules, list row hairlines, card dividers |
| `--border-bevel` | `#484848` | `#3E4650` | Outer 1px control borders, softkey frames, keypad keys |
| `--border-disabled` | `#282C28` | `#1E2329` | Disabled function tiles (e.g., `COMP` when in FM/DV) |

### 2.2 Brand & Interactive Accent Tokens

| Token | Legacy Hex | Modern Token Hex | Role & Usage |
| :--- | :--- | :--- | :--- |
| `--accent-primary` | `#58A0C8` | `#58A0C8` | **Signature Steel-Cyan**: selected list row fill, `FROM` routing header, active slider fill |
| `--accent-primary-deep` | `#285470` | `#285470` | Secondary cyan-slate: spectrum FFT body fill, muted cyan surfaces |
| `--accent-mode-top` | `#305078` | `#2D5276` | Mode pill (`USB`, `FM`, `DV`) top gradient stop |
| `--accent-mode-bot` | `#103050` | `#132E47` | Mode pill bottom gradient stop |
| `--accent-glow` | `#008C90` | `#00A6B4` | **Active Toggle Halo**: crisp border/glow on enabled Function tiles (`NB`, `AGC`, `MONI`) |
| `--accent-glow-dim` | `#007070` | `#006B75` | Outer bloom stop for active toggle tiles |

### 2.3 Text & Iconography Tokens

| Token | Legacy Hex | Modern Token Hex | Role & Usage |
| :--- | :--- | :--- | :--- |
| `--text-primary` | `#F8FCF8` | `#F4F7F9` | Primary frequency digits, active labels, callsigns |
| `--text-secondary` | `#A8BCB8` | `#9FB0B8` | Secondary metadata, repeater names, distance, timestamps |
| `--text-muted` | `#888C88` | `#6E7781` | Inactive tile values (`OFF`), meter scale numbers, subtle captions |
| `--text-disabled` | `#383C38` | `#3B424A` | Unavailable controls |
| `--text-on-accent` | `#000000` | `#06080A` | High-contrast dark text inside `#58A0C8` selected rows and `#888C88` unit pills |

### 2.4 Semantic & RF Telemetry Tokens

| Token | Legacy Hex | Modern Token Hex | Role & Usage |
| :--- | :--- | :--- | :--- |
| `--rf-tx` | `#E81020` | `#EF233C` | `TX` armed/active badge, meter overload (`+20/+40/+60 dB`), ALC/TEMP danger bar, compass needle |
| `--rf-rx` | `#00FC00` | `#16E04A` | `RX` active indicator, `R` scope badge, audio oscilloscope trace |
| `--rf-rx-dark` | `#006000` | `#0D5C24` | `R` badge background fill |
| `--badge-scroll` | `#808000` | `#8C8214` | `SCROLL-F` / `CENT-F` scope mode pill |
| `--badge-unit` | `#888C88` | `#8C969E` | `kHz` / `M-CH` header pill |
| `--badge-sd` | `#005CC8` | `#1A73E8` | Storage/SD indicator & S-meter S1–S9 active segments (`#005CC8` → `#58A0C8`) |

### 2.5 Scope & Waterfall Colormap

- **Spectrum FFT**: `#F4F7F9` peak line over `#285470` (45% alpha) body fill on `#000000` with `#2C333B` graticules. Supports user-toggleable **`Fill + Line`** (default) vs. **`Line Only` ("no-fill")** rendering for high-clarity peak reading.
- **Waterfall Palette** (Noise floor → Peak): `#000010` → `#0000C8` → `#005CC8` → `#00A0F8` → `#00D0F8` → `#F8FC30` → `#EF233C`.
- **Audio Scope**: Left FFT uses `#005CC8` → `#00D0F8` → `#F8FC30`; Right time-domain oscilloscope uses `#00FC00` on `#000010` with `#2C333B` 10×8 graticule.

### 2.6 Optional Display Variants (Derived from Existing Tokens)

- **Display Type A vs. Type B** *(Dual-Receiver Base Cockpits)*: `Type A` uses the pure `#000000` canvas; `Type B` adds a deep-slate/navy gradient (`#132E47` → `#000000`) behind the top status header.
- **High-Sunlight Light Theme** *(Portable / Handheld Outdoor Mode)*: For bright daylight operation, invert the canvas to `#F8FCF8` (the palette's own bright white) with `#0F1215` header bars, `#06080A` primary text, and `#58A0C8` active selection rings/fills. Keep Dark (`#000000`) as the default shack theme.

---

## 3. Fillets, Borders & Control Gradients

Measured directly from the `480×272` framebuffer pixels and scaled cleanly for modern high-DPI displays. The design language relies on **subtle, shallow corner fillets** (never pill-shaped capsules on action buttons) paired with **strictly vertical (`180deg`) two-stop tonal gradients** and `1px` edge bevels.

### 3.1 Corner Fillets (Border Radii)

| Component Class | Native `480×272` Fillet | Modern High-DPI Radius | Geometry & Concentricity Rule |
| :--- | :--- | :--- | :--- |
| **Micro-Badges** (`GW`, `GPS`, `OBJ`, `SCROLL-F`, `kHz`) | `2px` | `3px` | Compact rectangular tags; tight corner cut |
| **Mode & Filter Pills** (`USB`, `FM`, `DV`, `FIL1`) | `3px` | `4px` | Rounded rectangle header pills; never full-capsule `9999px` |
| **Softkey & Keypad Buttons** (`< 1 >`, `EDGE`, `1–9`, `RX>CS`) | `3px` | `4px` | Crisp `1px` outer border (`#484848` / `#3E4650`) |
| **Function Toggle Tiles & Right Rail** (`NB`, `NR`, `▲`, `▼`) | `3px` inner | `4px–6px` inner | Concentric active halo: outer `#008C90` glow ring adds `2–3px` (`6px–8px` outer radius) |
| **Modal Dialogs & Drawers** (`Band Register`, `OK/CANCEL`) | `4px` | `6px–8px` | Outer container radius ≥ inner button radius + padding |
| **List Rows & Routing Tables** (`SET`, `TO`/`FROM`) | `0px` (flush) | `0px` (or `4px` outer card) | Full-bleed horizontal list rows stay square (`0px`) with `1px` horizontal dividers |

### 3.2 Control Gradients & Surface Depth

All physical-style buttons use a **top-to-bottom (`180deg`) vertical gradient** (lighter at top to simulate overhead shack lighting, darker at bottom) plus a `1px` top-edge specular rim:

| Control Surface | Native Pixel Stops (`Top → Mid → Bottom`) | Modern CSS / Design Token Gradient | Rim & Border |
| :--- | :--- | :--- | :--- |
| **Active Mode Pill** (`USB`, `FM`, `DV`) | `#385478` → `#284460` → `#103050` | `linear-gradient(180deg, #2D5276 0%, #132E47 100%)` | `#708498` top rim (1px), `#485A6E` outer border |
| **Charcoal Softkey / Filter Pill** (`FIL1`, `< 1 >`, `EDGE`) | `#282C28` → `#202020` → `#101010` | `linear-gradient(180deg, #222830 0%, #0F1215 100%)` | `1px` `#3E4650` border + `inset 0 1px 0 rgba(255,255,255,0.07)` |
| **Function Tile / Right-Rail Button** (`NR`, `▲`, `▼`) | `#302C28` → `#202020` → `#101010` | `linear-gradient(180deg, #202420 0%, #0F1215 100%)` | Inactive: `1px` `#3E4650`; Active: `2px` `#00A6B4` + `0 0 8px rgba(0,166,180,0.35)` |
| **Selected List Row** (`SET`, `MEMORY`, `RX>CS`) | Flat `#58A0C8` (solid) | Solid `#58A0C8` (no gradient) | `1px` `#484848` top/bottom hairlines; text flips to `#06080A` |
| **Header Bar** (`FUNCTION`, `SET`, `RX HISTORY`) | `#181818` → `#101010` | `linear-gradient(180deg, #171B20 0%, #0F1215 100%)` | `1px` `#484848` top border, `1px` `#2C333B` bottom divider |
| **Disabled Tile** (`COMP` unavailable) | `#101010` / `#000000` | Flat `#0B0D10` | `1px` `#1E2329` border, `#3B424A` text |

---

## 4. Typography & Numeric Hierarchy

The legacy UI relies on crisp, condensed sans-serif glyphs with **strictly tabular numerals** so that spinning a VFO dial never causes horizontal jitter.

- **Primary UI Font**: Clean geometric/humanist sans-serif (e.g., `Inter`, `Segoe UI`, `SF Pro Text`, or `Roboto`), supporting a user-selectable **`Round`** (friendly geometric) vs. **`Basic`** (crisp technical) style as seen on modern dual-receiver cockpits.
- **Numeric & Callsign Font**: Tabular monospace or sans with `font-variant-numeric: tabular-nums` (e.g., `JetBrains Mono`, `Roboto Mono`, or `Inter` with `tnum` enabled) for frequencies (up to `1 Hz` / 10-digit precision for wideband & SHF coverage), S-meter scales, timestamps, and grid locators.
- **Secondary Sub-Line Readout** *(Split-Head Base Transceivers)*: Directly under the active/inactive VFO digits, display a compact secondary memory/preset reference line (e.g., `1 7.035.00 LSB`) in `#9FB0B8`.

### Scale & Hierarchy

| Role | Size (Desktop / Tablet) | Weight | Styling & Rules |
| :--- | :--- | :--- | :--- |
| **VFO Frequency** | `32px – 44px` | `600` (SemiBold) | `tabular-nums`, tight tracking (`-0.02em`), MHz/kHz/10Hz groups separated by `.` with optional dimmed sub-kHz digits |
| **Screen / Modal Title** | `14px – 16px` | `600` | Centered in header bar, uppercase for hardware-parity screens (`FUNCTION`, `SET`, `RX HISTORY`) |
| **List Item / Callsign** | `16px – 18px` | `500` | High-contrast `#F4F7F9` (or `#06080A` on `#58A0C8` selection) |
| **Control / Softkey Label** | `13px – 15px` | `600` | Centered uppercase (`EDGE`, `HOLD`, `CENT/FIX`, `RX>CS`) |
| **Telemetry / Badge** | `11px – 12px` | `600` | Meter ticks (`1 3 5 7 9 +20 +40 +60`), micro-badges (`GW`, `GPS`, `OBJ`, `TM`) |

---

## 5. Layout Architecture & Responsive Scaling

In the `480×272` captures, every screen fits into **four canonical layout archetypes**. Rather than locking modern apps to `480×272`, use these archetypes as **adaptive structural patterns**:

### 5.1 Screen Archetypes

1. **Operating Dashboard** *(Main VFO + Scope / Audio / Meter / Picture)*
   - **Top Status Strip**: `TX`/`RX` badge, Mode pill (`USB`/`FM`/`DV`), Filter pill (`FIL1`/`FIL2`) + passband graphic, Memory/VFO indicator, Clock, `SD`/`M-CH`/`kHz` pills.
   - **Primary Readout Zone**: Large Frequency (or `TO`/`FROM` digital voice routing block) + compact `S/Po` bar meter.
   - **Instrument Viewport**: Spectrum + Waterfall, Audio Scope (FFT + Waveform), Full Meter Cluster (`S/Po`, `ALC`, `COMP`, `SWR`, `Id`, `Vd`, `TEMP`), SWR Graph, RTTY Decode, or Picture TX/RX.
   - **Bottom Softkey Bar**: 5 equal-width contextual actions (`< 1 >`, `EDGE`, `HOLD`, `CENT/FIX`, `EXPD/SET`), expanding to 7 on `>= 720px` cockpits.

2. **List & Settings View** *(SET, MEMORY, NEAR REPEATER, PLAY FILES, RX HISTORY)*
   - **Header Bar**: Title + `page/total` counter (`1/26`, `2/51`).
   - **Main Content Area**: 4 visible rows on compact screens (expanding to 8–12+ rows on desktop/tablet) with a 1px vertical divider on the right.
   - **Right Navigation Rail** *(Touch/Embedded)*: `▲` Up, `▼` Down, and `↩` Back buttons. On desktop/web, this rail can collapse into a standard scrollbar + keyboard/wheel navigation + top-left or ESC Back, while remaining visible in touch/tablet modes.

3. **5×2 Grid Menu & Function Matrix** *(MENU, FUNCTION)*
   - **App Launcher (`MENU`)**: 2 rows × 5 columns of icon + label tiles with pagination dots (`1`, `2`) and bottom-right `↩` Back.
   - **Function Matrix (`FUNCTION`)**: 2 rows × 5 columns of live toggle tiles (`P.AMP/ATT`, `AGC`, `NOTCH`, `NB`, `NR`, `IP+`, `VOX`, `COMP`, `1/4`, `MONI`), showing both **function name** and **current state** (`OFF`, `ON`, `MID`, `FAST`).

4. **Contextual Overlays & Keypads**
   - **Left Vertical Cyan-Framed Quick Rail** *(800×480 / Desktop & Tablet)*: A slim vertical stack of 6–8 live status/toggle tiles along the left edge (`ANT`, `P.AMP`, `ATT`, `DIGI-SEL`, `IP+`, `AGC`, `COMP`) where active tiles light up with the `#00A6B4` cyan border.
   - **Right-Side Quick Drawer**: Slides over the right ~20–25% of the scope for rotary-encoder/slider adjustments (`RF POWER`, `MIC GAIN`, `PBT1/PBT2`, `BACKLIGHT`) without hiding the frequency or S-meter.
   - **Dedicated Companion Utility Sub-Pane** *(Split-Head Secondary Display Pattern)*: On wide/multi-pane views, reserve an auxiliary panel for **Filter/Passband Envelope** graphics, **Multi-Function Meters**, or a **3×4 Quick Preset Register** so operators never obscure the primary scope.
   - **Touch Assist Magnified Overlay** *(Mobile / In-Vehicle Mode)*: An on-demand, high-contrast modal with oversized `56–64px+` tap targets for critical adjustments (Mode, Band/Zone, Step, `TO`/`FROM`) during mobile, gloved, or across-the-room operation. **Background Dimming Rule:** When Touch Assist is open, the inactive background **must dim substantially** (a near-opaque `#000000` scrim at `92–96%` opacity, optionally paired with `backdrop-filter: blur(6px)`) so underlying scopes, meters, and digits cannot create visual noise that obscures the touch buttons or the `✕ CLOSE` button. Keep the `✕ CLOSE` button crisp, bordered, and clearly separated from action tiles.
   - **Floating Keypads & Pickers**: Centered `Band Stacking Register` (3×3 or 3×4 grid + `F-INP`), `F-INP` numeric pad, `Mode` picker, and `OK / CANCEL` confirmation dialogs.
   - **Transient HUD Toast**: Small centered pill over the scope (`NB ON`, `NOTCH AN`) that auto-dismisses after ~1.5s.

### 5.2 Dual-Channel / Dual-Zone Operating Pattern
*(Synthesized from Dual-Receiver Base Cockpits, Mobile Dual-Banders, and Handhelds)*

When an interface monitors two channels, VFOs, or zones simultaneously (`MAIN` + `SUB` or `A` + `B`):
- **Luminance Separation**: The active channel renders primary digits in `#F4F7F9`, uses the full-gradient `#2D5276→#132E47` mode pill, and displays active `TX`/`RX`/`BUSY` badges; the inactive channel dims digits to `#6E7781`/`#9FB0B8` and shifts pills/meters to muted `#171B20`.
- **Orientation-Aware Split**:
  - **Landscape / Tablet / Desktop**: Left/right side-by-side split with a centered emerald `DUAL-W` (or `DUAL`) badge and `LOCAL` + `UTC` dual clock in the header.
  - **Portrait Mobile / Handheld**: Vertical `A`-over-`B` stack separated by a `1px` `#2C333B` divider.
- **Dual-Scope Coding**: Tag the two views with `[M]` (crimson `#EF233C`) and `[S]` (emerald `#16E04A`) header/cursor badges, and highlight the currently focused scope pane with an amber/gold frame (`#8C8214` / `#E8A820`) while keeping the inactive pane in `#2C333B`.

### 5.3 Responsive Breakpoints

| Target Form Factor | Width | Layout Adaptation |
| :--- | :--- | :--- |
| **Compact / Embedded** | `< 600px` | Single-pane view; 4-row lists + right rail; 5-button softkey bar; `44px` minimum touch targets. |
| **Mobile Portrait** | `360px – 599px` | Vertical `A`-over-`B` dual-channel stack; Scope below readout; convert 5×2 grids to 2×5 scrollable tiles; keep `TX` & Frequency pinned; support **Touch Assist** modal. |
| **Tablet / Companion** | `600px – 1024px` | Side-by-side dual-channel or VFO + Utility Sub-Pane; optional Left Quick Rail; 5–7 softkeys; persistent Quick Drawer on right edge. |
| **Desktop / Shack Monitor** | `> 1024px` | Multi-pane cockpit: Left Quick Rail + Dual VFO/Analog Meters top + Dual/Wide Scope center + 7-softkey bar + Auxiliary Utility Sub-Pane (Filter Envelope / Band Register / RX History); native scroll + keyboard shortcuts replace the `▲/▼` rail. |

---

## 6. Component Specifications

### 6.1 Badges & Status Pills
- **Mode Pill (`USB`, `LSB`, `FM`, `DV`, `CW`, `RTTY`)**: `4px` radius (`3px` native), vertical navy-slate gradient (`#2D5276` → `#132E47`), `1px` `#485A6E` border, `#F4F7F9` Semibold text.
- **Filter Pill (`FIL1`, `FIL2`, `FIL3`)**: `4px` radius, charcoal gradient (`#222830` → `#0F1215`), `1px` `#3E4650` border. Pair with a minimalist passband trapezoid SVG when space permits.
- **TX / RX & Asserted State Indicators** *(see `asserted-indicator capture` vs. `standby-indicator capture`)*:
  - **Standby / Armed (Unasserted)**: Dark/transparent `#000000` interior with a `1px` colored outline and matching colored text (e.g., `#E81020` / `#EF233C` for `TX` standby, `#16E04A` for `RX`, `#58A0C8` for cooling/info).
  - **Asserted / Active**: When an indicator is actively asserted (such as active `TX`), **invert the fill to the solid primary color** of that control (`#E81020` / `#EF233C` for `TX`, `#0D5C24` / `#16E04A` for `RX`, `#58A0C8` for primary-cyan alerts) and switch **both the text and the `1px` outer outline to crisp white (`#F8FCF8` / `#F4F7F9`)**. This high-contrast white-on-solid-color inversion makes asserted states unmistakable even in peripheral vision.
- **Micro-Badges (`GW`, `GPS`, `OBJ`, `TM`, `AFC`)**: `1px` bordered `3px` radius tags, `11px` uppercase, `#F4F7F9` or `#9FB0B8`.

### 6.2 Action Softkeys & Toggle Tiles
- **Softkey Button**: Charcoal surface (`#222830` → `#0F1215`), `1px` `#3E4650` border, `4px` radius, `1px` inner top-edge highlight (`rgba(255,255,255,0.06)`). Minimum height `36px` desktop / `44px` touch.
- **Function Toggle Tile**:
  - **Inactive**: `#202420` → `#0F1215` vertical gradient, `1px` `#3E4650` border, `4–6px` radius, `#F4F7F9` title, `#6E7781` state (`OFF`).
  - **Active**: `#202420` → `#171B20` fill, **`2px` `#00A6B4` cyan border with subtle outer glow (`0 0 8px rgba(0, 166, 180, 0.35)`)**, `#F4F7F9` title, `#9FB0B8` or `#00A6B4` state (`ON`, `MID`, `FAST`).
  - **Disabled**: `#0B0D10` fill, `1px` `#1E2329` border, `#3B424A` text.

### 6.3 Telemetry Meters (Analog, Segmented & Calibrated)
- **Segmented Bar Meters** *(Standard / Edgewise)*: Discrete vertical ticks (`2–3px` wide, `1–2px` gap) over `#171B20` unlit track — preserves the classic radio instrument feel and makes peak-hold and scale alignment effortless.
  - `S / Po`: `#1A73E8`–`#58A0C8` (S1–S9 / 0–50%), `#EF233C` (`+20/+40/+60 dB` / 50–100%).
  - `ALC` / `SWR` / `Id` / `Vd` / `TEMP`: Include a `1.5px` `#EF233C` under-bar threshold line marking the safe operating limit (e.g., `SWR > 2.0`, `TEMP HOT`, `Vd < 11.5V`).
- **Dual Semicircular Analog Needle Meters** *(Dual-Receiver Base Cockpits)*: Optional side-by-side curved arc dials (`MAIN` + `SUB`) with white primary ticks, `#EF233C` overload arc (`+20/+40/+60 dB`), multi-scale inner arcs (`Po`, `SWR`, `ALC`, `Vd`, `Id`), and a glowing bottom-left-pivoted pointer needle.
- **Calibrated Numeric + Bar Readout** *(Wideband SDR Receivers)*: Pairs a slim segmented bar with a high-precision `tabular-nums` numeric value (e.g., `-62.8 dBm`, `52.6 dBu`) for engineering/diagnostic screens.

### 6.4 Interactive Envelope & Memory Scope Instruments
- **Filter / Passband Envelope Overlay** *(Secondary Utility Displays & Filter Popups)*: Vector trapezoid passband drawn over an active spectrum slice showing Bandwidth (`BW`), Shift (`SFT` / Twin-PBT edges in `#58A0C8`), and a downward notch marker (`N` in `#E8A820` / `#EF233C`), paired with quick `FIL` / `SHARP-SOFT` / `MN` buttons. Applicable beyond RF to any deadband, hysteresis, or stage-curve visualization.
- **Channel / Memory Scope** *(Dual-Band Mobile Band Scopes)*: Plots `N` discrete channels, presets, or sensors as vertical activity bars directly above a synchronized per-channel waterfall history strip.

### 6.5 Digital Voice Routing Block & RX History Cards
- **Routing Block (`TO` / `FROM`)**: Two-row structured table with `1px` `#3E4650` border. Left column (`56–72px`) holds the `TO` (icon) and `FROM` (`#58A0C8` filled cell with `#06080A` text) labels; right column holds the reflector/callsign and repeater frequency + `DUP-` offset.
- **RX History Card**: Displays `RXnn` index, mode (`DV`), micro-badges (`GW`, `GPS`, `OBJ`), callsign + suffix, `→TARGET`, location/message, a **vector compass rose** (`N/E/S/W` ring with `#EF233C` directional needle) + distance (`69.8mi`), a **travel-mode icon** (pedestrian, car, truck, home), repeater/timestamp, and `RX>CS` / `DETAIL` action buttons.

### 6.6 Inline Sliders & Adjustment Drawers
- **List/Modal Slider** *(e.g., `SSB RX Bass`, `Beep Level`)*: Horizontal `#171B20` track with `1px` `#3E4650` border, filled from left (or center-zero for EQ) in `#58A0C8` (or `#E8A820` amber when adjusted/active), flanked by `-` and `+` step buttons (`44×44px` on touch).

### 6.7 Portable, SHF & Hardware-Class Indicators
- **Top-Bar Telemetry Icons**: Segmented battery gauge (`#16E04A` green), Bluetooth & Wi-Fi/Network glyphs, `GNSS / 1PPS` lock badge, `SD` storage badge (`#1A73E8`), and optional `LOCAL + UTC` dual clock.
- **Scope Mode Edge Badges**: Left-edge stacked `FIX` / `SCR` tags alongside `SCROLL-F` / `CENT-F` (`#8C8214`) pills.

---

## 7. Interaction, Ergonomics & Safety Rules

1. **Zero-Jitter Tuning**: Frequency readouts, S-meters, and timers must always use `tabular-nums` so digits never shift horizontally during rapid updates.
2. **TX Safety Interlocks**: Any control that keys the transmitter (`PICT TX`, `TX ALL`, `PTT`) must use a distinct crimson `#EF233C` accent or require an explicit confirmation dialog for multi-block/long transmissions (e.g., *"Will transmitting remaining blocks."* → `OK` / `CANCEL`).
3. **Rotary & Keyboard Parity**: Every slider, frequency digit, and list should support mouse wheel / arrow keys / encoder steps in addition to touch/click, with a visible `#58A0C8` focus state.
4. **Shallow Navigation**: Keep critical RF controls (Mode, Filter, Band, RF Power, NB/NR/Notch) within **1–2 taps** of the main operating screen.

---

## 8. Quick Implementation Checklist (Do / Don't)

- **DO** use `#000000` / `#0F1215` dark surfaces with `#58A0C8` steel-cyan active highlights and `#00A6B4` cyan toggle borders.
- **DO** use shallow `3–4px` fillets and subtle `180deg` vertical tonal gradients (`#222830 → #0F1215` for softkeys, `#2D5276 → #132E47` for mode pills) with flat `#58A0C8` for selected list rows.
- **DO** use segmented tick meters (`S/Po`, `ALC`, `SWR`, `Vd`, `TEMP`) with red threshold under-bars.
- **DO** keep `TX` crimson (`#EF233C`) and `RX` emerald (`#16E04A`) unmistakable at a glance — and when any status indicator is **asserted**, fill it with its solid primary color and switch both the text and `1px` outline to white (`#F8FCF8`).
- **DO** substantially dim the inactive background (`92–96%` `#000000` scrim + optional blur) behind Touch Assist and modal overlays so underlying telemetry never competes with touch targets or the `✕ CLOSE` button.
- **DON'T** hardcode a `480×272` aspect ratio or paginate desktop lists into 4-row chunks when vertical space is available.
- **DON'T** use heavy multi-stop bevel gradients or pixelated bitmap fonts — use crisp `1px` borders, subtle 2-stop tonal fills, and scalable vector/SVG graphics.
