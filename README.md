# Galaxy S22 · Studio 3D

Une maquette 3D interactive du Samsung Galaxy S22 réalisée avec [Three.js](https://threejs.org) (v0.160), dans un seul fichier HTML sans dépendance à installer.

![Aperçu du rendu](screenshot.png)

## Lancer

Ouvrir simplement `galaxy-s22-3d.html` dans un navigateur moderne (double-clic suffit — les bibliothèques sont chargées via CDN). Aucun serveur ni build n'est nécessaire.

## Fonctionnalités

- Modèle aux dimensions réelles (146 × 70,6 × 7,6 mm) : cadre aluminium, verre dépoli, module photo « contour cut » épousant le coin
- Face / dos, rotation auto et remise à zéro de la vue
- Écran ON/OFF (heure et date affichées en direct)
- Finition de verre dépoli / brillant
- Choix de la couleur du dos (palette + sélecteur libre)
- Contrôles souris : glisser pour tourner, molette pour zoomer
- Raccourcis clavier : `F` face/dos, `E` écran, `V` finition, `R` rotation, `C` vue par défaut

## Technique

- Three.js + OrbitControls, RoundedBoxGeometry, RoomEnvironment (éclairage image-based)
- Matériaux physiques (MeshPhysicalMaterial) : verre granuleux via texture procédurale, métaux, clearcoat
- Géométries : extrusion de formes arrondies, révolution (LatheGeometry) pour les objectifs
- Rendu ACES filmic, antialias, textures générées en canvas (logo, écran, grain)
