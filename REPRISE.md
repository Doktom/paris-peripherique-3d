# Fichier de reprise — Périphérique, Paris sans fin

Ce fichier sert à reprendre le projet plus tard (seul ou avec un assistant IA) sans rien redécouvrir.

## État au 22/12/2026

- Jeu complet et jouable, testé de jour, de nuit, sous pluie, neige, brouillard, en tunnel et sur les quais de Seine. Environ 110 images/s, ~315 appels de dessin.
- Tout tient dans `index.html` (HTML + CSS + un seul script, sans build). Three.js **r128** chargé depuis cdnjs.
- En ligne : https://doktom.github.io/paris-peripherique-3d/

## Architecture du script (dans l'ordre du fichier)

| Bloc | Rôle |
|---|---|
| Renderer & scene | WebGLRenderer, ombres PCF, tone mapping ACES, sortie linéaire (pas sRGB). |
| Textures | Toutes générées sur canvas : route (marquages), herbe, pavés, carrelage de tunnel, zinc avec lucarnes, façades haussmanniennes (`facade()`, 3 variantes + carte émissive des fenêtres allumées), panneaux, treillis de la tour Eiffel. |
| Road geometry | `cx(u)` = abscisse du centre de la route en fonction de `u` (≈ z), `theta(u)` = cap de la route, `wp(u,s,y)` = coordonnées route → monde. `s` > 0 = à droite (nos voies), `s` < 0 = sens inverse. |
| `ctype(i)` | Type du tronçon `i` (100 m) : `city`, `seine`, `park`, `tunnel`. Zone 1 forcée en Seine, zone 3 avec un tunnel. |
| Instanced world parts | `IM` = InstancedMesh partagés (façades `fa0..2`, `roof`, `box` générique coloré, `sky`, `trunk`, `crown`, `lampH`, `tunL`). `glowL` / `glowT` = Points additifs pour les halos. |
| Chunks | `buildChunk(i)` crée les bandes (route, bas-côtés, glissières, murets, tunnel) et remplit des listes d'instances ; `rebuildInst()` recopie toutes les instances quand l'ensemble des tronçons change ; `updateChunks()` garde les tronçons de -2 à +7. |
| Landmarks | `makeEiffel`, `makeMontparnasse`, `makeSacre`, `makeDefense`. Matériaux sans brouillard ; brume calculée à la main dans `updateLandmarkHaze`. Ils sont replacés loin devant une fois dépassés (`LM`, champs `mn` / `rg` = distance latérale). |
| Cars | `KINDS` (hatch, sedan, suv, van, truck, taxi) : profils latéraux extrudés. `carGeos()` met en cache les géométries fusionnées par type, `makeCar()` construit une voiture (feux, halos, clignotants). |
| Player | État `P` (u, s, cap `H`, direction de la vitesse `phi`, vitesse `v`, lacet, rapport, dégâts, score). |
| Weather & time | `WX` = préréglages météo ; `W` = valeurs courantes interpolées ; `G` = état global (heure, météo, caméra, tunnel, exposition). |
| Traffic | `npcs`, `spawn()`, `updateTraffic()` (suivi, distance de sécurité, changements de voie, dépassements, « Frôlé ! »), `placeNPCs()`. |
| Audio | Web Audio synthétisé, démarré au clic sur « Prendre la route ». |
| Physics | `physics(dt)` en sous-pas de 1/120 s : moteur + boîte, freinage, traînée, lacet limité par l'adhérence, glisse (`H` vs `phi`), murs. `collisions()` : boîtes en coordonnées route, choc 1D selon les masses. |
| Camera / Env | `updateCamera` (3 modes + orbite du menu), `updateEnv` (soleil/lune, couleurs du ciel, brouillard, lumières, route mouillée, neige, exposition, carte d'environnement PMREM toutes les 2,5 s). |
| Loop | `frame()`, puis `start()` (compatible rechargement à chaud `claude.hot`). |

## Pièges déjà rencontrés (à ne pas refaire)

1. **InstancedMesh r128** : `setColorAt` crée le tampon avec `this.count`. Il faut appeler `setColorAt` sur toute la capacité **avant** de mettre `count = 0`, sinon le tampon est vide et tout sort noir.
2. **Shader du ciel + PMREM** : un `ShaderMaterial` rendu dans la carte d'environnement doit finir par `#include <encodings_fragment>`, sinon la sortie est mal encodée (RGBE) et tous les matériaux Standard deviennent noirs.
3. JavaScript refuse `-x**2` : écrire `-(x**2)`.
4. Les monuments trop éloignés sur le côté (> 400 m) sont cachés par les immeubles. Les garder à environ 300–550 m de l'axe et loin devant.

## Tester

- Ouvrir `index.html` (il faut Internet pour cdnjs).
- Pour déboguer, le script est dans un bloc `{ … }` : exposer temporairement `window.__d={scene,renderer,G,P,W,ctype}` dans `start()` pour piloter l'heure (`G.time`), la météo (`Object.assign(W, …)`) ou la position (`P.u`, `P.s`).
- Vérifier la syntaxe : extraire le dernier `<script>` et lancer `node --check`.

## Idées pour la suite

- Reflets des lampadaires sur la route mouillée et gouttes sur l'écran en vue capot.
- Modèles de voitures plus détaillés (rétroviseurs, jantes, vitres arrière).
- Arc de Triomphe et Notre-Dame en monuments supplémentaires.
- Bretelles de sortie, échangeurs, ralentissements et bouchons aux heures de pointe.
- Musique d'ambiance et radio, classement en ligne.
- Version mobile : inclinaison du téléphone pour diriger.
