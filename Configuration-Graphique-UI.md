<p align="right">
  <a href="Visual-UI-Configuration">🇬🇧 View English version</a>
</p>

# 🎨 Guide de Configuration Graphique (UI & Zéro YAML)

La suite **HALO Button Card** est conçue pour l'ère moderne de Home Assistant où la personnalisation doit être simple, rapide et accessible directement depuis l'interface visuelle, sans obligation d'écrire ou de copier-coller des blocs de code YAML complexes.

Chaque composant de la suite intègre un éditeur graphique natif fondé sur le composant officiel `<ha-form>` de Home Assistant.

<p align="center">
  <img src="screenshots/23-card-picker-discovery-all-cards.png" alt="Sélecteur officiel Lovelace avec la suite complète HALO" width="90%"/>
</p>

---

## 🔍 1. Découverte Native dans le Sélecteur de Cartes (Card Picker)

Tous les composants s'enregistrent dès leur chargement dans l'objet global `window.customCards` avec le drapeau `preview: true`.

Lorsque vous cliquez sur **Ajouter une carte** dans n'importe quel tableau de bord Home Assistant, les composants HALO apparaissent immédiatement avec leurs aperçus visuels :

- **`HALO Cover Card`** : Carte de contrôle pour volets roulants et groupes d'ouvrants.
- **`HALO Light Card`** : Carte unifiée pour éclairages, variateurs et groupes de lampes.
- **`HALO Button Card`** : Bouton universel en disposition horizontale ou verticale d'ambiance.
- **`HALO Separator Card`** : Séparateur épuré de sections avec ligne néon et accordéon repliable.
- **`HALO Cover Color Card`** : Matrice 2×2 de configuration des 4 teintes d'états des volets.
- **`HALO Palette Card`** : Nuancier interactif 2×8 des 16 teintes officielles HALO.

<p align="center">
  <img src="screenshots/09-card-picker-discovery.png" alt="Découverte des cartes HALO dans Lovelace" width="90%"/>
</p>

Il vous suffit de sélectionner la tuile souhaitée pour ouvrir instantanément son formulaire visuel pré-rempli avec vos entités locales.

---

## 🎛️ 2. L'Éditeur de la Carte Volet & la Roue Chromatique 2D

L'éditeur visuel de **HALO Cover Card** met à votre disposition l'ensemble des paramètres nécessaires sans quitter la souris :

<p align="center">
  <img src="screenshots/06-editor-cover-card-general.png" alt="Éditeur de la carte Volet" width="48%"/>
  &nbsp;
  <img src="screenshots/07-editor-cover-color-wheel.png" alt="Roue chromatique 2D native" width="48%"/>
</p>

### Fonctionnalités Clés :
- **Sélecteur d'entités avec auto-complétion** : Filtrage automatique sur le domaine `cover.*` et groupes.
- **Personnalisation des libellés** : Saisie d'un nom d'affichage sur-mesure pour masquer les identifiants techniques.
- **Roue Chromatique 2D Haute Précision** :
  - Cliquez sur n'importe quel carré de couleur pour ouvrir le sélecteur natif de Home Assistant.
  - Ajustez la saturation et la teinte sur le spectre 2D interactif.
  - Modulez l'intensité lumineuse via le curseur inférieur.
  - Saisissez directement vos codes couleurs Hexadécimaux (`#26c6da`, etc.) ou réglez les canaux primaires RVB (0 à 255).

---

## 💡 3. L'Éditeur de la Carte Éclairage (`halo-light-card`)

L'éditeur de **HALO Light Card** centralise tous les réglages ergonomiques dans un formulaire clair et structuré :

<p align="center">
  <img src="screenshots/14-editor-light-card.png" alt="Éditeur de la carte Éclairage" width="80%"/>
</p>

- **Filtrage automatique** sur les entités du domaine `light.*`.
- **Interrupteurs visuels à bascule** :
  - `use_light_color` : Active la répercussion de la couleur RGB réelle émise par l'ampoule dans le halo.
  - `show_slider` : Affiche ou masque la jauge de progression tactile Liquid Glass.
  - `show_brightness_btn` : Active le micro-bouton de cycle rapide d'intensité (33% ➔ 67% ➔ 100%).
  - `show_temp_btn` : Active le micro-bouton de cycle rapide Kelvin (2700K ➔ 4000K ➔ 5500K).
  - `show_power_btn` : Active le micro-bouton Marche/Arrêt instantané.

---

## 🔲 4. L'Éditeur du Bouton Universel (`halo-button-card`)

L'éditeur de **HALO Button Card** permet de concevoir des boutons sur-mesure en quelques secondes :

<p align="center">
  <img src="screenshots/20-editor-button-card.png" alt="Éditeur de Halo Button Card" width="80%"/>
</p>

- **Choix du Layout en un clic** : Basculez entre `horizontal` (bandeau large pour extinctions générales) et `vertical` (tuile carrée d'ambiance).
- **Assignation d'actions tactiles** : Définissez simplement l'action au clic (*Appeler un service*, *Basculer*, *Plus d'infos*, *Naviguer*...).
- **Action dissociée sur l'icône** : Configurez une action différente au clic sur le bouton carré d'icône.

---

## 📑 5. L'Éditeur du Séparateur de Section (`halo-separator-card`)

L'éditeur de **HALO Separator Card** offre un contrôle visuel complet sur vos en-têtes de sections :

<p align="center">
  <img src="screenshots/17-editor-separator-with-or-badge.png" alt="Éditeur de Halo Separator Card avec accordéon" width="80%"/>
</p>

- **Sélecteur d'icônes MDI interactif** : Visualisation en direct de l'icône choisie.
- **Roue chromatique 2D** : Sélection fine de la couleur néon de la ligne dégradée.
- **Gestion de l'accordéon repliable** : Activation du mode escamotable, choix des libellés des boutons (*Masquer* / *Afficher*) et liaison optionnelle avec un `input_boolean`.

---

## 🔄 6. Mode Expert (Bascule YAML Birectionnelle)

Pour les utilisateurs avancés qui souhaitent copier, versionner ou automatiser leurs configurations :
- Cliquez sur le bouton **Afficher l'éditeur de code** au bas de n'importe quel éditeur graphique.
- Le code YAML propre, indenté et sans métadonnées superflues apparaît instantanément.
- Vous pouvez modifier le YAML directement ; en revenant à **Afficher l'éditeur visuel**, vos changements sont immédiatement répercutés dans l'interface graphique.
