# 💡 Architecture & Moteur d'Éclairage Unifié (`halo-light-card`)

## 1. Philosophie & Alignement 1:1

La carte **`custom:halo-light-card`** constitue le composant natif de référence pour l'éclairage unifié du Homelab. Elle reproduit pixel pour pixel la structure visuelle, l'ergonomie tactile et les micro-contrôles de la tuile de référence **`tuile_avec_sous_boutons`** (utilisée dans `dashboard-eclairage/lights`), tout en supprimant l'intégralité du code YAML verbeux et la dépendance lourde à `custom:button-card`.

```
+----------------------------------------------------------------------------------------------------+
| [ 44x44 ]  Lumières TV (Groupe)             [ 48x36 ]      [ 52x36 ]      [ 36x36 ]                |
|  Ampoule   Allumé • 80 % • 2700 K           ( ☼ 80% )      ( 🎨 2.7k )    ( ⏻ Power )              |
|  (Toggle)  (Détails / more-info)           Cycle Lum.      Cycle Temp.    Toggle                   |
+----------------------------------------------------------------------------------------------------+
```

Elle regroupe au sein d'un composant Web natif LitElement haute performance :
1. **Un gabarit universel de 68 px** : Strictement aligné sur `halo-cover-card` pour garantir un rendu symétrique et harmonieux au pixel près en vue `sections` ou `grid`.
2. **Une grille CSS optimisée** : Structure en 2 lignes et 5 colonnes (`44px 1fr auto auto auto`).
3. **Une détection dynamique des capacités matérielles** : Adaptation automatique selon que l'ampoule est un simple relais ON/OFF, un variateur à intensité réglable ou un luminaire blanc chaud/froid.
4. **Des micro-contrôles d'action rapide intégrés** :
   - Sous-bouton **Luminosité** (`sub_brightness`) : Affichage dynamique du pourcentage et cycle rapide d'intensité.
   - Sous-bouton **Température** (`sub_kelvin`) : Affichage dynamique en Kelvins (`2.7k`) et cycle de chaleur de blanc.
   - Sous-bouton **Power** (`sub_toggle`) : Commutateur marche/arrêt dédié avec halo spéculaire.

---

## 2. Spécifications & Structure de la Grille CSS

La disposition interne utilise une grille CSS bidimensionnelle sans scintillement :

```css
ha-card.halo-light-card {
  display: grid;
  grid-template-areas:
    "main_icon n sub_brightness sub_kelvin sub_toggle"
    "main_icon l sub_brightness sub_kelvin sub_toggle";
  grid-template-columns: 44px 1fr auto auto auto;
  grid-template-rows: min-content min-content;
  align-items: center;
  gap: 2px 8px;
  border-radius: 16px;
  padding: 10px 12px;
  backdrop-filter: blur(20px) saturate(180%);
}
```

