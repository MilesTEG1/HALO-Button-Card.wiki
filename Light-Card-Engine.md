# 💡 Architecture & Moteur d'Éclairage Unifié (`halo-light-card`)

## 1. Philosophie & Objectifs de Conception

La carte **`custom:halo-light-card`** a été pensée pour résoudre la complexité habituelle des tableaux de bord domotiques où la gestion des luminaires impose souvent des dizaines de lignes de code YAML ou des cartes hétérogènes.

Elle regroupe au sein d'un composant autonome haute performance :
1. **Un gabarit universel de 68 px** : Strictement aligné sur `halo-cover-card` pour garantir un rendu symétrique et harmonieux en vue `sections` ou `grid`.
2. **Une détection dynamique des capacités matérielles** : Adaptation automatique selon que l'ampoule est un simple relais ON/OFF, un variateur à intensité réglable, un luminaire blanc chaud/froid ou une ampoule couleur RVB.
3. **Un curseur de luminosité Liquid Glass superposé** : Jauge tactile fluide pilotée par l'API moderne `PointerEvents`.
4. **Des micro-contrôles d'action rapide** : Bouton cycle luminosité (`%`), bouton cycle température (`K`) et bouton Power.

---

## 2. Algorithme de Détection des Capacités Matérielles

Dans Home Assistant, les entités du domaine `light.*` exposent leurs fonctionnalités soit via le tableau `supported_color_modes`, soit via le champ d'indicateurs binaires `supported_features`.

Le module `lightHelper` inspecte ces attributs pour adapter l'interface en temps réel :

```typescript
export function isDimmable(entity: HassEntity): boolean {
  if (!entity?.attributes) return false;
  const modes = entity.attributes.supported_color_modes;
  if (Array.isArray(modes)) {
    return modes.length > 0 && !(modes.length === 1 && modes[0] === 'onoff');
  }
  return Boolean((entity.attributes.supported_features || 0) & 1);
}
```

- **Si non dimmable (ex. relais Zigbee prise/interrupteur)** :
  - Le slider horizontal est masqué sans laisser d'espace vide.
  - Les boutons `%` et `K` sont automatiquement retirés.
  - Seul le bouton Power reste actif pour commuter l'état instantanément.
- **Si variateur d'intensité (Dimmable)** :
  - Le slider Liquid Glass devient actif et interactif.
  - Le bouton de cycle luminosité (30% $\rightarrow$ 67% $\rightarrow$ 100%) est affiché.
- **Si température de blanc supportée (`color_temp`)** :
  - Le bouton de cycle Kelvin (2700K $\rightarrow$ 4000K $\rightarrow$ 5500K) est activé.
  - Le statut textuel indique la température courante formatée en direct (ex: `2700 K`).

---

## 3. Algorithme de Conversion Planckienne (Kelvin $\rightarrow$ RGB)

Pour offrir un halo lumineux fidèle à la lumière émise par l'ampoule, la fonction `kelvinToRgb` applique l'approximation polynomiale de **Tanner Helland** du rayonnement du corps noir de Planck (plage de 1 000 K à 40 000 K) :

```typescript
export function kelvinToRgb(kelvin: number): [number, number, number] {
  const temp = Math.max(1000, Math.min(40000, kelvin)) / 100;
  let red: number, green: number, blue: number;

  // Calcul du Rouge
  if (temp <= 66) {
    red = 255;
  } else {
    red = temp - 60;
    red = 329.698727446 * Math.pow(red, -0.1332047592);
    red = Math.max(0, Math.min(255, red));
  }

  // Calcul du Vert
  if (temp <= 66) {
    green = temp;
    green = 99.4708025861 * Math.log(green) - 161.1195681661;
  } else {
    green = temp - 60;
    green = 288.1221695283 * Math.pow(green, -0.0755148492);
  }
  green = Math.max(0, Math.min(255, green));

  // Calcul du Bleu
  if (temp >= 66) {
    blue = 255;
  } else if (temp <= 19) {
    blue = 0;
  } else {
    blue = temp - 10;
    blue = 138.5177312231 * Math.log(blue) - 305.0447927307;
    blue = Math.max(0, Math.min(255, blue));
  }

  return [Math.round(red), Math.round(green), Math.round(blue)];
}
```

Grâce à cette conversion, une ampoule blanche chaude à 2 200 K diffuse un halo ambré réconfortant, tandis qu'un spot à 6 000 K rayonne d'une lueur bleutée pure et givrée.

---

## 4. Curseur Liquid Glass et API Pointer Events

Contrairement aux sliders HTML `<input type="range">` natifs qui perturbent le Shadow DOM ou manquent de fluidité sur mobile, le curseur de `halo-light-card` utilise l'API standard `setPointerCapture` :

1. **Capture Déterministe** : Lors d'un `pointerdown`, le conteneur verrouille l'écouteur sur le doigt ou le pointeur utilisateur (`e.currentTarget.setPointerCapture(e.pointerId)`).
2. **Feedback Haptique & Visuel Continu** : Pendant le glissement, la jauge lumineuse et le texte de statut s'actualisent instantanément sans appel réseau intermédiaire.
3. **Commit à la Relâche (`pointerup`)** : L'appel au service Home Assistant `light.turn_on` avec `brightness_pct` est transmis au relâchement exact, éliminant tout engorgement du bus domotique Zigbee/Z-Wave.
4. **Zéro Écouteur Orphelin** : Grâce à `releasePointerCapture`, aucun `mousemove` ou `touchmove` n'est rattaché à l'objet global `window`, garantissant une étanchéité mémoire absolue.

---

## 5. Interactions Tactiles & Feedback Haptique

- **Clic court sur le badge (gauche)** : Bascule immédiate de la lampe (`light.toggle`) avec feedback haptique `light`.
- **Clic long sur le badge (500 ms)** : Déclenche l'événement haptique `heavy` et ouvre la boîte de dialogue native détaillée (`hass-more-info`) avec roue chromatique et programmation.
- **Clic sur le nom / statut** : Ouvre directement le volet `more-info`.
- **Micro-boutons d'action rapide** : Équipés d'un `e.stopPropagation()` systématique pour prévenir les conflits de clics avec le corps de la tuile.
