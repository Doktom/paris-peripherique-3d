# Périphérique — Paris sans fin

Jeu de conduite 3D infini dans le navigateur, construit avec Three.js (r128). On roule sur une autoroute procédurale sans fin qui traverse Paris : immeubles haussmanniens, quais de Seine, tunnels, bois, et la tour Eiffel illuminée à l'horizon.

**Jouer :** https://doktom.github.io/paris-peripherique-3d/

## Fonctionnalités

- Autoroute procédurale infinie (3 voies par sens, muret central, courbes douces), générée par tronçons de 100 m.
- Zones variées : quartiers haussmanniens, quais de Seine avec ponts et péniches, bois, tunnels à éclairage sodium.
- Monuments à l'horizon : tour Eiffel (phare tournant, scintillement la nuit), tour Montparnasse, Sacré-Cœur, La Défense.
- Conduite réaliste : boîte auto 6 rapports, courbe de couple, adhérence selon la météo, sous-virage, frein à main et dérive, roulis et tangage.
- Circulation avec IA : suivi de voie, distances de sécurité, changements de voie avec clignotant, camions, taxis, sens inverse.
- Collisions selon la masse des véhicules, tête-à-queue, warnings, étincelles sur les glissières, jauge de carrosserie.
- Météo dynamique : soleil, nuages, pluie, orage (éclairs et tonnerre), brouillard, neige qui s'accumule.
- Cycle jour-nuit : étoiles, lune, fenêtres éclairées, lampadaires.
- Score : distance, dépassements, « Frôlé ! », radars (−300 points au-dessus de 110 km/h). Meilleur score enregistré localement.
- Son synthétisé (moteur, vent, pluie, crissements, klaxon) avec Web Audio.

## Commandes

| Touche | Action |
|---|---|
| ↑ / Z | Accélérer |
| ↓ / S | Freiner, reculer |
| ← → / Q D | Diriger |
| Espace | Frein à main |
| C | Caméra (poursuite, éloignée, capot) |
| M | Météo suivante |
| H | Avancer l'heure de 3 h |
| K | Klaxon |
| V | Couleur de la voiture |
| P / Échap | Pause |

Sur mobile, des boutons tactiles apparaissent.

## Lancer en local

Aucun build. Ouvrir `index.html` dans un navigateur récent (Three.js est chargé depuis cdnjs, il faut donc une connexion Internet).

## Licence

MIT
