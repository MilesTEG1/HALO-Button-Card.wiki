<p align="right">
  <a href="Composant-Halo-Cover-Color-Card">🇫🇷 Voir la version française</a>
</p>

# 🎨 Component: Halo Cover Color Card (`custom:halo-cover-color-card`)

The **Halo Cover Color Card** is a dedicated configuration tile providing an intuitive 2×2 matrix to view, manage, and fine-tune colors associated with the 4 physical states of roller shutters across your Home Assistant setup.

<p align="center">
  <img src="screenshots/21-cover-color-card.png" alt="Halo Cover Color Card — 2x2 Matrix" width="75%"/>
</p>

---

## ✨ Key Features

- 🔲 **Turnkey 2×2 Matrix**: Neatly organizes the 4 cardinal shutter states (*Shutter Closed*, *Shutter Partial*, *Shutter Open*, *Moving*).
- 🏷️ **Live Chromatic Badges**: Each cell features an icon, descriptive label, and interactive color badge reflecting current helper values.
- 🔗 **Direct Binding to `input_text` Entities**: Seamlessly synchronizes with your Home Assistant theme configuration helpers.
- ⚡ **Tactile Setting Modal**: Tapping any state cell opens a quick edit dialog to pick a new color or input hex codes.
- 🎨 **Visual GUI Editor**: Built-in `<ha-form>` editor to link helpers without manual YAML.

---

## ⚙️ YAML Configuration Reference

| Parameter | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Required** | Must be `custom:halo-cover-color-card`. |
| `title` | `string` | `Couleurs des Volets` | Header title of the card. |
| `icon` | `string` | `mdi:window-shutter-cog`| Header icon. |
| `color` | `string` | `#26c6da` | Specular border halo color. |
| `closed_entity` | `string` | *optional* | `input_text` entity storing closed state color. |
| `partial_entity` | `string` | *optional* | `input_text` entity storing partial state color. |
| `open_entity` | `string` | *optional* | `input_text` entity storing open state color. |
| `moving_entity` | `string` | *optional* | `input_text` entity storing moving state color. |
| `closed_name` | `string` | `Volet Fermé` | Display label for closed state. |
| `partial_name` | `string` | `Volet Partiel` | Display label for partial state. |
| `open_name` | `string` | `Volet Ouvert` | Display label for open state. |
| `moving_name` | `string` | `En Mouvement` | Display label for moving state. |
| `closed_icon` | `string` | `mdi:window-shutter` | Icon for closed state. |
| `partial_icon`| `string` | `mdi:window-shutter-alert`| Icon for partial state. |
| `open_icon` | `string` | `mdi:window-shutter-open` | Icon for open state. |
| `moving_icon` | `string` | `mdi:swap-vertical-bold` | Icon for moving state. |

---

## 📝 Practical YAML Example

```yaml
type: custom:halo-cover-color-card
title: "Roller Shutter State Colors"
icon: mdi:window-shutter-cog
color: '#26c6da'
closed_entity: input_text.shutter_color_closed
partial_entity: input_text.shutter_color_partial
open_entity: input_text.shutter_color_open
moving_entity: input_text.shutter_color_moving
```
