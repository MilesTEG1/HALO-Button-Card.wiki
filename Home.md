<p align="right">
  <b>🇫🇷 Français</b> | <a href="Home-EN">🇬🇧 English</a>
</p>

# 🏠 Bienvenue sur le Wiki de HALO Button Card

**HALO Button Card** est une suite complète de cartes Lovelace clé en main et open-source pour [Home Assistant](https://www.home-assistant.io/). Conçue selon les standards d'excellence du **Design System HALO (*Liquid Glass*)**, elle allie le raffinement du glassmorphism translucide à des bordures lumineuses dynamiques réactives à l'état physique de vos équipements domotiques (**HALO**).

<p align="center">
  <img src="screenshots/01-hero-dashboard-volets.png" alt="HALO Button Card — Tableau de bord Liquid Glass" width="100%"/>
</p>

---

## 💎 Principes Visuels & Philosophie HALO

La suite HALO s'articule autour de 5 piliers fondamentaux :

1. **Esthétique Liquid Glass (Glassmorphism Moderne)** :
   - Fond translucide sombre à triple couche avec filtre optique `backdrop-filter: blur(16px) saturate(180%)`.
   - Dégradés sombres d'obsidienne (`linear-gradient(135deg, rgba(255,255,255,0.06), rgba(255,255,255,0.01))`).
   - Liseré spéculaire ultra-fin simulant le biseau d'un verre poli.

2. **Hauteur Calibrée Universelle (68 px)** :
   - Les cartes `halo-cover-card` et `halo-light-card` partagent un encombrement vertical fixe et rigoureux de **68 px**.
   - Élimination absolue des sauts d'affichage (*layout shifts*) lors du chargement des tableaux de bord.
   - Alignement parfait en grille 2 ou 3 colonnes (`grid` ou `sections` Lovelace).

3. **Halos Lumineux Dynamiques à 3 Niveaux** :
   - Diffusion d'un rayonnement ambiant réactif : lueur périphérique diffuse, trait néon interne intense et reflet spéculaire de surface.
   - Variation instantanée selon l'état des appareils : position du volet (fermé, ouvert, partiel, en mouvement), ou couleur réelle de l'ampoule (palette RGB ou température Kelvin).

4. **Éditeurs Visuels Intégrés (Zéro YAML Requis)** :
   - Chaque composant embarque son éditeur graphique officiel `<ha-form>`.
   - Sélection assistée des entités avec filtrage par domaine, recherche d'icônes Material Design Icons (MDI) et **Roue Chromatique 2D haute précision** avec code hexadécimal et canaux RVB.
   - Les utilisateurs avancés conservent une totale liberté de personnalisation déclarative en YAML.

5. **Architecture en DOM Persistant (Haute Performance)** :
   - Contrairement aux cartes réécrivant leur `innerHTML` à chaque rafraîchissement d'état, HALO instancie son DOM une seule fois et met à jour uniquement les attributs modifiés.
   - Zéro clignotement d'icônes SVG, fluidité constante à 60 FPS et garantie de 100 % des clics tactiles sur mobile.

---

## 📱 Ergonomie Tactile & Affichage Mobile

Conçue dès l'origine pour une manipulation intuitive sur smartphone, tablette et écran mural tactile :

<p align="center">
  <img src="screenshots/10-mobile-view-volets.png" alt="Aperçu mobile HALO Button Card" width="55%"/>
</p>

- **Zones tactiles calibrées** : Micro-boutons de commande (40×40 px) avec retour visuel immédiat.
- **Typographie givrée haute lisibilité** : Titres et pourcentages contrastés visibles sous tous les angles d'éclairage.
- **Réactivité instantanée** : Gestion locale des états optimistes éliminant tout sentiment de latence réseau.

---

## 📦 Les 6 Composants de la Suite HALO

| Composant | Rôle & Caractéristiques | Guide Détaillé |
| :--- | :--- | :---: |
| 🪟 **`custom:halo-cover-card`** | Pilote de volets roulants, jauge fluide, 4 états colorés et moteur asynchrone Zigbee NodOn. | [Consulter le guide](Composant-Halo-Cover-Card) |
| 💡 **`custom:halo-light-card`** | Tuile d'éclairage 68 px, slider Liquid Glass, détection RGB/Kelvin et cycles rapides. | [Consulter le guide](Composant-Halo-Light-Card) |
| 🔲 **`custom:halo-button-card`** | Bouton universel (large horizontal ou carré vertical), actions dissociées et sous-boutons. | [Consulter le guide](Composant-Halo-Button-Card) |
| 📑 **`custom:halo-separator-card`** | Séparateur avec ligne néon, accordéon repliable, grilles et guide des boutons. | [Consulter le guide](Composant-Halo-Separator-Card) |
| 🎨 **`custom:halo-cover-color-card`** | Matrice 2×2 de personnalisation des 4 teintes d'états de volets avec input_text. | [Consulter le guide](Composant-Halo-Cover-Color-Card) |
| 🌈 **`custom:halo-palette-card`** | Nuancier interactif 2×8 des 16 teintes officielles HALO avec sélecteur actif. | [Consulter le guide](Composant-Halo-Palette-Card) |

---

## 🎨 Nuancier Officiel HALO (16 Teintes)

La suite HALO intègre nativement la palette de couleurs officielle **HALO** :

| Teinte HALO | Hexadécimal | Teinte HALO | Hexadécimal |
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
  <img src="screenshots/22-palette-card-16-shades.png" alt="Nuancier officiel des 16 teintes HALO" width="85%"/>
</p>

---

## 📥 Guide d'Installation

### Méthode 1 : Via HACS (Recommandé)

1. Ouvrez l'interface **HACS** dans votre Home Assistant.
2. Cliquez sur le menu contextuel en haut à droite (**⋮**) et sélectionnez **Dépôts personnalisés** (*Custom repositories*).
3. Renseignez :
   - **URL du dépôt** : `https://github.com/MilesTEG1/HALO-Button-Card`
   - **Catégorie** : `Dashboard` (Tableau de bord)
4. Cliquez sur **Ajouter**, recherchez **HALO Button Card** dans la liste, puis cliquez sur **Télécharger**.
5. Rechargez votre navigateur avec `Ctrl + F5` (ou `Cmd + Shift + R` sur macOS).

### Méthode 2 : Installation Manuelle (Ressource Lovelace)

1. Téléchargez la dernière version compilée `halo-button-card.js` depuis la section [Releases](https://github.com/MilesTEG1/HALO-Button-Card/releases).
2. Déposez le fichier dans le dossier `/config/www/` de votre serveur Home Assistant (accessible via Samba, SSH ou File Editor).
3. Accédez à **Paramètres ➔ Tableaux de bord ➔ Ressources**.
4. Cliquez sur **Ajouter une ressource** :
   - **URL** : `/local/halo-button-card.js?v=1.2.0`
   - **Type de ressource** : `Module JavaScript`
5. Sauvegardez et rafraîchissez l'interface.

---

## 🛠️ Configuration & Découverte Visuelle

Tous les composants sont immédiatement disponibles dans le sélecteur de cartes officiel de Home Assistant (*Card Picker*) avec prévisualisation en direct :

<p align="center">
  <img src="screenshots/23-card-picker-discovery-all-cards.png" alt="Sélecteur officiel Lovelace avec la suite complète HALO" width="90%"/>
</p>

Consultez notre **[Guide de Configuration Graphique UI](Configuration-Graphique-UI)** pour découvrir l'utilisation pas-à-pas des formulaires visuels et de la roue chromatique 2D.

---

## 👥 Auteurs et Co-Ingénierie

- 👤 **Architecte & Lead Design** : **Pierrick (MilesTEG1)** — Vision produit, Design System HALO, validation matérielle et ergonomie tactile.
- 🤖 **Co-Ingénieur DevOps & Frontend** : **IDA / Agent Antigravity (Google DeepMind)** — Architecture Web Components TypeScript, moteur de DOM persistant et algorithmes asynchrones.

### 🙏 Inspirations et Remerciements

Nous tenons à saluer la paternité des idées ayant inspiré la genèse de cette suite :
- **[Kaaribou](https://github.com/kaaribou)** et ses cartes **HOLM** pour l'inspiration esthétique initiale (*Liquid Glass*, glassmorphism sombre et halos lumineux).
- **[RomRider](https://github.com/custom-cards/button-card)** et l'incontournable **[`custom:button-card`](https://github.com/custom-cards/button-card)**, qui a servi de socle de prototypage initial avant la réécriture intégrale de nos cartes en Web Components TypeScript natifs autonomes.
