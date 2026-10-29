# 🎨 Guide de Configuration No-YAML (<ha-form>)

## 1. Philosophie Zéro YAML

La suite **HALO Button Card** est conçue pour l'ère moderne de Home Assistant où la configuration doit être accessible directement depuis l'interface visuelle, sans obligation d'écrire ou de copier-coller des blocs de code YAML complexes.

Chaque composant expose la méthode officielle :
```typescript
public static getConfigElement(): HTMLElement {
  return document.createElement('halo-light-card-editor');
}
```

Grâce à cette intégration standard, les cartes bénéficient du moteur officiel `<ha-form>` de Home Assistant, garantissant une intégration graphique native, réactive et pérenne.

---

## 2. Découverte Native dans Lovelace (Card Picker)

Les composants de la suite s'enregistrent dès leur initialisation dans l'objet global `window.customCards` avec le drapeau `preview: true`. 

Lors de l'ajout d'une carte dans un tableau de bord, elles apparaissent immédiatement dans la liste des cartes avec leurs vignettes d'aperçu :
- **`HALO Cover Card`** : Carte pour volets roulants et groupes de volets.
- **`HALO Light Card`** : Carte unifiée pour éclairages, variateurs et groupes de lampes.
- **`HALO Separator Card`** : Séparateur épuré de sections avec ligne néon.

<p align="center">
  <img src="screenshots/09-card-picker-discovery.png" alt="Découverte des cartes HALO dans Lovelace" width="90%"/>
</p>

Il suffit de sélectionner la carte souhaitée pour ouvrir instantanément son formulaire visuel pré-rempli.

---

## 3. L'Éditeur de la Carte Éclairage (`halo-light-card`)

L'éditeur visuel de **HALO Light Card** intègre l'ensemble des réglages ergonomiques dans un formulaire clair et structuré :

<p align="center">
  <img src="screenshots/14-editor-light-card.png" alt="Éditeur de la carte Éclairage" width="80%"/>
</p>

### Champs configurables :
1. **Sélecteur d'Entité** : Filtre automatiquement les entités du domaine `light.*` ainsi que les groupes d'éclairages déclarés sur l'instance.
2. **Nom Personnalisé** : Permet d'abréger ou de renommer le libellé de la tuile (ex. *"Lumières TV"* ou *"Chevet"*).
3. **Icône Personnalisée** : Sélecteur visuel Material Design Icons (`mdi:...`).
4. **Entité dédiée pour le bouton Power (`sub_toggle_entity`)** : Permet d'assigner une entité spécifique (ex. commutateur maître ou prise) au sous-bouton Power sans changer l'entité de la tuile.
5. **Teinte réelle de l'ampoule (`use_light_color`)** : Switch interactif permettant de répercuter dynamiquement la couleur RVB ou la température Kelvin de l'ampoule sur le halo et le badge.
6. **Entité de Thème (`theme_entity`)** : Sélecteur d'un helper `input_select` (par défaut `input_select.couleur_theme_eclairages`) pour répercuter instantanément la palette globale.
7. **Couleurs Personnalisées (Allumé / Éteint)** : Roues chromatiques 2D haute précision pour surcharger manuellement les couleurs d'accentuation.
8. **Sous-boutons interactifs** : Toggles visuels pour afficher ou masquer :
   - Le sous-bouton cycle luminosité (`%`).
   - Le sous-bouton cycle température (`K`).
   - Le sous-bouton Power (`On/Off`).

---

## 4. L'Éditeur de la Carte Volet (`halo-cover-card`)

L'éditeur visuel s'ouvre d'un simple clic sur **Modifier la carte** :

<p align="center">
  <img src="screenshots/06-editor-cover-card-general.png" alt="Éditeur de la carte Volet" width="75%"/>
</p>

### Champs configurables :
1. **Sélecteur d'Entité** : Filtre automatiquement les entités du domaine `cover.*` ainsi que les groupes de volets.
2. **Nom Personnalisé** : Permet d'abréger ou de renommer le libellé de la tuile.
3. **Palette des 4 États Réactifs** :
   - **Couleur Fermé** (Défaut : `#FFB69C` — exemple banc d'essai : `#e2e8f0`)
   - **Couleur Ouvert** (Défaut : `#96E1FF` — exemple banc d'essai : `#6ad2e6`)
   - **Couleur Partiel** (Défaut : `#38bdf8` — exemple banc d'essai : `#d4fb78`)
   - **Couleur Mouvement** (Défaut : `#f59e0b` — actif en montée/descente)

---

## 5. La Roue Chromatique 2D et Canaux RVB

En cliquant sur n'importe quelle pastille de couleur dans l'éditeur, Home Assistant ouvre sa boîte de dialogue native haute précision :

<p align="center">
  <img src="screenshots/07-editor-cover-color-wheel.png" alt="Dialogue de la roue chromatique 2D" width="70%"/>
</p>

### Caractéristiques du sélecteur :
- **Roue 2D interactive** : Déplacement fluide du curseur sur l'ensemble du cercle chromatique et de la saturation.
- **Curseur de luminosité** : Ajustement d'intensité lumineuse de 0 à 100 %.
- **Canaux primaires RVB** : Saisie numérique directe pour le Rouge, le Vert et le Bleu (0 à 255).
- **Champ Hexadécimal** : Possibilité de coller directement un code couleur `#RRGGBB`.
- Le composant convertit automatiquement les tableaux `[r, g, b]` en chaînes hexadécimales standardisées dans la configuration.

---

## 6. L'Éditeur du Séparateur (`halo-separator-card`)

Le séparateur de section dispose également de son propre formulaire visuel dédié :

<p align="center">
  <img src="screenshots/08-editor-separator-card.png" alt="Éditeur du séparateur de section" width="75%"/>
</p>

- **Titre de la section** : Libellé affiché en typographie blanche givrée semi-grasse.
- **Sélecteur d'Icône** : Moteur de recherche visuel officiel Material Design Icons (`mdi:...`).
- **Couleur d'accentuation** : Sélecteur visuel `color_rgb` pour colorer l'icône et la ligne néon en dégradé continu.
- **Entité sélecteur de thème** : Menu déroulant filtré sur le domaine `input_select` pour synchroniser dynamiquement la section avec un thème de vue global.

---

## 7. Rendu Responsive & Expérience Mobile

Toutes les cartes sont conçues selon les standards d'ergonomie mobile de Home Assistant :

<p align="center">
  <img src="screenshots/10-mobile-view-volets.png" alt="Rendu mobile sur smartphone" width="60%"/>
</p>

- **Hauteur normalisée de 68 px** : Encombrement rigoureusement calibré éliminant tout clignotement ou décalage de mise en page (*layout shift*).
- **Zones tactiles distinctes** : Micro-boutons de commande généreusement dimensionnés pour un usage fluide à une main.
- **Glassmorphism haute visibilité** : Flou d'arrière-plan givré et halo lumineux garantissant une lisibilité optimale sur les écrans OLED.
