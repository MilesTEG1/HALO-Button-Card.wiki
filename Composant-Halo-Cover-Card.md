<p align="right">
  <a href="Component-Halo-Cover-Card">🇬🇧 View English version</a>
</p>

# 🪟 Composant : Halo Cover Card (`custom:halo-cover-card`)

La carte **Halo Cover Card** est le composant phare de la suite HALO dédié au pilotage ergonomique et temps réel des volets roulants, stores bannes et groupes d'ouvrants sous Home Assistant.

<p align="center">
  <img src="screenshots/01-hero-dashboard-volets.png" alt="Halo Cover Card en situation" width="95%"/>
</p>

---

## ✨ Caractéristiques Majeures

- 🎯 **Hauteur Calibrée (68 px)** : Encombrement vertical constant assurant une parfaite régularité visuelle sans saut de mise en page (*layout shift*).
- 🪟 **Gestion Intelligente des 4 États Physiques** : Différenciation visuelle immédiate entre volet totalement fermé, ouvert, intermédiaire (partiel) et en déplacement physique.
- ⚡ **Algorithme Asynchrone de Course (`_voletHelper`)** : Conçu spécifiquement pour les micromodules Zigbee (ex. NodOn SIN-4-RS-20), éliminant les faux retours d'état et le basculement prématuré de couleur lors des courses.
- 🎛️ **Slider Fluide & Micro-Boutons Tactiles** : Jauge de progression horizontale Liquid Glass couplée à trois micro-commandes dédiées (*Descendre*, *Arrêter*, *Monter*).
- 🎨 **Éditeur Visuel `<ha-form>` & Roue Chromatique 2D** : Personnalisation intégrale en mode graphique sans toucher au YAML.
- ⚡ **DOM Persistant** : Zéro clignotement des icônes SVG lors des variations de position.

---

## 🎨 Galerie des 4 États et Halos Lumineux

Chaque état physique de l'ouvrant active un halo lumineux distinctif en trois couches :

| État | Position | Halo Lumineux | Rendu Visuel |
| :--- | :---: | :---: | :---: |
| **Fermé** | `0 %` | `#e2e8f0` (Blanc Glace / Ivoire) | <img src="screenshots/02-state-closed.png" alt="Volet Fermé" width="300"/> |
| **Ouvert** | `100 %` | `#6ad2e6` (Cyan HOLM) | <img src="screenshots/03-state-open.png" alt="Volet Ouvert" width="300"/> |
| **Partiel** | `1 % à 99 %` | `#d4fb78` (Vert Lime / Céleste) | <img src="screenshots/04-state-partial.png" alt="Volet Partiel" width="300"/> |
| **En mouvement** | Course en cours | `#f59e0b` (Ambre Doré) | <img src="screenshots/05-state-moving.png" alt="Volet en Mouvement" width="300"/> |

---

## 🧠 L'Algorithme de Course Asynchrone (`_voletHelper`)

### Le Défi Matériel des Micromodules Zigbee
Sur un micromodule moderne (comme le **NodOn SIN-4-RS-20** ou équivalents Legrand / Tuya) :
1. Lors de l'envoi d'une commande d'ouverture, le moteur s'enclenche immédiatement.
2. Le module met parfois **2 à 4 secondes** avant d'émettre sa première trame Zigbee de position via le réseau maillé.
3. Home Assistant bascule son attribut `state` à `open` dès que la position dépasse 0 %, même si le volet est à 3 % et va continuer de monter pendant 30 secondes.
4. Sans traitement spécifique, une carte standard afficherait prématurément la couleur "partielle" ou "ouverte" alors que le volet se déplace encore.

