<p align="right">
  <a href="Component-Halo-Button-Card">🇬🇧 View English version</a>
</p>

# 🔲 Composant : Halo Button Card (`custom:halo-button-card`)

La carte **Halo Button Card** est le bouton polyvalent universel de la suite HALO. Conçue pour remplacer élégamment les configurations YAML interminables basées sur `custom:button-card`, elle apporte le style **Liquid Glass**, des lueurs spéculaires dynamiques et des interactions tactiles avancées tout en restant 100 % configurable via l'éditeur visuel.

<p align="center">
  <img src="screenshots/18-button-card-horizontal.png" alt="Halo Button Card — Disposition Horizontale" width="70%"/>
</p>

---

## ✨ Caractéristiques Majeures

- 📐 **Deux Dispositions Clés (`layout`)** :
  - **Horizontal (`horizontal`)** : Format large optimisé pour les déclencheurs de scénarios, barres d'actions globales et extinction générale de pièces.
  - **Vertical (`vertical`)** : Format d'ambiance carré (type tuile compacte) avec icône supérieure centrée, idéal pour les ambiances lumineuses, scènes et raccourcis de pièces.
- 🎯 **Actions Tactiles Dissociées (Multi-Zones)** :
  - Action sur le **corps de la carte** (`tap_action`, `hold_action`, `double_tap_action`).
  - Action indépendante exclusive sur le **bouton d'icône carré** (`icon_tap_action`), permettant par exemple de basculer l'état (*toggle*) sur l'icône tout en ouvrant une modale (*more-info*) au clic sur le texte.
- 🎛️ **Sous-Boutons Intégrés (`sub_buttons`)** : Intégration de micro-boutons secondaires avec badges, icônes et actions dédiées directement à l'intérieur de la tuile.
- ⚠️ **Boîtes de Confirmation Natives** : Prise en charge des fenêtres d'avertissement de sécurité (ex. confirmation avant extinction générale).
- 🎨 **Éditeur Graphique Complet** : Prise en charge intégrale de `<ha-form>` avec sélecteur de layout, champs d'actions et choix de teintes HOLM.

---

## 🎨 Comparatif des Dispositions Visuelles

| Disposition | Layout | Rendu Visuel |
| :--- | :---: | :---: |
| **Large Horizontal** | `horizontal` | <img src="screenshots/18-button-card-horizontal.png" alt="Mode Horizontal" width="400"/> |
| **Ambiance Carré Vertical** | `vertical` | <img src="screenshots/19-button-card-vertical.png" alt="Mode Vertical" width="300"/> |

---

## ⚙️ Référence Complète des Paramètres YAML

| Paramètre | Type | Valeur par défaut | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Obligatoire** | Doit être `custom:halo-button-card`. |
| `name` / `title` | `string` | *optionnel* | Titre principal affiché en blanc givré. |
| `label` / `subtitle` | `string` | *optionnel* | Sous-titre ou description atténuée. |
| `icon` | `string` | `mdi:gesture-tap-button` | Icône Material Design Icons (MDI). |
| `layout` | `string` | `horizontal` | Disposition : `horizontal` ou `vertical`. |
| `text_align` | `string` | *auto* | Alignement du texte : `left`, `center` ou `right`. |
| `color` / `halo_color`| `string` | *couleur thème* | Couleur du halo spéculaire et de l'icône (Hex ou nom HOLM). |
| `entity` | `string` | *optionnel* | Entité Home Assistant liée (pour suivi d'état ou bascule). |
| `theme_entity` | `string` | *optionnel* | Entité `input_select` pour synchronisation de palette de vue. |
| `tap_action` | `object` | *toggle* | Action au clic simple sur le corps de la carte. |
| `hold_action` | `object` | *none* | Action au maintien prolongé (500 ms). |
| `double_tap_action` | `object` | *none* | Action au double clic rapide. |
| `icon_tap_action` | `object` | *optionnel* | Action dissociée exclusive au clic sur le carré de l'icône. |
| `sub_buttons` | `array` | `[]` | Liste de sous-boutons intégrés (`icon`, `badge`, `color`, `tap_action`). |

---

## 📝 Exemples Pratiques de Configuration YAML

### 1. Extinction Générale avec Demande de Confirmation
```yaml
type: custom:halo-button-card
name: Éteindre Toutes les Lumières
label: Extinction générale de l'ensemble de la maison
icon: mdi:lightbulb-off
color: Orange Flamme
layout: horizontal
tap_action:
  action: call-service
  service: light.turn_off
  target:
    entity_id:
      - light.lumieres_salon
      - light.lumieres_cuisine
      - light.lumieres_chambres
  confirmation:
    text: "⚠️ Confirmer l'extinction totale de tous les éclairages ?"
```

### 2. Bouton d'Ambiance Scène en Format Vertical Carré
```yaml
type: custom:halo-button-card
name: Ambiance Cinéma
label: Salon TV (40% • 2200K)
icon: mdi:movie-open
color: Cyan HOLM
layout: vertical
tap_action:
  action: call-service
  service: scene.turn_on
  target:
    entity_id: scene.salon_cinema
```

### 3. Bouton avec Clic Dissocié sur l'Icône
```yaml
type: custom:halo-button-card
name: Climatisation Salon
label: Actuellement en mode Confort (21.5°C)
icon: mdi:air-conditioner
color: Bleu Céleste
layout: horizontal
tap_action:
  action: more-info
  entity: climate.climatisation_salon
icon_tap_action:
  action: call-service
  service: climate.toggle
  target:
    entity_id: climate.climatisation_salon
```

---

## 🎛️ Éditeur Graphique Visuel

L'éditeur de **Halo Button Card** permet de configurer l'ensemble des titres, icônes, dispositions et actions tactiles sans écrire de code :

<p align="center">
  <img src="screenshots/20-editor-button-card.png" alt="Éditeur de Halo Button Card" width="80%"/>
</p>

- **Sélecteur de layout** : Bascule en un clic entre présentation horizontale et verticale.
- **Paramétrage des actions** : Menu déroulant pour assigner les services (*call-service*), navigations ou dialogues natifs.
