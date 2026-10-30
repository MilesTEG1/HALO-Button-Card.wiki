<p align="right">
  <a href="Composant-Halo-Button-Card">🇫🇷 Voir la version française</a>
</p>

# 🔲 Component: Halo Button Card (`custom:halo-button-card`)

The **Halo Button Card** is the universal, multi-purpose tile of the HALO suite. Designed as a clean replacement for verbose `custom:button-card` configurations, it delivers **Liquid Glass** elegance, dynamic specular halos, and split-action tactile targets while remaining 100% GUI configurable.

<p align="center">
  <img src="screenshots/18-button-card-horizontal.png" alt="Halo Button Card — Horizontal Layout" width="70%"/>
</p>

---

## ✨ Key Features

- 📐 **Dual Core Layouts (`layout`)**:
  - **Horizontal (`horizontal`)**: Wide format ideal for master triggers, global scene toggles, and room all-off actions.
  - **Vertical (`vertical`)**: Compact ambient square format with centered top icon, ideal for moods, media shortcuts, and room navigation.
- 🎯 **Split Touch Action Zones**:
  - Main body action (`tap_action`, `hold_action`, `double_tap_action`).
  - Independent action on the **square icon button** (`icon_tap_action`), allowing you to toggle an entity on the icon while opening a details popup on the card text.
- 🎛️ **Integrated Sub-Buttons (`sub_buttons`)**: Embed secondary micro-buttons with badges, custom icons, and independent tap actions inside the tile.
- ⚠️ **Native Confirmation Dialogs**: Security prompts to prevent accidental triggers (e.g. all-off confirmation).
- 🎨 **Visual GUI Editor**: Comprehensive `<ha-form>` configuration interface with layout selectors and action dropdowns.

---

## 🎨 Layout Comparison

| Layout | Setting | Visual Preview |
| :--- | :---: | :---: |
| **Wide Horizontal** | `horizontal` | <img src="screenshots/18-button-card-horizontal.png" alt="Horizontal Layout" width="400"/> |
| **Compact Vertical Square** | `vertical` | <img src="screenshots/19-button-card-vertical.png" alt="Vertical Layout" width="300"/> |

---

## ⚙️ YAML Configuration Reference

| Parameter | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Required** | Must be `custom:halo-button-card`. |
| `name` / `title` | `string` | *optional* | Primary card title in frosted white. |
| `label` / `subtitle` | `string` | *optional* | Muted subtitle or status description. |
| `icon` | `string` | `mdi:gesture-tap-button` | Material Design Icon (MDI). |
| `layout` | `string` | `horizontal` | Layout style: `horizontal` or `vertical`. |
| `text_align` | `string` | *auto* | Text alignment: `left`, `center`, or `right`. |
| `color` / `halo_color`| `string` | *theme color* | Border halo and icon color (Hex or HOLM shade). |
| `entity` | `string` | *optional* | Linked Home Assistant entity for state tracking or toggle. |
| `theme_entity` | `string` | *optional* | `input_select` helper for dynamic theme sync. |
| `tap_action` | `object` | *toggle* | Tap action on the card body. |
| `hold_action` | `object` | *none* | Press-and-hold action (500 ms). |
| `double_tap_action` | `object` | *none* | Double tap action. |
| `icon_tap_action` | `object` | *optional* | Independent tap action exclusive to the icon box. |
| `sub_buttons` | `array` | `[]` | Secondary micro-buttons (`icon`, `badge`, `color`, `tap_action`). |

---

## 📝 Practical YAML Examples

### 1. Global All-Off Button with Confirmation
```yaml
type: custom:halo-button-card
name: Turn Off All Lights
label: Global shutdown across the entire home
icon: mdi:lightbulb-off
color: Orange Flamme
layout: horizontal
tap_action:
  action: call-service
  service: light.turn_off
  target:
    entity_id:
      - light.living_room_lights
      - light.kitchen_lights
      - light.bedroom_lights
  confirmation:
    text: "⚠️ Confirm turning off all house lights?"
```

### 2. Ambient Cinema Scene (Vertical Square)
```yaml
type: custom:halo-button-card
name: Cinema Mode
label: Living Room (40% • 2200K)
icon: mdi:movie-open
color: Cyan HOLM
layout: vertical
tap_action:
  action: call-service
  service: scene.turn_on
  target:
    entity_id: scene.living_room_cinema
```

### 3. Split Icon / Card Action Setup
```yaml
type: custom:halo-button-card
name: AC Climate
label: Comfort Mode (21.5°C)
icon: mdi:air-conditioner
color: Bleu Céleste
layout: horizontal
tap_action:
  action: more-info
  entity: climate.living_room_ac
icon_tap_action:
  action: call-service
  service: climate.toggle
  target:
    entity_id: climate.living_room_ac
```

---

## 🎛️ Visual Configuration (UI)

<p align="center">
  <img src="screenshots/20-editor-button-card.png" alt="Button Card Editor" width="80%"/>
</p>