### Le Traitement Déterministe HALO
Le singleton `_voletHelper` assure une synchronisation parfaite :
- **Marquage Manuel Optimiste (`markManualMove`)** : Dès que l'utilisateur clique sur *Monter* ou *Descendre*, le volet est immédiatement flagué comme en mouvement et le halo passe instantanément à la couleur d'action (**Ambre Doré** `#f59e0b`), sans attendre le retour réseau.
- **Fenêtre de Grâce Initiale (`GRACE_MS = 4000`)** : Tolère la latence initiale du contrôleur Zigbee.
- **Tolérance de Gigue Réseau (`QUIET_MS = 3500`)** : Si aucune nouvelle trame n'est reçue pendant plus de 3,5 secondes, le moteur confirme l'arrêt effectif du volet.
- **Sécurité Temporelle (`MAX_AGE_MS = 30000`)** : Coupe automatiquement l'état "en mouvement" si aucune notification d'arrêt n'est parvenue après 30 secondes.

---

## ⚙️ Référence Complète des Paramètres YAML

Bien que configurable à 100 % via l'éditeur graphique, la carte accepte les options déclaratives suivantes :

| Paramètre | Type | Valeur par défaut | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Obligatoire** | Doit être `custom:halo-cover-card`. |
| `entity` | `string` | **Obligatoire** | `entity_id` du volet (`cover.*`) ou du groupe de volets. |
| `name` | `string` | *friendly_name* | Nom d'affichage personnalisé sur la tuile. |
| `icon` | `string` | *auto* | Icône MDI personnalisée (ex. `mdi:window-shutter`). |
| `color_closed` | `string` | `#FFB69C` | Couleur du halo lorsque le volet est à 0 % (Hex ou nom HOLM). |
| `color_open` | `string` | `#96E1FF` | Couleur du halo lorsque le volet est à 100 % (Hex ou nom HOLM). |
| `color_partial` | `string` | `#38bdf8` | Couleur du halo en position intermédiaire (1-99 %). |
| `color_moving` | `string` | `#f59e0b` | Couleur du halo lorsque le volet est en déplacement physique. |
| `border_width` | `number` | `1` | Épaisseur du halo spéculaire en pixels. |
| `show_slider` | `boolean` | `true` | Affiche ou masque la barre de progression/slider interactif. |
| `tap_action` | `object` | *more-info* | Action exécutée lors du clic sur le corps de la carte. |

> [!NOTE]
> Conformément aux règles d'or de Home Assistant, **aucun `device_id`** n'est utilisé. Seuls les `entity_id` textuels pérennes sont acceptés.

---

## 📝 Exemples Pratiques de Configuration YAML

### 1. Configuration Nominale Standard
```yaml
type: custom:halo-cover-card
entity: cover.volet_roulant_salon
name: Baie Vitrée Salon
```

### 2. Personnalisation des 4 Couleurs avec Teintes HOLM
```yaml
type: custom:halo-cover-card
entity: cover.volet_chambre_parentale
name: Chambre Parents
color_closed: '#e2e8f0'      # Blanc Glace
color_open: '#26c6da'        # Cyan HOLM
color_partial: '#84cc16'     # Vert Lime
color_moving: '#ff5a1f'      # Orange Flamme
```

### 3. Pilotage d'un Groupe Général d'Ouvrants
```yaml
type: custom:halo-cover-card
entity: cover.tous_les_volets_rdc
name: Volets Rez-de-Chaussée
icon: mdi:window-shutter-auto
tap_action:
  action: more-info
```

---

## 🎛️ Configuration Graphique (UI)

Cliquez sur **Modifier** sur la carte dans Lovelace pour ouvrir l'éditeur graphique dédié :

<p align="center">
  <img src="screenshots/06-editor-cover-card-general.png" alt="Éditeur de Halo Cover Card" width="48%"/>
  &nbsp;
  <img src="screenshots/07-editor-cover-color-wheel.png" alt="Roue chromatique 2D" width="48%"/>
</p>

1. **Sélecteur d'entités avec auto-complétion** : Liste déroulante filtrée sur les volets `cover.*`.
2. **Roue Chromatique 2D** : Cliquez sur le carré de couleur d'un état pour ouvrir la palette native Home Assistant avec spectre 2D, curseur de luminosité, saisie Hexadécimale et canaux RVB.
