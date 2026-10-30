<p align="right">
  <a href="Component-Halo-Cover-Color-Card">🇬🇧 View English version</a>
</p>

# 🎨 Composant : Halo Cover Color Card (`custom:halo-cover-color-card`)

La carte **Halo Cover Color Card** est un composant de configuration visuelle clé en main conçu pour gérer et ajuster en un coup d'œil les teintes associées aux 4 états physiques des volets roulants au sein de votre écosystème domotique.

<p align="center">
  <img src="screenshots/21-cover-color-card.png" alt="Halo Cover Color Card — Matrice 2x2" width="75%"/>
</p>

---

## ✨ Caractéristiques Majeures

- 🔲 **Matrice 2×2 Prête à l'Emploi** : Regroupe harmonieusement les 4 états cardinaux des volets (*Volet Fermé*, *Volet Partiel*, *Volet Ouvert*, *En Mouvement*).
- 🏷️ **Indicateurs Chromatiques en Direct** : Affiche pour chaque état son icône, son libellé et une pastille chromatique interactive reflétant fidèlement la valeur en cours.
- 🔗 **Liaison Directe avec les Entités `input_text`** : Se synchronise nativement avec vos helpers de configuration de thèmes Home Assistant.
- ⚡ **Interaction Tactile Simplifiée** : Un simple clic sur une cellule ouvre la modale de réglage rapide pour sélectionner une nouvelle teinte ou saisir un code hexadécimal.
- 🎨 **Éditeur Visuel Dédié** : Prise en charge native de `<ha-form>` pour assigner vos entités sans saisir de YAML.

---

## ⚙️ Référence Complète des Paramètres YAML

| Paramètre | Type | Valeur par défaut | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Obligatoire** | Doit être `custom:halo-cover-color-card`. |
| `title` | `string` | `Couleurs des Volets` | Titre d'en-tête de la carte. |
| `icon` | `string` | `mdi:window-shutter-cog`| Icône de la boîte d'en-tête. |
| `color` | `string` | `#26c6da` | Couleur du halo spéculaire de la tuile. |
| `closed_entity` | `string` | *optionnel* | Entité `input_text` stockant la couleur de volet fermé. |
| `partial_entity` | `string` | *optionnel* | Entité `input_text` stockant la couleur de volet partiel. |
| `open_entity` | `string` | *optionnel* | Entité `input_text` stockant la couleur de volet ouvert. |
| `moving_entity` | `string` | *optionnel* | Entité `input_text` stockant la couleur de volet en mouvement. |
| `closed_name` | `string` | `Volet Fermé` | Libellé affiché pour l'état fermé. |
| `partial_name` | `string` | `Volet Partiel` | Libellé affiché pour l'état partiel. |
| `open_name` | `string` | `Volet Ouvert` | Libellé affiché pour l'état ouvert. |
| `moving_name` | `string` | `En Mouvement` | Libellé affiché pour l'état en déplacement. |
| `closed_icon` | `string` | `mdi:window-shutter` | Icône associée à l'état fermé. |
| `partial_icon`| `string` | `mdi:window-shutter-alert`| Icône associée à l'état partiel. |
| `open_icon` | `string` | `mdi:window-shutter-open` | Icône associée à l'état ouvert. |
| `moving_icon` | `string` | `mdi:swap-vertical-bold` | Icône associée à l'état en mouvement. |

---

## 📝 Exemple Pratique de Configuration YAML

```yaml
type: custom:halo-cover-color-card
title: "Couleurs d'États des Volets Roulants"
icon: mdi:window-shutter-cog
color: '#26c6da'
closed_entity: input_text.couleur_volet_ferme
partial_entity: input_text.couleur_volet_partiel
open_entity: input_text.couleur_volet_ouvert
moving_entity: input_text.couleur_volet_en_mouvement
```

---

## 🎛️ Éditeur Graphique Visuel

Grâce au composant `<ha-form>`, associez vos entités `input_text` d'un simple clic grâce aux menus déroulants filtrés de l'éditeur de configuration visuel.
