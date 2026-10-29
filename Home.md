# 🏠 Welcome to the HALO Button Card Wiki

**HALO Button Card** is an advanced open-source card suite for [Home Assistant](https://www.home-assistant.io/), crafted with a refined **Liquid Glass / HOLM** aesthetic, dynamic ambient halos, and zero YAML requirement.

<p align="center">
  <img src="screenshots/01-hero-dashboard-volets.png" alt="HALO Button Card Dashboard" width="100%"/>
</p>

---

## 💎 Visual Experience & Design Principles

The suite is engineered around four core pillars :
1. **Liquid Glass Elegance** : Frosted glassmorphism backdrop blur (`16px saturate(180%)`), deep obsidian gradients, and delicate specular borders.
2. **Calibrated Height (68 px)** : Universal, constant 68 px footprint shared by `halo-cover-card` and `halo-light-card` for pixel-perfect vertical alignment in `sections` and `grid` layouts.
3. **State-Reactive Ambient Halos** : Instant visual feedback through dynamic 3-stage colored glowing borders reflecting real-time physical device states (positions, RGB colors, Kelvin temperatures).
4. **Turnkey No-YAML Experience** : Full visual form editor (`<ha-form>`) integration, including native entity filtering, 2D RGB color wheel, and direct toggle switches.

<p align="center">
  <img src="screenshots/10-mobile-view-volets.png" alt="HALO Button Card Mobile View" width="55%"/>
</p>

---

## 💡 Lighting Suite (`halo-light-card`)

The new **HALO Light Card** delivers a unified, clutter-free lighting tile with dynamic glow, integrated Liquid Glass horizontal slider, and tactile micro-controls:

<p align="center">
  <img src="screenshots/11-state-light-on.png" alt="HALO Light Card — State ON" width="75%"/>
</p>

| State | Status | Sample Glow | Preview |
| :--- | :--- | :---: | :---: |
| **Allumé (ON)** | Lumineux • `80 %` • `2700 K` | `#26c6da` / RGB réel | <img src="screenshots/11-state-light-on.png" alt="Lumière Allumée" width="280"/> |
| **Éteint (OFF)** | Éteint | `#64748b` (Sombre) | <img src="screenshots/12-state-light-off.png" alt="Lumière Éteinte" width="280"/> |
| **Curseur Interactif** | Réglage en direct `0-100 %` | Fluide / Haptique | <img src="screenshots/13-slider-interaction.png" alt="Curseur Interactif" width="280"/> |

---

## 🎨 Reactive State Palette (Cover Card)

| State | Status | Sample Glow | Preview |
| :--- | :--- | :---: | :---: |
| **Closed** | Position `0%` | `#e2e8f0` | <img src="screenshots/02-state-closed.png" alt="Volet Fermé" width="240"/> |
| **Open** | Position `100%` | `#6ad2e6` | <img src="screenshots/03-state-open.png" alt="Volet Ouvert" width="240"/> |
| **Partial** | Position `1% - 99%` | `#d4fb78` | <img src="screenshots/04-state-partial.png" alt="Volet Partiel" width="240"/> |
| **Moving** | Traveling up / down | `#f59e0b` | <img src="screenshots/05-state-moving.png" alt="Volet en Mouvement" width="240"/> |

---

## 📑 Wiki Documentation Index

1. [Architecture & Moteur d'Éclairage Unifié](Light-Card-Engine.md)
   - Prise en charge des ampoules dimmables, RGB et température Kelvin.
   - Conversion Planckienne Kelvin $\rightarrow$ RGB et curseur tactile Liquid Glass Pointer Events.
2. [Architecture & Algorithme Asynchrone de Course](Architecture-and-Shutter-Engine.md)
   - Comment fonctionne l'algorithme `_voletHelper` pour les micromodules Zigbee (NodOn SIN-4-RS-20).
   - Gestion des temps de grâce, de la gigue de trames et de la fin de course déterministe.
3. [Moteur de Thèmes en Cascade](Cascading-Theme-Engine.md)
   - Résolution descendante des couleurs (Carte $\rightarrow$ Vue $\rightarrow$ Dashboard $\rightarrow$ Palette HOLM par défaut).
   - Utilisation sans aucun helper (`input_select`) obligatoire pour une distribution HACS simplifiée.
4. [Architecture en DOM Persistant](Persistent-DOM-Architecture.md)
   - Explication de l'élimination des clignotements et fiabilisation des clics à 100 %.
   - Différence avec les composants standard basés sur `innerHTML`.
5. [Guide de Configuration No-YAML](Visual-UI-Configuration.md)
   - Découverte native dans le sélecteur de cartes (`window.customCards`).
   - Utilisation des éditeurs `<ha-form>` pour volets, éclairages et séparateurs.

---

## 👥 Co-Engineering Attribution

- 👤 **Architect & Lead**: **Pierrick (MilesTEG1)** — Vision, UI/UX HOLM Liquid Glass, banc d'essai réel.
- 🤖 **Co-Engineering**: **IDA / Antigravity Agent (Google DeepMind)** — TypeScript architecture, high-performance DOM engine, Zigbee NodOn algorithms.
