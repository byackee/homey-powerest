# Power Estimator — app Homey

Estime la puissance (`measure_power`) et l'énergie (`meter_power`) des appareils qui n'ont aucun
compteur, à partir de **profils mesurés au wattmètre**.

C'est l'équivalent Homey de [PowerCalc](https://github.com/bramstroker/homeassistant-powercalc)
pour Home Assistant. Rien de comparable n'existait : *Power by the Hour* agrège, tarife et
totalise, mais ne traite que des appareils qui mesurent déjà.

## Le problème

Homey attribue aux appareils non mesurés **une valeur plate** : `energy_value_on` quand ils sont
allumés, `energy_value_off` sinon. Une ampoule graduée à 10 % est comptée comme une ampoule à
fond.

Relevé sur un parc réel de 94 appareils, ampoules Philips Hue en blanc chaud :

| Modèle | Homey allumé | Réel 10 % | 70 % | 100 % |
|--------|-------------:|----------:|-----:|------:|
| LTW013 | 6,5 W | 0,9 | 2,6 | 4,5 |
| LCT012 | 6,0 W | 0,9 | 2,5 | 4,4 |
| LST002 | 20,0 W | 1,3 | 9,7 | 18,5 |

Sur les 23 appareils reconnus de ce parc, allumés à 70 % : **Homey annonce 195 W, la mesure
donne 84 W**.

## Comment ça marche

1. L'app lit l'index public de la bibliothèque PowerCalc (`api.powercalc.nl`, 744 modèles).
2. Elle rapproche chaque appareil Homey d'un profil par son modèle : l'app Hue publie
   `settings.Model_ID = "LCT012"`, qui est exactement la clé Signify de la bibliothèque. La
   jointure est directe, pas heuristique — 23 des 26 appareils estimables d'un parc réel.
3. Vous créez un **appareil qui remplace le vôtre** : il reprend ses commandes (allumage,
   gradation, teinte, saturation, température) et y ajoute `measure_power` et `meter_power`.
4. L'app s'abonne aux changements de la source et recalcule ; les commandes faites sur la nouvelle
   tuile sont renvoyées à l'appareil réel.
5. Vous masquez l'appareil d'origine et ne gardez que celui-ci.
6. Un widget de tableau de bord permet aussi d'afficher la puissance estimée à côté de n'importe
   quel appareil.

Stratégies gérées : `lut` (531 profils), `fixed` (134), `linear` (69) — soit 734 des 744.
`composite` et `multi_switch` (10 profils) ne le sont pas.

## Pourquoi la permission `homey:manager:api`

Une app Homey ne voit, par le SDK, que **ses propres** appareils. Or tout le propos de celle-ci
est de mesurer ceux des **autres** apps : la lampe Hue, la prise Tuya, l'imprimante. Il n'existe
pas d'API plus étroite pour cela — `homey:manager:api` est la seule qui ouvre `HomeyAPI.createAppAPI()`.

Elle sert à quatre choses, et à rien d'autre :

| Appel | À quoi il sert |
| --- | --- |
| `devices.getDevices()`, `zones.getZones()` | Lister les appareils candidats à l'appairage, et lire leur pièce pour le diagramme de flux. |
| `device.makeCapabilityInstance()` | S'abonner à `onoff`, `dim`, `light_hue`, `light_saturation`, `light_temperature` de la source. C'est ce qui fait que l'estimation suit l'appareil en temps réel plutôt qu'un sondage. |
| `device.setCapabilityValue()` | Renvoyer vers la source ce que l'utilisateur fait sur la tuile du compagnon, qui la remplace. |
| `devices.setDeviceSettings()` | Tenter de poser `energy_exclude` sur la source pour éviter le double comptage. Refusé aujourd'hui faute de scope (voir plus bas) ; l'app se rabat sur la lecture et un avertissement. |

Aucun autre manager n'est touché : ni Flow, ni utilisateurs, ni système, ni cloud. Le client est
confiné à `runtime/hub.mts`, seul module du projet qui importe `homey-api`, et il est détruit à
l'arrêt de l'app. Un plancher de 60 s entre deux `getDevices()` réseau protège le quota d'Athom.

## Limites connues, et pourquoi

- 🔴 **`measure_power` ne peut pas être ajouté à l'appareil d'origine.** Aucune API n'ajoute de
  capability à l'appareil d'une autre app : côté appareils il n'y a que `getCapabilityValue` et
  `setCapabilityValue`, qui agissent sur une capability existante, et `updateDevice` ne touche que
  `name`, `zone`, `note`, `iconOverride`, `virtualClass`, `uiIndicator`, `hidden`. Le
  `Device#addCapability()` du SDK ne vaut que pour les appareils de sa propre app. C'est pourquoi
  l'app crée un appareil qui **remplace** le vôtre plutôt qu'un appareil qui s'y ajoute — et c'est
  aussi ce que fait *Device Capabilities*, la référence du store, avec son *Advanced Virtual
  Device*.
- 🔴 **Masquer une source et l'exclure de l'Énergie sont deux gestes indépendants.** L'exclusion
  règle l'arithmétique et ne coûte rien ; le masquage touche à l'interface et peut coûter des
  fonctions. Le compagnon d'une lampe la remplace vraiment — il reprend gradation, teinte,
  saturation, température — et masquer l'originale est alors sans perte. Pour tout le reste, le
  compagnon n'est qu'un estimateur : masquer l'imprimante fait perdre ses niveaux d'encre, masquer
  un pont Zigbee fait perdre son bouton d'appairage. L'app avertit désormais quand une source est
  masquée alors que son compagnon ne la remplace pas.
- 🔴 **L'exclusion de la source est manuelle.** Homey applique sa propre estimation forfaitaire à
  l'appareil source ; sans l'exclure, l'onglet Énergie compte deux fois le même appareil et le
  total devient *plus* faux qu'avant l'installation. **Une app ne peut pas le faire elle-même** :
  l'opération `setDeviceSettings` demande le scope `homey.device`, et une app — même avec la
  permission `homey:manager:api` — ne reçoit que `homey.device.readonly` et
  `homey.device.control` (`Error: Missing Scopes`, vérifié sur une Homey Pro). La même limite
  condamne l'approche alternative qui aurait consisté à corriger `energy_value_on` de la source à
  la volée. L'app lit donc l'état réel de la source et affiche un avertissement sur l'appareil
  virtuel tant que **Réglages → Énergie → Exclure de l'Énergie** n'est pas coché côté source.
  L'avertissement disparaît tout seul dès que c'est fait.
- **Température de couleur.** Homey expose `light_temperature` dans 0..1 et ne dit jamais quelle
  est la plage physique de la lampe ; les tables sont en mired absolus. L'app suppose 153–500,
  la plage des Philips Hue, et le rend réglable par appareil. C'est la principale source
  d'imprécision sur une lampe d'une autre marque.
- **Profils « consommation propre ».** Le profil d'une prise ou d'un variateur (`smart_switch`,
  `smart_dimmer`, `network`, `ups`, `power_meter` — une centaine de profils) décrit l'appareil,
  **pas la charge qu'il pilote**. Une innr SP 120 vaut 0,6 W, ce qui est la prise et non la lampe
  branchée dessus. L'appairage le signale explicitement.
- **Hors ligne.** Un profil jamais téléchargé ne peut pas être ajouté sans Internet. Ceux déjà
  en cache continuent de fonctionner, y compris après redémarrage.
- **Trous de comptage.** Si l'app est arrêtée plus de 15 minutes, la période n'est pas
  extrapolée : `meter_power` étant monotone, une erreur d'extrapolation serait définitive. Mieux
  vaut un trou qu'un mensonge irréversible.

## Cartes Flow

Homey génère déjà les cartes de `measure_power` pour chaque appareil. Ce que l'app ajoute porte
sur le **logement entier**, qui n'a aucun événement propre :

- *La puissance estimée du logement dépasse X W* — au moment du franchissement, pas tant que la
  valeur reste au-dessus.
- *La part non mesurée dépasse X %* — un bond signale en général un appareil que rien n'estime.
- Les deux conditions correspondantes.
- *Régler la puissance manuelle de …* — pour un appareil dont la consommation dépend d'un
  programme.

Le seuil vit dans l'argument de chaque Flow. L'app publie le couple avant/après et chaque Flow
juge son propre franchissement : dix Flows peuvent avoir dix seuils sans que l'app en sache rien.

## Développement

```sh
npm ci
npm run typecheck
npm test                 # tests unitaires, dont des tables de mesure réelles en fixture
npm run test:runtime     # tests d'exécution du hub, avec homey-api substitué
npm run test:all
npm run validate:publish
```

## Crédits

Les profils de consommation viennent du projet
[homeassistant-powercalc](https://github.com/bramstroker/homeassistant-powercalc) de Bram
Stroker et de ses contributeurs, publié sous licence **MIT**. Ils sont téléchargés à l'exécution
depuis `api.powercalc.nl` et mis en cache localement ; rien n'est redistribué avec cette app.
Chaque mesure a été prise au wattmètre sur un appareil réel par un contributeur du projet.

## Soutenir l'app ❤️

Cette app est gratuite, écrite et maintenue sur mon temps libre. Si elle vous aide à suivre la consommation électrique de votre maison dans Homey, vous pouvez soutenir le travail :

- ☕ Buy me a coffee : https://buymeacoffee.com/byackee
- 🌐 Tous mes projets & liens : https://byackee.github.io/
- 💎 Crypto (EVM — ETH, Base, Polygon, Arbitrum, BNB) : `0x7f57f6ad25c501deb2fcaca863264f593efe31d8`
