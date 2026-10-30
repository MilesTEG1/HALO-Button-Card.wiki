<p align="right">
  <a href="Composant-Halo-Cover-Card">🇫🇷 Voir la version française</a>
</p>

# 🪟 Component: Halo Cover Card (`custom:halo-cover-card`)

The **Halo Cover Card** is the premier component of the HALO suite dedicated to ergonomic, real-time control of motorized roller shutters, blinds, awnings, and cover groups in Home Assistant.

<p align="center">
  <img src="screenshots/01-hero-dashboard-volets.png" alt="Halo Cover Card Overview" width="95%"/>
</p>

---

## ✨ Key Features

- 🎯 **Calibrated Vertical Footprint (68 px)**: Consistent height eliminating layout shifts and delivering flawless symmetry in multi-column views.
- 🪟 **Smart 4-State Engine**: Immediate visual feedback differentiating closed, open, partial, and moving positions.
- ⚡ **Asynchronous Shutter Engine (`_voletHelper`)**: Tailored specifically for Zigbee micromodules (e.g. NodOn SIN-4-RS-20), avoiding premature color switching during motor travel.
- 🎛️ **Smooth Liquid Glass Slider & Tactile Micro-Buttons**: Horizontal progression slider paired with three tactile controls (*Close*, *Stop*, *Open*).
- 🎨 **Visual `<ha-form>` Editor & 2D Color Wheel**: Fully configurable via GUI without touching YAML.
- ⚡ **Persistent DOM**: Zero SVG icon flashing or redraw stutters.

---

## 🎨 4-State Gallery & Specular Halos

Each physical shutter state activates a distinctive 3-layer glowing border:

| State | Position | Glowing Halo | Visual Preview |
| :--- | :---: | :---: | :---: |
| **Closed** | `0 %` | `#e2e8f0` (Ice White / Ivory) | <img src="screenshots/02-state-closed.png" alt="Shutter Closed" width="300"/> |
| **Open** | `100 %` | `#6ad2e6` (Cyan HOLM) | <img src="screenshots/03-state-open.png" alt="Shutter Open" width="300"/> |
| **Partial** | `1 % to 99 %` | `#d4fb78` (Lime Green / Celestial) | <img src="screenshots/04-state-partial.png" alt="Shutter Partial" width="300"/> |
| **Moving** | Travel in progress | `#f59e0b` (Golden Amber) | <img src="screenshots/05-state-moving.png" alt="Shutter Moving" width="300"/> |

---

## 🧠 The Asynchronous Shutter Engine (`_voletHelper`)

### The Zigbee Hardware Challenge
On modern Zigbee micromodules (such as the **NodOn SIN-4-RS-20** or Tuya/Legrand equivalents):
1. When an open command is sent, the physical motor starts rotating immediately.
2. The module may take **2 to 4 seconds** before transmitting its first position report over the mesh network.
3. Home Assistant switches the `state` attribute to `open` as soon as the position exceeds 0%, even if the shutter is at 2% and will travel for 30 more seconds.
4. Without dedicated logic, cards prematurely switch to "partial" or "open" colors while the motor is still actively running.

### Deterministic Solution
The built-in `_voletHelper` singleton resolves this cleanly:
- **Optimistic Manual Marking (`markManualMove`)**: Upon clicking *Open* or *Close*, the card immediately enters the "moving" state and turns **Golden Amber** (`#f59e0b`) with zero network latency.
- **Initial Grace Window (`GRACE_MS = 4000`)**: Absorbs initial Zigbee controller delays.
- **Jitter Tolerance (`QUIET_MS = 3500`)**: Confirms motor stoppage only when position updates cease for more than 3.5 seconds.
- **Safety Timer (`MAX_AGE_MS = 30000`)**: Resets moving state automatically after 30 seconds as a fail-safe.

---

## ⚙️ YAML Configuration Reference

| Parameter | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Required** | Must be `custom:halo-cover-card`. |
| `entity` | `string` | **Required** | Target cover entity (`cover.*`) or group. |
| `name` | `string` | *friendly_name* | Custom display title on the card. |
| `icon` | `string` | *auto* | Custom MDI icon (e.g. `mdi:window-shutter`). |
| `color_closed` | `string` | `#FFB69C` | Halo color when position is 0% (Hex or HOLM shade). |
| `color_open` | `string` | `#96E1FF` | Halo color when position is 100% (Hex or HOLM shade). |
| `color_partial` | `string` | `#38bdf8` | Halo color for intermediate positions (1-99%). |
| `color_moving` | `string` | `#f59e0b` | Halo color while physical movement is active. |
| `border_width` | `number` | `1` | Border halo thickness in pixels. |
| `show_slider` | `boolean` | `true` | Toggle display of interactive horizontal slider. |
| `tap_action` | `object` | *more-info* | Action triggered when clicking the card body. |

> [!NOTE]
> In accordance with Home Assistant core guidelines, **no `device_id`** is ever used. Only stable textual `entity_id` references are accepted.

---

## 📝 Practical YAML Examples

### 1. Standard Turnkey Setup
```yaml
type: custom:halo-cover-card
entity: cover.living_room_shutter
name: Living Room Shutter
```

### 2. Custom HOLM 4-State Palette
```yaml
type: custom:halo-cover-card
entity: cover.bedroom_shutter
name: Master Bedroom
color_closed: '#e2e8f0'      # Ice White
color_open: '#26c6da'        # Cyan HOLM
color_partial: '#84cc16'     # Lime Green
color_moving: '#ff5a1f'      # Flame Orange
```

### 3. Cover Group Controller
```yaml
type: custom:halo-cover-card
entity: cover.all_ground_floor_shutters
name: Ground Floor Shutters
icon: mdi:window-shutter-auto
tap_action:
  action: more-info
```

---

## 🎛️ Visual Configuration (UI)

Click **Edit** on any card in Lovelace to launch the visual editor:

<p align="center">
  <img src="screenshots/06-editor-cover-card-general.png" alt="Cover Card Editor" width="48%"/>
  &nbsp;
  <img src="screenshots/07-editor-cover-color-wheel.png" alt="2D Color Wheel" width="48%"/>
</p>

1. **Entity Selector**: Dropdown filtered to `cover.*` entities.
2. **2D Color Wheel**: Click any color preview square to open Home Assistant's native 2D saturation/hue picker with hex input and RGB sliders.
