<p align="right">
  <a href="Home">🇫🇷 Voir la version française</a> | <b>🇬🇧 English</b>
</p>

# 🏠 Welcome to the HALO Button Card Wiki

**HALO Button Card** is a turnkey, open-source Lovelace card suite for [Home Assistant](https://www.home-assistant.io/). Built according to the high-standard principles of the **HALO Design System (*Liquid Glass*)**, it blends frosted glassmorphism aesthetics with dynamic, state-reactive specular luminous borders (**HALO**).

<p align="center">
  <img src="screenshots/01-hero-dashboard-volets.png" alt="HALO Button Card — Liquid Glass Dashboard" width="100%"/>
</p>

---

## 💎 Visual Philosophy & HALO Principles

The HALO suite is engineered around 5 core design pillars:

1. **Modern Liquid Glass Aesthetic (Frosted Glassmorphism)**:
   - Multi-layered dark translucent backdrop with optical blur: `backdrop-filter: blur(16px) saturate(180%)`.
   - Deep obsidian gradient fill (`linear-gradient(135deg, rgba(255,255,255,0.06), rgba(255,255,255,0.01))`).
   - Ultra-thin specular light border simulating polished beveled crystal.

2. **Universal Calibrated Height (68 px)**:
   - Both `halo-cover-card` and `halo-light-card` share a strict, calibrated **68 px vertical footprint**.
   - Completely eliminates layout shifts during dashboard load.
   - Ensures pixel-perfect alignment across 2-column or 3-column `grid` and `sections` Lovelace views.

3. **3-Layer Dynamic Ambient Halos**:
   - Radiates state-reactive lighting: soft ambient perimeter glow, intense inner neon trace, and crisp surface specular highlight.
   - Instantly adjusts to physical hardware state: cover positions (closed, open, partial, moving) or real bulb output (RGB spectrum / Kelvin temperature).

4. **Integrated Visual Editors (Zero YAML Required)**:
   - Every component embeds an official Home Assistant `<ha-form>` editor.
   - Assisted entity selectors with domain filtering, Material Design Icons (MDI) lookup, and **High-Precision 2D Color Wheel** with hex input and RGB sliders.
   - Advanced users retain full declarative flexibility in raw YAML.

5. **Persistent DOM Architecture (High Performance)**:
   - Unlike cards that rewrite `innerHTML` on every state tick, HALO initializes its Shadow DOM once and selectively mutates changed attributes.
   - Zero SVG icon flickering, rock-solid 60 FPS fluidity, and 100% guaranteed touch tap registration on mobile devices.

---

## 📱 Mobile Experience & Tactile Ergonomics

Designed from the ground up for smooth touch interactions on smartphones, tablets, and wall-mounted touchscreens:

<p align="center">
  <img src="screenshots/10-mobile-view-volets.png" alt="HALO Button Card Mobile View" width="55%"/>
</p>

- **Calibrated touch targets**: Dedicated 40×40 px micro-buttons with instant haptic visual feedback.
- **High-contrast frosted typography**: Crisp white titles and percentages readable under any ambient lighting.
- **Instant responsiveness**: Local optimistic state updates eliminate perceived network latency.

---

## 📦 The 6 Native Components of the Suite

| Component | Role & Highlights | Detailed Guide |
| :--- | :--- | :---: |
| 🪟 **`custom:halo-cover-card`** | Intelligent cover controller, smooth slider, 4 state colors, and Zigbee NodOn async engine. | [View Guide](Component-Halo-Cover-Card) |
| 💡 **`custom:halo-light-card`** | Unified 68 px lighting tile, Liquid Glass slider, RGB/Kelvin detection, and rapid cycle controls. | [View Guide](Component-Halo-Light-Card) |
| 🔲 **`custom:halo-button-card`** | Universal button (horizontal wide or vertical ambient square), split touch actions, and sub-buttons. | [View Guide](Component-Halo-Button-Card) |
| 📑 **`custom:halo-separator-card`** | Section divider with neon trace, collapsible accordion, grids, and customizable button guide. | [View Guide](Component-Halo-Separator-Card) |
| 🎨 **`custom:halo-cover-color-card`** | Turnkey 2×2 matrix to customize cover state colors linked to input_text helpers. | [View Guide](Component-Halo-Cover-Color-Card) |
| 🌈 **`custom:halo-palette-card`** | Interactive 2×8 swatch grid featuring the 16 official HALO shades with active indicator. | [View Guide](Component-Halo-Palette-Card) |

---

## 🎨 Official HALO Color Palette (16 Shades)

HALO cards natively embed the official **HALO** color palette:

| HALO Shade | Hex Code | HALO Shade | Hex Code |
| :--- | :---: | :--- | :---: |
| **Cyan** | `#26c6da` | **Corail Pêche** | `#fb923c` |
| **Bleu Céleste** | `#38bdf8` | **Rose Rubis** | `#f43f5e` |
| **Saphir Océan** | `#2f86ff` | **Rose Bonbon** | `#f472b6` |
| **Menthe Givrée** | `#00e5a3` | **Fuchsia Néon** | `#d946ef` |
| **Émeraude** | `#10b981` | **Améthyste** | `#a855f7` |
| **Vert Lime** | `#84cc16` | **Violet Nuit** | `#8b5cf6` |
| **Jaune Soleil** | `#facc15` | **Blanc Glace** | `#e2e8f0` |
| **Ambre Doré** | `#f59e0b` | **Orange Flamme** | `#ff5a1f` |

<p align="center">
  <img src="screenshots/22-palette-card-16-shades.png" alt="Official HALO 16-shade palette" width="85%"/>
</p>

---

## 📥 Installation Guide

### Method 1: Via HACS (Recommended)

1. Open **HACS** in your Home Assistant web interface.
2. Click the three-dots menu (**⋮**) in the top right corner and select **Custom repositories**.
3. Fill in:
   - **Repository**: `https://github.com/MilesTEG1/HALO-Button-Card`
   - **Type**: `Dashboard`
4. Click **Add**, locate **HALO Button Card** in the list, and click **Download**.
5. Hard-refresh your browser (`Ctrl + F5` or `Cmd + Shift + R` on macOS).

### Method 2: Manual Installation (Lovelace Resource)

1. Download the latest compiled `halo-button-card.js` bundle from the [Releases](https://github.com/MilesTEG1/HALO-Button-Card/releases) page.
2. Copy the file into your Home Assistant `/config/www/` directory (via Samba, SSH, or File Editor).
3. Navigate to **Settings ➔ Dashboards ➔ Resources**.
4. Click **Add Resource**:
   - **URL**: `/local/halo-button-card.js?v=1.2.0`
   - **Resource type**: `JavaScript Module`
5. Save and refresh your Lovelace interface.

---

## 🛠️ Visual Discovery & Card Picker

All components automatically register within Home Assistant's native card picker with live interactive previews:

<p align="center">
  <img src="screenshots/23-card-picker-discovery-all-cards.png" alt="Home Assistant Card Picker featuring all HALO cards" width="90%"/>
</p>

Check out our **[Visual UI Configuration Guide](Visual-UI-Configuration)** to learn more about the `<ha-form>` visual editors and the 2D color wheel.

---

## 👥 Authors & Co-Engineering

- 👤 **Architect & Lead Designer**: **Pierrick (MilesTEG1)** — Product vision, HALO design system, hardware field testing, and tactile ergonomics.
- 🤖 **DevOps & Frontend Co-Engineer**: **IDA / Antigravity Agent (Google DeepMind)** — TypeScript Web Components architecture, Persistent DOM rendering engine, and asynchronous algorithms.

### 🙏 Acknowledgments & Inspirations

Special thanks to the projects that inspired the initial concept of this card suite:
- **[Kaaribou](https://github.com/kaaribou)** and his **HOLM** cards for the initial *Liquid Glass* visual inspiration, dark glassmorphism aesthetics, and glowing accents.
- **[RomRider](https://github.com/custom-cards/button-card)** and the iconic **[`custom:button-card`](https://github.com/custom-cards/button-card)**, which served as our original prototyping foundation before re-engineering the entire suite into standalone native TypeScript Web Components.
