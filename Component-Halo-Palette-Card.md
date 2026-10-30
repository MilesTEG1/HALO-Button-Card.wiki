<p align="right">
  <a href="Composant-Halo-Palette-Card">🇫🇷 Voir la version française</a>
</p>

# 🌈 Component: Halo Palette Card (`custom:halo-palette-card`)

The **Halo Palette Card** is the official interactive color swatch card of the HALO suite. Designed as an elegant Liquid Glass tactile grid, it showcases the 16 signature shades of the **HOLM Design System** and enables users to switch the color atmosphere of an entire dashboard with a single tap.

<p align="center">
  <img src="screenshots/22-palette-card-16-shades.png" alt="Halo Palette Card — 16 HOLM Shades" width="85%"/>
</p>

---

## ✨ Key Features

- 🎨 **Complete 16 HOLM Swatch Gallery**: Cleanly displays all official shades (from Cyan HOLM to Ice White) with live color dots and hex codes.
- 📐 **Responsive Tactile Grid (2 Columns × 8 Rows)**: Balanced, compact footprint suited for sidebar views or setting dashboards.
- 🔗 **Direct `input_select` Binding**: Seamless bidirectional synchronization with theme helpers (`input_select.couleur_theme_*`).
- ✔️ **Active Selection Indicator**: Features a frosted checkmark badge (✓) and amplified specular glow on the currently active shade.
- ⚡ **Instant Theme Switching (Zero Latency)**: Tapping any swatch immediately calls `input_select.select_option`, re-theming dependent cards in real time.

---

## 🎨 Built-in 16 HOLM Palette Reference

| HOLM Shade | Hex Code | Color Family |
| :--- | :---: | :--- |
| **Cyan HOLM** | `#26c6da` | Signature lagoon cyan |
| **Bleu Céleste** | `#38bdf8` | Bright azure blue |
| **Saphir Océan** | `#2f86ff` | Deep royal sapphire |
| **Menthe Givrée** | `#00e5a3` | Arctic frosted mint |
| **Émeraude** | `#10b981` | Vibrant emerald green |
| **Vert Lime** | `#84cc16` | Punchy lime green |
| **Jaune Soleil** | `#facc15` | Warm solar yellow |
| **Ambre Doré** | `#f59e0b` | Sunset golden amber |
| **Orange Flamme** | `#ff5a1f` | Intense flame orange |
| **Corail Pêche** | `#fb923c` | Soft coral peach |
| **Rose Rubis** | `#f43f5e` | Crisp ruby rose |
| **Rose Bonbon** | `#f472b6` | Pastel candy pink |
| **Fuchsia Néon** | `#d946ef` | Electric neon magenta |
| **Améthyste** | `#a855f7` | Crystal amethyst |
| **Violet Nuit** | `#8b5cf6` | Midnight twilight purple |
| **Blanc Glace** | `#e2e8f0` | Neutral pearl ice white |

---

## ⚙️ YAML Configuration Reference

| Parameter | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Required** | Must be `custom:halo-palette-card`. |
| `entity` | `string` | **Required** | `entity_id` of target `input_select` theme helper. |
| `title` | `string` | `Nuancier HOLM` | Optional header title. |
| `icon` | `string` | `mdi:palette-swatch` | Header icon. |
| `columns` | `number` | `2` | Grid column count (typically 2). |

---

## 📝 Practical YAML Examples

### 1. Palette Card for Lighting Theme
```yaml
type: custom:halo-palette-card
entity: input_select.couleur_theme_eclairages
title: "Lighting Palette"
columns: 2
```

### 2. Palette Card for Shutter Theme
```yaml
type: custom:halo-palette-card
entity: input_select.couleur_theme_ouvertures
title: "Cover Palette"
icon: mdi:palette-outline
columns: 2
```
