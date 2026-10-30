<p align="right">
  <a href="Component-Halo-Separator-Card">🇬🇧 View English version</a>
</p>

# 📑 Composant : Halo Separator Card (`custom:halo-separator-card`)

La carte **Halo Separator Card** structure visuellement vos tableaux de bord Home Assistant en délimitant élégamment les pièces et les thématiques. Dotée d'une ligne néon dégradée signature et d'un volet repliable accordéon optionnel, elle remplace avantageusement les anciens modèles YAML complexes de séparation.

<p align="center">
  <img src="screenshots/15-separator-mode-simple.png" alt="Halo Separator Card — Mode Simple" width="80%"/>
</p>

---

## ✨ Caractéristiques Majeures

- 🌟 **Ligne Néon Dégradée Continue** : Trait lumineux fin s'étirant avec élégance dans la teinte HOLM choisie, apportant du relief et de la hiérarchie visuelle.
- 🗂️ **Volet Repliable Accordéon (`collapsible`)** : Bouton pilule interactif (*Masquer ⌃* / *Afficher ⌄*) permettant d'escamoter ou de déployer des blocs d'informations, des légendes ou des guides d'usage.
- 🎛️ **Synchronisation d'État (`toggle_entity`)** : Liaison optionnelle avec un `input_boolean` pour mémoriser l'état ouvert/fermé de l'accordéon à travers les rechargements d'écran.
- 📐 **Grille Modulaire Interne (1, 2 ou 3 Colonnes)** : Agencement responsive des contenus secondaires intégrés.
- 📖 **Guide des Boutons & Légende Personnalisée (`legend_items`)** : Grille explicative intégrée pour documenter les fonctions tactiles des tuiles de la pièce (icônes, cycles de luminosité, température Kelvin).
- 🎨 **Éditeur Graphique Complet** : Formulaire `<ha-form>` intuitif pour personnaliser titres, icônes, couleurs et paramètres d'accordéon.

---

## 🎨 Les Deux Modes de Fonctionnement

| Mode | Configuration | Aperçu Visuel |
| :--- | :--- | :---: |
| **Séparateur Simple** | `collapsible: false` | <img src="screenshots/15-separator-mode-simple.png" alt="Mode Simple" width="450"/> |
| **Accordéon Déployé (Légende & Grille)** | `collapsible: true` | <img src="screenshots/16-separator-accordion-expanded.png" alt="Mode Accordéon Déployé" width="450"/> |

---

## ⚙️ Référence Complète des Paramètres YAML

| Paramètre | Type | Valeur par défaut | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Obligatoire** | Doit être `custom:halo-separator-card`. |
| `name` / `title` | `string` | `Section` | Titre textuel de la section affiché en blanc givré semi-gras. |
| `icon` | `string` | `mdi:bookmark` | Icône Material Design Icons (MDI). |
| `color` | `string` | `#26c6da` | Couleur de la ligne néon et de l'icône (Hex ou nom HOLM). |
| `theme_entity` | `string` | *optionnel* | `input_select` pilotant dynamiquement la teinte de la ligne. |
| `collapsible` | `boolean` | `false` | Active le volet repliable accordéon avec bouton pilule. |
| `initial_collapsed`| `boolean` | `false` | Si `true`, le volet démarre en position repliée. |
| `label_on` | `string` | `Masquer` | Texte du bouton pilule lorsque le volet est déplié. |
| `label_off` | `string` | `Afficher` | Texte du bouton pilule lorsque le volet est replié. |
| `toggle_entity` | `string` | *optionnel* | `input_boolean` pour persister l'état de l'accordéon. |
| `columns` | `number` | `2` | Nombre de colonnes de la grille interne (1, 2 ou 3). |
| `content` | `string` | *optionnel* | Texte ou contenu Markdown affiché à l'intérieur du volet. |
| `legend_items` | `boolean` / `array` | *auto* | Active la grille de légende par défaut ou une liste personnalisée. |

---

## 📝 Exemples Pratiques de Configuration YAML

### 1. Séparateur Épuré Minimaliste
```yaml
type: custom:halo-separator-card
name: Rez-de-Chaussée
icon: mdi:home-floor-0
color: Cyan HOLM # ou #26c6da
```

### 2. Séparateur avec Accordéon et Persistance d'État
```yaml
type: custom:halo-separator-card
name: Salon & Salle à Manger
icon: mdi:sofa
color: Ambre Doré
collapsible: true
initial_collapsed: true
label_on: Replier ⌃
label_off: Détails ⌄
toggle_entity: input_boolean.afficher_details_salon
columns: 2
content: "Pilotage centralisé des éclairages d'ambiance et des volets roulants du séjour."
```

### 3. Séparateur avec Guide des Boutons (Légende Complète)
```yaml
type: custom:halo-separator-card
name: Éclairages du Séjour
icon: mdi:lightbulb-group
color: '#26c6da'
collapsible: true
expanded: true
legend_items:
  - icon: mdi:lightbulb
    label: Clic Gauche
    desc: Allumage ou extinction directe
  - badge: 30%
    label: Clic Luminosité
    desc: Cycle rapide 33% ➔ 67% ➔ 100%
  - badge: 2700K
    label: Clic Température
    desc: Cycle blanc chaud ➔ neutre ➔ froid
  - icon: mdi:dots-vertical
    label: Clic Titre
    desc: Ouverture de la modale de réglages
```

---

## 🎛️ Éditeur Graphique Visuel

L'éditeur visuel de **Halo Separator Card** propose tous les interrupteurs pour piloter l'accordéon et la palette de couleur :

<p align="center">
  <img src="screenshots/17-editor-separator-with-or-badge.png" alt="Éditeur de Halo Separator Card" width="80%"/>
</p>

- **Saisie en direct du titre et recherche d'icônes MDI**.
- **Cases à cocher simples** pour activer le mode escamotable (`collapsible`) et l'état initial.
- **Roue chromatique 2D** pour sélectionner la couleur néon exacte.
