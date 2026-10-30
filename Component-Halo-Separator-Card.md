<p align="right">
  <a href="Composant-Halo-Separator-Card">🇫🇷 Voir la version française</a>
</p>

# 📑 Component: Halo Separator Card (`custom:halo-separator-card`)

The **Halo Separator Card** cleanly structures Home Assistant dashboards by demarcating rooms, zones, and categories. Featuring an eye-catching signature neon gradient trace and an optional collapsible accordion section, it replaces complex YAML templates with an elegant Web Component.

<p align="center">
  <img src="screenshots/15-separator-mode-simple.png" alt="Halo Separator Card — Simple Mode" width="80%"/>
</p>

---

## ✨ Key Features

- 🌟 **Continuous Neon Gradient Trace**: Delicate glowing line in your chosen HOLM shade providing depth and visual hierarchy.
- 🗂️ **Collapsible Accordion Section (`collapsible`)**: Interactive pill button (*Hide ⌃* / *Show ⌄*) allowing users to fold or expand auxiliary content, legends, or instructions.
- 🎛️ **State Persistence (`toggle_entity`)**: Optional binding to an `input_boolean` to persist folded/expanded states across screen refreshes.
- 📐 **Modular Internal Grid (1, 2, or 3 Columns)**: Responsive layout for nested content.
- 📖 **Customizable Button Guide & Legend (`legend_items`)**: Built-in 2×2 or custom grid explaining tactile actions for neighboring cards (icons, brightness steps, Kelvin temperatures).
- 🎨 **Visual GUI Editor**: Clean `<ha-form>` editor to adjust titles, icons, colors, and accordion options.

---

## 🎨 Dual Operating Modes

| Mode | Configuration | Visual Preview |
| :--- | :--- | :---: |
| **Simple Separator** | `collapsible: false` | <img src="screenshots/15-separator-mode-simple.png" alt="Simple Mode" width="450"/> |
| **Expanded Accordion (Legend & Grid)** | `collapsible: true` | <img src="screenshots/16-separator-accordion-expanded.png" alt="Expanded Accordion Mode" width="450"/> |

---

## ⚙️ YAML Configuration Reference

| Parameter | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Required** | Must be `custom:halo-separator-card`. |
| `name` / `title` | `string` | `Section` | Section title in semi-bold frosted white. |
| `icon` | `string` | `mdi:bookmark` | Material Design Icon (MDI). |
| `color` | `string` | `#26c6da` | Neon trace and icon accent color (Hex or HOLM shade). |
| `theme_entity` | `string` | *optional* | `input_select` helper driving dynamic view color. |
| `collapsible` | `boolean` | `false` | Enables collapsible accordion drawer with pill toggle button. |
| `initial_collapsed`| `boolean` | `false` | When `true`, accordion starts in folded state. |
| `label_on` | `string` | `Masquer` | Pill button text when expanded. |
| `label_off` | `string` | `Afficher` | Pill button text when collapsed. |
| `toggle_entity` | `string` | *optional* | `input_boolean` helper to persist open/closed state. |
| `columns` | `number` | `2` | Number of columns in internal grid (1, 2, or 3). |
| `content` | `string` | *optional* | Text or Markdown content rendered inside the accordion. |
| `legend_items` | `boolean` / `array` | *auto* | Enables default 2×2 button guide or custom items list. |

---

## 📝 Practical YAML Examples

### 1. Clean Minimal Divider
```yaml
type: custom:halo-separator-card
name: Ground Floor
icon: mdi:home-floor-0
color: Cyan HOLM # or #26c6da
```

### 2. Collapsible Section with State Persistence
```yaml
type: custom:halo-separator-card
name: Living Room & Dining
icon: mdi:sofa
color: Ambre Doré
collapsible: true
initial_collapsed: true
label_on: Collapse ⌃
label_off: Details ⌄
toggle_entity: input_boolean.show_living_room_details
columns: 2
content: "Centralized controls for ambient lighting and roller shutters."
```

### 3. Separator with Full Button Guide
```yaml
type: custom:halo-separator-card
name: Living Room Lighting
icon: mdi:lightbulb-group
color: '#26c6da'
collapsible: true
expanded: true
legend_items:
  - icon: mdi:lightbulb
    label: Left Tap
    desc: Direct power ON / OFF toggle
  - badge: 30%
    label: Brightness Tap
    desc: Step cycle 33% ➔ 67% ➔ 100%
  - badge: 2700K
    label: Temperature Tap
    desc: Step cycle warm ➔ neutral ➔ cool
  - icon: mdi:dots-vertical
    label: Title Tap
    desc: Open detailed controls popup
```

---

## 🎛️ Visual Configuration (UI)

<p align="center">
  <img src="screenshots/17-editor-separator-with-or-badge.png" alt="Separator Card Editor" width="80%"/>
</p>