### Éléments constitutifs :
- **`main_icon` (gauche, 44x44 px, r: 12 px)** :
  - Icône luminaire principale (défaut : `mdi:lightbulb` ou icône d'entité).
  - Teintée selon la couleur du thème HALO ou la couleur réelle de l'ampoule avec halo spéculaire en état allumé.
  - Clic court : bascule On / Off immédiate (`light.toggle`).
  - Clic long : ouverture du panneau de détails natif (`hass-more-info`).
- **`n` (Nom)** :
  - Typographie 14 px, poids 600, couleur `#e6f2f5`, letter-spacing `-0.2px`, gestion ellipsis automatique.
  - Clic : ouverture du volet `more-info`.
- **`l` (Label de statut)** :
  - Typographie 12 px, couleur `rgba(220, 235, 240, 0.65)`.
  - Synthèse dynamique formatée : `"Allumé • 80 % • 2700 K"`, `"Éteint"` ou `"Indisponible"`.
  - Clic : ouverture du volet `more-info`.
- **`sub_brightness` (Sous-bouton Luminosité)** :
  - Dimensions : min-width 48 px, hauteur 36 px, border-radius 10 px.
  - Icône `mdi:white-balance-sunny` (14 px) + pourcentage dynamique (ex. `80 %`).
  - Palette ambrée dédiée (`rgba(245, 158, 11, 0.16)`).
  - Cycle rapide : **100% $\rightarrow$ 30% $\rightarrow$ 67% $\rightarrow$ 100%**.
- **`sub_kelvin` (Sous-bouton Température)** :
  - Dimensions : min-width 52 px, hauteur 36 px, border-radius 10 px.
  - Icône `mdi:palette-outline` (14 px) + libellé compact (ex. `2.7k`, `3.5k`, `5k`, `2.2k`).
  - Palette orangée chaude dédiée (`rgba(249, 115, 22, 0.16)`).
  - Cycle rapide : **2700K $\rightarrow$ 3500K $\rightarrow$ 5000K $\rightarrow$ 2200K $\rightarrow$ 2700K**.
- **`sub_toggle` (Sous-bouton Power)** :
  - Dimensions : 36x36 px, border-radius 10 px.
  - Icône `mdi:power` (18 px).
  - Commutation On / Off (avec prise en charge optionnelle d'une entité dédiée via `sub_toggle_entity`).

---

## 3. Algorithme de Détection des Capacités Matérielles

Dans Home Assistant, les entités du domaine `light.*` exposent leurs fonctionnalités soit via le tableau `supported_color_modes`, soit via les indicateurs de fonctionnalités :

```typescript
export function isDimmable(entity: HassEntity | undefined): boolean {
  if (!entity || !entity.attributes) return false;
  const modes = entity.attributes.supported_color_modes;
  if (Array.isArray(modes)) {
    return modes.length > 0 && !(modes.length === 1 && modes[0] === 'onoff');
  }
  return ((entity.attributes.supported_features || 0) & 1) !== 0 || entity.attributes.brightness !== undefined;
}

export function supportsColorTemp(entity: HassEntity | undefined): boolean {
  if (!entity || !entity.attributes) return false;
  const modes = entity.attributes.supported_color_modes;
  if (Array.isArray(modes)) {
    return modes.includes('color_temp');
  }
  return ((entity.attributes.supported_features || 0) & 2) !== 0 || entity.attributes.color_temp_kelvin !== undefined;
}
```

- **Si non dimmable (ex. micromodule ou prise relais ON/OFF)** :
  - Les sous-boutons `%` et `K` se masquent automatiquement (`display: none`).
  - La colonne centrale s'étend pour occuper harmonieusement l'espace restant.
- **Si variateur seul (dimmable sans température)** :
  - Seul le sous-bouton luminosité `%` s'affiche aux côtés du bouton Power.
- **Si variateur + blanc réglable (Hue White Ambiance, etc.)** :
  - L'ensemble des 3 sous-boutons est disponible.

---

## 4. Algorithme de Conversion Planckienne (Kelvin $\rightarrow$ RGB)

Pour calculer la couleur d'accentuation dynamique exacte émise par l'ampoule en mode blanc variable, `kelvinToRgb` applique l'approximation de Tanner Helland du rayonnement du corps noir de Planck (1 000 K à 40 000 K) :

```typescript
export function kelvinToRgb(kelvin: number): [number, number, number] {
  const temp = Math.max(1000, Math.min(40000, kelvin)) / 100;
  let r: number, g: number, b: number;

  if (temp <= 66) {
    r = 255;
    g = Math.max(0, Math.min(255, 99.4708025861 * Math.log(temp) - 161.1195681661));
    b = temp <= 19 ? 0 : Math.max(0, Math.min(255, 138.5177312231 * Math.log(temp - 10) - 305.0447927307));
  } else {
    r = Math.max(0, Math.min(255, 329.698727446 * Math.pow(temp - 60, -0.1332047592)));
    g = Math.max(0, Math.min(255, 288.1221695283 * Math.pow(temp - 60, -0.0755148492)));
    b = 255;
  }
  return [Math.round(r), Math.round(g), Math.round(b)];
}
```

---

## 5. Interactions Tactiles & Rétroaction Haptique

- **Clic sur le corps de la tuile** : Ouvre directement la boîte de dialogue complète Home Assistant (`hass-more-info`) pour un réglage fin des couleurs, scènes et automatisations.
- **Maintien long sur le corps de la tuile (500 ms)** : Commute l'état de la lampe (`light.toggle`) avec feedback haptique `heavy`.
- **Clic sur l'icône gauche** : Bascule instantanée de la lampe (`light.toggle`) avec retour haptique `light`.
- **Clic sur les sous-boutons** : Événements isolés via `stopPropagation()` pour garantir une réactivité immédiate sans conflit d'interaction.
