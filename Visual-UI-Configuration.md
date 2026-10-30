<p align="right">
  <a href="Configuration-Graphique-UI">🇫🇷 Voir la version française</a> | <b>🇬🇧 English</b>
</p>

# 🎨 Visual UI Configuration Guide (<ha-form> & Zero YAML)

The **HALO Button Card** suite is crafted for the modern era of Home Assistant, where customizing dashboard cards should be intuitive, fast, and accessible directly through the web interface without writing or copy-pasting complex YAML chunks.

Every component in the suite integrates a native visual configuration form powered by Home Assistant's official `<ha-form>` engine.

<p align="center">
  <img src="screenshots/23-card-picker-discovery-all-cards.png" alt="Home Assistant Card Picker with HALO Suite" width="90%"/>
</p>

---

## 🔍 1. Native Card Picker Discovery

Upon registration, all components advertise themselves in `window.customCards` with `preview: true`.

When clicking **Add Card** in any Lovelace dashboard, HALO cards appear immediately with their visual preview thumbnails:
- **`HALO Cover Card`**: Smart controller for roller shutters and cover groups.
- **`HALO Light Card`**: Unified lighting tile for dimmers, RGB bulbs, and light groups.
- **`HALO Button Card`**: Universal multi-purpose button in horizontal or vertical layouts.
- **`HALO Separator Card`**: Sleek section divider with neon trace and collapsible accordion.
- **`HALO Cover Color Card`**: Turnkey 2×2 matrix to configure 4 shutter state colors.
- **`HALO Palette Card`**: Interactive 2×8 swatch grid for the 16 official HOLM shades.

<p align="center">
  <img src="screenshots/09-card-picker-discovery.png" alt="HALO Card Discovery in Lovelace" width="90%"/>
</p>

Simply click on the desired tile to open its visual form pre-filled with sensible defaults and local entities.

---

## 🎛️ 2. Cover Card Editor & High-Precision 2D Color Wheel

The visual editor for **HALO Cover Card** puts all controls at your fingertips:

<p align="center">
  <img src="screenshots/06-editor-cover-card-general.png" alt="Cover Card Editor" width="48%"/>
  &nbsp;
  <img src="screenshots/07-editor-cover-color-wheel.png" alt="2D Color Wheel Dialog" width="48%"/>
</p>

### Key GUI Features:
- **Filtered Entity Autocomplete**: Dropdown automatically constrained to `cover.*` entities and groups.
- **Custom Display Name**: Override technical IDs with clean frosted titles.
- **High-Precision 2D Color Wheel**:
  - Click any color preview square to open Home Assistant's native picker dialog.
  - Interactively drag across the 2D saturation/hue spectrum.
  - Adjust light intensity via the bottom slider.
  - Directly enter hex color codes (`#26c6da`) or tweak individual RGB channels (0 to 255).

---

## 💡 3. Light Card Editor (`halo-light-card`)

The visual editor for **HALO Light Card** centralizes all ergonomic switches in a clean form:

<p align="center">
  <img src="screenshots/14-editor-light-card.png" alt="Light Card Editor" width="80%"/>
</p>

- **Automatic domain filtering** on `light.*` entities.
- **One-click toggle switches**:
  - `use_light_color`: Dynamic halo mirroring of real bulb RGB/Kelvin values.
  - `show_slider`: Toggle interactive Liquid Glass brightness bar.
  - `show_brightness_btn`: Enable rapid brightness stepping (33% ➔ 67% ➔ 100%).
  - `show_temp_btn`: Enable rapid Kelvin stepping (2700K ➔ 4000K ➔ 5500K).
  - `show_power_btn`: Enable instant power toggle.

---

## 🔲 4. Universal Button Card Editor (`halo-button-card`)

<p align="center">
  <img src="screenshots/20-editor-button-card.png" alt="Button Card Editor" width="80%"/>
</p>

- **Layout Selector**: Switch seamlessly between `horizontal` (wide banner) and `vertical` (square ambient tile).
- **Tactile Action Assignment**: Select action types (*call-service*, *toggle*, *more-info*, *navigate*).
- **Split Icon Action**: Configure distinct tap actions for the square icon container.

---

## 📑 5. Section Separator Editor (`halo-separator-card`)

<p align="center">
  <img src="screenshots/17-editor-separator-with-or-badge.png" alt="Separator Card Editor" width="80%"/>
</p>

- **Interactive MDI Icon Lookup**: Instant icon preview as you search.
- **Neon Color Selection**: Pick the gradient accent line color via 2D wheel or HOLM presets.
- **Accordion Configuration**: Toggle collapsible drawer mode, set button labels (*Hide* / *Show*), and bind an `input_boolean` helper.

---

## 🔄 6. Bi-Directional YAML Code Editor

For advanced users who prefer versioning, auditing, or batch copy-pasting:
- Click **Show Code Editor** at the bottom of any visual editor.
- View clean, indented YAML without unnecessary metadata.
- Modifying YAML and switching back to **Show Visual Editor** immediately updates the GUI form with zero desynchronization.
