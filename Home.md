# 🏠 Welcome to the HALO Button Card Wiki

**HALO Button Card** is an advanced open-source card suite for [Home Assistant](https://www.home-assistant.io/), crafted with a refined **Liquid Glass / HOLM** aesthetic, dynamic ambient halos, and zero YAML requirement.

<p align="center">
  <img src="https://raw.githubusercontent.com/MilesTEG1/HALO-Button-Card/main/docs/screenshots/01-hero-dashboard-volets.png" alt="HALO Button Card Dashboard" width="100%"/>
</p>

---

## 💎 Visual Experience & Design Principles

The suite is engineered around three core pillars :
1. **Liquid Glass Elegance** : Frosted glassmorphism backdrop blur (`16px saturate(180%)`), deep obsidian gradients, and delicate specular borders.
2. **State-Reactive Ambient Halos** : Instant visual feedback through dynamic 3-stage colored glowing borders reflecting real-time physical device states.
3. **Turnkey No-YAML Experience** : Full visual form editor (`<ha-form>`) integration, including native entity filtering and high-precision 2D RGB color wheel.

<p align="center">
  <img src="https://raw.githubusercontent.com/MilesTEG1/HALO-Button-Card/main/docs/screenshots/10-mobile-view-volets.png" alt="HALO Button Card Mobile View" width="55%"/>
</p>

---

## 🎨 Reactive State Palette (Cover Card)

| State | Status | Sample Glow | Preview |
| :--- | :--- | :---: | :---: |
| **Closed** | Position `0%` | `#e2e8f0` | <img src="https://raw.githubusercontent.com/MilesTEG1/HALO-Button-Card/main/docs/screenshots/02-state-closed.png" alt="Volet Fermé" width="240"/> |
| **Open** | Position `100%` | `#6ad2e6` | <img src="https://raw.githubusercontent.com/MilesTEG1/HALO-Button-Card/main/docs/screenshots/03-state-open.png" alt="Volet Ouvert" width="240"/> |
| **Partial** | Position `1% - 99%` | `#d4fb78` | <img src="https://raw.githubusercontent.com/MilesTEG1/HALO-Button-Card/main/docs/screenshots/04-state-partial.png" alt="Volet Partiel" width="240"/> |
| **Moving** | Traveling up / down | `#f59e0b` | <img src="https://raw.githubusercontent.com/MilesTEG1/HALO-Button-Card/main/docs/screenshots/05-state-moving.png" alt="Volet en Mouvement" width="240"/> |

---

## 📑 Wiki Documentation Index

1. [Architecture & Algorithme Asynchrone de Course](Architecture-and-Shutter-Engine.md)
   - Comment fonctionne l'algorithme `_voletHelper` pour les micromodules Zigbee (NodOn SIN-4-RS-20).
   - Gestion des temps de grâce, de la gigue de trames et de la fin de course déterministe.
2. [Moteur de Thèmes en Cascade](Cascading-Theme-Engine.md)
   - Résolution descendante des couleurs (Carte $\rightarrow$ Vue $\rightarrow$ Dashboard $\rightarrow$ Palette HOLM par défaut).
   - Utilisation sans aucun helper (`input_select`) obligatoire pour une distribution HACS simplifiée.
3. [Architecture en DOM Persistant](Persistent-DOM-Architecture.md)
   - Explication de l'élimination des clignotements et fiabilisation des clics à 100 %.
   - Différence avec les composants standard basés sur `innerHTML`.
4. [Guide de Configuration No-YAML](Visual-UI-Configuration.md)
   - Découverte native dans le sélecteur de cartes (`window.customCards`).
   - Utilisation de l'éditeur `<ha-form>` avec roue chromatique 2D et sélecteurs de domaines.

---

## 👥 Co-Engineering Attribution

- 👤 **Architect & Lead**: **Pierrick (MilesTEG1)** — Vision, UI/UX HOLM Liquid Glass, banc d'essai réel.
- 🤖 **Co-Engineering**: **IDA / Antigravity Agent (Google DeepMind)** — TypeScript architecture, high-performance DOM engine, Zigbee NodOn algorithms.
