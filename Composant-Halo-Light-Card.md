<p align="right">
  <a href="Component-Halo-Light-Card">🇬🇧 View English version</a>
</p>

# 💡 Composant : Halo Light Card (`custom:halo-light-card`)

La carte **Halo Light Card** est le composant de contrôle d'éclairage unifié de la suite HALO. Conçue pour remplacer à la fois les tuiles basiques et les configurations YAML surchargées, elle offre une expérience lumineuse interactive, fluide et réactive à la couleur réelle émise par l'ampoule.

<p align="center">
  <img src="screenshots/11-state-light-on.png" alt="Halo Light Card — État Allumé" width="75%"/>
</p>

---

## ✨ Caractéristiques Majeures

- 🎯 **Hauteur Calibrée Universelle (68 px)** : Calibrage millimétré identique à la carte volet pour un alignement vertical parfait en grille 2 ou 3 colonnes.
- 🌈 **Halo Réactif à la Couleur Réelle (`use_light_color`)** : Le halo spéculaire et les reflets Liquid Glass adoptent en direct la teinte exacte émise par l'ampoule (données matérielles RVB ou température Kelvin).
- 🎛️ **Jauge Slider Tactile Liquid Glass** : Ajustement fluide du niveau d'intensité (0-100 %) directement depuis la tuile, avec retour haptique visuel.
- ⚡ **Micro-Commandes Adaptatives par Cycle Rapide** :
  - **Cycle de Luminosité** (`show_brightness_btn`) : Bascule en un clic entre 33 %, 67 % et 100 %.
  - **Cycle de Température Kelvin** (`show_temp_btn`) : Bascule en un clic entre 2700 K (blanc chaud), 4000 K (blanc neutre) et 5500 K (lumière du jour).
  - **Interrupteur Instantané** (`show_power_btn`) : Bascule ON/OFF rapide sans ouvrir la fenêtre contextuelle.
- 🏷️ **Badges d'Informations Givrés** : Affichage discret du pourcentage de luminosité et de la température Kelvin en cours.
- 🎨 **Éditeur Visuel Dédié** : Prise en charge native de `<ha-form>` pour une configuration complète sans YAML.

---

## 🎨 Galerie des États et Rendu Visuel

| État | Statut Lumineux | Teinte du Halo | Aperçu Visuel |
| :--- | :--- | :---: | :---: |
| **Allumé (ON)** | Lumière active • `80 %` • `2700 K` | Couleur RGB réelle ou Teinte Thème | <img src="screenshots/11-state-light-on.png" alt="Lumière Allumée" width="280"/> |
| **Éteint (OFF)** | Veille passive | `#64748b` (Gris Ardoise Sombre) | <img src="screenshots/12-state-light-off.png" alt="Lumière Éteinte" width="280"/> |
| **Interaction Slider** | Glissement tactile du doigt | Halo dynamique temps réel | <img src="screenshots/13-slider-interaction.png" alt="Slider en cours" width="280"/> |

---

## ⚙️ Référence Complète des Paramètres YAML

| Paramètre | Type | Valeur par défaut | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Obligatoire** | Doit être `custom:halo-light-card`. |
| `entity` | `string` | **Obligatoire** | `entity_id` de l'ampoule (`light.*`) ou du groupe d'éclairage. |
| `name` | `string` | *friendly_name* | Nom d'affichage personnalisé sur la carte. |
| `icon` | `string` | *auto* | Icône MDI (ex. `mdi:ceiling-light`, `mdi:lamp`). |
| `use_light_color` | `boolean` | `true` | Teinte dynamiquement le halo et les lueurs avec la couleur réelle RGB / Kelvin. |
| `color_on` | `string` | *couleur thème* | Couleur appliquée lorsque la lumière est allumée (si `use_light_color: false`). |
| `color_off` | `string` | `#64748b` | Couleur du halo lorsque la lumière est éteinte. |
| `border_width` | `number` | `1` | Épaisseur du liseré néon spéculaire en pixels. |
| `theme_entity` | `string` | *auto* | `input_select` pilotant dynamiquement la couleur de vue. |
| `show_slider` | `boolean` | `true` | Affiche la jauge slider horizontale interactive. |
| `show_brightness` | `boolean` | `true` | Affiche le badge textuel avec le pourcentage de luminosité. |
| `show_kelvin` | `boolean` | `true` | Affiche le badge textuel avec la température Kelvin (si supportée). |
| `show_brightness_btn` | `boolean` | `true` | Affiche le micro-bouton de cycle rapide d'intensité (33% ➔ 67% ➔ 100%). |
| `show_temp_btn` | `boolean` | `true` | Affiche le micro-bouton de cycle rapide Kelvin (2700K ➔ 4000K ➔ 5500K). |
| `show_power_btn` | `boolean` | `true` | Affiche le bouton Marche / Arrêt rapide. |
| `tap_action` | `object` | *toggle* | Action au clic sur la carte (*toggle*, *more-info*, *call-service*...). |
| `hold_action` | `object` | *more-info* | Action au clic maintenu (500 ms). |

---

## 📝 Exemples Pratiques de Configuration YAML

### 1. Configuration Nominale Automatique (Teinte RGB Dynamique)
```yaml
type: custom:halo-light-card
entity: light.plafonnier_salon
name: Plafonnier Salon
use_light_color: true
show_slider: true
```

### 2. Configuration Épurée avec Teinte HOLM Fixe
```yaml
type: custom:halo-light-card
entity: light.applique_couloir
name: Applique Couloir
use_light_color: false
color_on: '#26c6da'          # Cyan HOLM
show_temp_btn: false         # Ampoule blanche fixe (non Kelvin)
```

### 3. Contrôle d'un Groupe de Lumières avec Cycle Rapide
```yaml
type: custom:halo-light-card
entity: light.lumieres_sejour_toutes
name: Éclairage Séjour Complet
icon: mdi:chandelier
show_brightness_btn: true
show_power_btn: true
tap_action:
  action: toggle
```

---

## 🎛️ Éditeur Graphique Visuel

L'éditeur visuel de **HALO Light Card** regroupe tous les contrôles sous forme de cases à cocher, listes et champs simples :

<p align="center">
  <img src="screenshots/14-editor-light-card.png" alt="Éditeur de la carte Éclairage" width="80%"/>
</p>

- **Sélecteur d'entités avec autocomplétion** : Filtrage automatique sur le domaine `light.*`.
- **Interrupteurs visuels** : Activation/désactivation en un clic des boutons rapides, des badges de pourcentage et de la détection de couleur RGB matérielle.
