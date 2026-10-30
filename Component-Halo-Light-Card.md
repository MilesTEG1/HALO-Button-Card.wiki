<p align="right">
  <a href="Composant-Halo-Light-Card">🇫🇷 Voir la version française</a>
</p>

# 💡 Component: Halo Light Card (`custom:halo-light-card`)

The **Halo Light Card** is the unified lighting tile of the HALO suite. Built to replace bulky YAML boilerplates with a refined, tactile Web Component, it delivers real-time bulb color detection, dynamic specular glow, and intuitive micro-controls.

<p align="center">
  <img src="screenshots/11-state-light-on.png" alt="Halo Light Card — State ON" width="75%"/>
</p>

---

## ✨ Key Features

- 🎯 **Universal Calibrated Height (68 px)**: Exactly matches the shutter card height for clean vertical alignment in multi-column layouts.
- 🌈 **Dynamic Real-Color Halo (`use_light_color`)**: Border glow and Liquid Glass highlights mirror the exact emitted light output (hardware RGB or Kelvin temperature).
- 🎛️ **Tactile Liquid Glass Slider**: Smooth real-time brightness adjustment (0-100%) directly from the card face with visual feedback.
- ⚡ **Adaptive Rapid Cycle Micro-Buttons**:
  - **Brightness Cycle** (`show_brightness_btn`): Step instantly between 33%, 67%, and 100%.
  - **Kelvin Temperature Cycle** (`show_temp_btn`): Step instantly between 2700K (warm white), 4000K (neutral white), and 5500K (daylight).
  - **Instant Power Switch** (`show_power_btn`): Quick ON/OFF toggle without opening dialogs.
- 🏷️ **Frosted Info Badges**: Subtle brightness percentage and Kelvin temperature badges.
- 🎨 **Visual Editor**: Full native `<ha-form>` support for zero-YAML customization.

---

## 🎨 State Gallery & Visual Preview

| State | Status | Glow Shade | Visual Preview |
| :--- | :--- | :---: | :---: |
| **Active (ON)** | Emitting light • `80 %` • `2700 K` | Dynamic RGB / Theme Shade | <img src="screenshots/11-state-light-on.png" alt="Light On" width="280"/> |
| **Standby (OFF)** | Idle | `#64748b` (Dark Slate Gray) | <img src="screenshots/12-state-light-off.png" alt="Light Off" width="280"/> |
| **Slider Interaction** | Live drag adjustment | Real-time dynamic glow | <img src="screenshots/13-slider-interaction.png" alt="Slider active" width="280"/> |

---

## ⚙️ YAML Configuration Reference

| Parameter | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Required** | Must be `custom:halo-light-card`. |
| `entity` | `string` | **Required** | Target light entity (`light.*`) or group. |
| `name` | `string` | *friendly_name* | Custom card display name. |
| `icon` | `string` | *auto* | Custom MDI icon (e.g. `mdi:ceiling-light`, `mdi:lamp`). |
| `use_light_color` | `boolean` | `true` | Dynamically tints the halo with real hardware RGB / Kelvin data. |
| `color_on` | `string` | *theme color* | Fallback color when ON (if `use_light_color: false`). |
| `color_off` | `string` | `#64748b` | Halo color when the light is OFF. |
| `border_width` | `number` | `1` | Border halo thickness in pixels. |
| `theme_entity` | `string` | *auto* | `input_select` helper driving view color theme. |
| `show_slider` | `boolean` | `true` | Shows or hides the interactive horizontal slider. |
| `show_brightness` | `boolean` | `true` | Shows the brightness percentage badge. |
| `show_kelvin` | `boolean` | `true` | Shows the Kelvin temperature badge (if supported). |
| `show_brightness_btn` | `boolean` | `true` | Enables the rapid brightness stepping button (33% ➔ 67% ➔ 100%). |
| `show_temp_btn` | `boolean` | `true` | Enables the rapid Kelvin temperature stepping button (2700K ➔ 4000K ➔ 5500K). |
| `show_power_btn` | `boolean` | `true` | Enables the quick ON/OFF toggle button. |
| `tap_action` | `object` | *toggle* | Action executed when tapping the card face. |
| `hold_action` | `object` | *more-info* | Action executed on press-and-hold (500 ms). |

---

## 📝 Practical YAML Examples

### 1. Dynamic Hardware RGB & Kelvin Mirroring
```yaml
type: custom:halo-light-card
entity: light.living_room_ceiling
name: Living Room Ceiling
use_light_color: true
show_slider: true
```

### 2. Fixed HOLM Accent Color
```yaml
type: custom:halo-light-card
entity: light.hallway_sconce
name: Hallway Sconce
use_light_color: false
color_on: '#26c6da'          # Cyan HOLM
show_temp_btn: false         # Non-Kelvin white bulb
```

### 3. Light Group Controller
```yaml
type: custom:halo-light-card
entity: light.all_living_room_lights
name: Entire Living Room
icon: mdi:chandelier
show_brightness_btn: true
show_power_btn: true
tap_action:
  action: toggle
```

---

## 🎛️ Visual Configuration (UI)

The visual editor presents all options cleanly with intuitive toggles and dropdowns:

<p align="center">
  <img src="screenshots/14-editor-light-card.png" alt="Light Card Editor" width="80%"/>
</p>
