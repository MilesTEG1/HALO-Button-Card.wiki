<p align="right">
  <a href="Component-Halo-Palette-Card">🇬🇧 View English version</a>
</p>

# 🌈 Composant : Halo Palette Card (`custom:halo-palette-card`)

La carte **Halo Palette Card** est le nuancier interactif officiel de la suite HALO. Conçue sous forme de grille tactile Liquid Glass, elle permet de visualiser les 16 teintes emblématiques du Design System **HOLM** et de commuter instantanément l'ambiance colorée d'un tableau de bord d'un simple toucher.

<p align="center">
  <img src="screenshots/22-palette-card-16-shades.png" alt="Halo Palette Card — Nuancier des 16 teintes HOLM" width="85%"/>
</p>

---

## ✨ Caractéristiques Majeures

- 🎨 **Nuancier Intégral des 16 Teintes HOLM** : Présentation ordonnée des teintes officielles (du Cyan HOLM au Blanc Glace) avec pastilles lumineuses et codes hexadécimaux.
- 📐 **Grille Tactile Responsive (2 Colonnes × 8 Lignes)** : Format compact et parfaitement proportionné pour s'intégrer harmonieusement dans une vue de configuration ou un panneau latéral.
- 🔗 **Pilotage Dynamique d'un `input_select`** : Synchronisation bidirectionnelle native avec vos helpers de thèmes Home Assistant (`input_select.couleur_theme_*`).
- ✔️ **Indicateur de Sélection Active** : Affichage d'un badge de validation (coche givrée ✓) et halo amplifié sur la teinte actuellement active.
- ⚡ **Commutation Instantanée (Zéro Latence)** : Le clic sur n'importe quelle cellule appelle immédiatement le service `input_select.select_option` pour transformer l'ambiance de vos cartes en temps réel.

---

## 🎨 Récapitulatif des 16 Teintes Embarquées

| Teinte HOLM | Code Hexadécimal | Famille Chromatique |
| :--- | :---: | :--- |
| **Cyan HOLM** | `#26c6da` | Bleu lagon signature |
| **Bleu Céleste** | `#38bdf8` | Bleu azur lumineux |
| **Saphir Océan** | `#2f86ff` | Bleu roi profond |
| **Menthe Givrée** | `#00e5a3` | Vert menthe arctique |
| **Émeraude** | `#10b981` | Vert végétal |
| **Vert Lime** | `#84cc16` | Vert anis percutant |
| **Jaune Soleil** | `#facc15` | Jaune solaire chaud |
| **Ambre Doré** | `#f59e0b` | Ambre orangé crépusculaire |
| **Orange Flamme** | `#ff5a1f` | Orange feu intense |
| **Corail Pêche** | `#fb923c` | Orange corail doux |
| **Rose Rubis** | `#f43f5e` | Rose carmin vif |
| **Rose Bonbon** | `#f472b6` | Rose poudré |
| **Fuchsia Néon** | `#d946ef` | Magenta vibrant |
| **Améthyste** | `#a855f7` | Violet cristal |
| **Violet Nuit** | `#8b5cf6` | Violet profond crépusculaire |
| **Blanc Glace** | `#e2e8f0` | Blanc perle neutre |

---

## ⚙️ Référence Complète des Paramètres YAML

| Paramètre | Type | Valeur par défaut | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Obligatoire** | Doit être `custom:halo-palette-card`. |
| `entity` | `string` | **Obligatoire** | `entity_id` de l'helper `input_select` pilotant le thème. |
| `title` | `string` | `Nuancier HOLM` | Titre optionnel d'en-tête de la carte. |
| `icon` | `string` | `mdi:palette-swatch` | Icône d'en-tête. |
| `columns` | `number` | `2` | Nombre de colonnes de la grille (généralement 2). |

---

## 📝 Exemples Pratiques de Configuration YAML

### 1. Nuancier Standard pour Thème Éclairages
```yaml
type: custom:halo-palette-card
entity: input_select.couleur_theme_eclairages
title: "Palette des Éclairages"
columns: 2
```

### 2. Nuancier pour Thème Volets & Ouvertures
```yaml
type: custom:halo-palette-card
entity: input_select.couleur_theme_ouvertures
title: "Palette des Volets"
icon: mdi:palette-outline
columns: 2
```

---

## 🎛️ Éditeur Graphique Visuel

Grâce à son intégration `<ha-form>`, sélectionnez simplement votre entité `input_select` dans la liste déroulante pour déployer votre nuancier interactif sans aucune ligne de YAML.
