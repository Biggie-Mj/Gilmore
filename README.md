# Les Glorieuses Galeries de Gilmore — v1.1.2

Catalogue privé d’objets magiques, générateur de butin pondéré D&D 5e, registre des groupes et atelier d’export JPEG/PDF.

## Version 1.1.2

- Export des Vestiges jusqu'au palier maximal sélectionné : texte cumulatif, rareté du stade atteint, aperçu et possibilité d'ajuster le texte joueur sans modifier la fiche MJ. Si le découpage ne peut pas être établi (notamment certaines progressions par runes ou fragments), le MJ renseigne le texte autorisé avant tout export. Les Vestiges restent exclus du coffre et du loot.

## Version 1.1.1

- Double halo lumineux discret selon la rareté des glyphes, dans le catalogue, les fiches, le coffre et les exports ; accent doré sur les rayonnages. Les images personnalisées ne sont pas modifiées.

## Version 1.1.0

- Nouvelle collection de glyphes d’énergie originaux inspirés de la direction artistique d’Arkanum, colorés par rareté. Nouveau logo de coffre étoilé. Les cadres et les illustrations personnalisées sont conservés. Les glyphes sont mis en cache hors ligne.

## Version 1.0.2

- Illustration prolongée sous les bordures des neuf cadres (marge de 3 % au lieu de 7 %), uniformément dans le recadrage, les fiches, le coffre et les exports JPEG/PDF.

## Version 1.0.1

- Recadrage tactile : glissement à un doigt, pincement à deux doigts, aperçu en direct sous le cadre de rareté de la variante active. L’image est enregistrée sans le cadre, qui reste dynamique.

## Version 1.0.0

- JPEG à 88 % de qualité pour les fiches et les feuilles de butin, y compris via le partage natif ; PDF conservé.
- Rareté affichée une seule fois lorsqu’elle sert également de libellé de palier. Les états distincts des Vestiges sont conservés.
- Fiches de hauteur adaptative, sous-titres, listes et tableaux reconstitués à l’affichage et dans les exports.
- Navigation inférieure, panneaux de filtres indépendants, interface pour iPad paysage et iPhone.
- Illustrations génériques spectrales et cadres de rareté, remplacement local et recadrage carré avec zoom.
- Noms masquables individuellement dans le coffre et les exports ; le MJ garde accès aux véritables noms. Les Vestiges et objets évolutifs restent exclus des tirages.

## Installation et confidentialité

Servir le dossier `dist` sur HTTPS (ou localhost). Sur Safari iOS/iPadOS utiliser Partager > Sur l’écran d’accueil. Le service worker met en cache les ressources après le premier chargement. Les données importées, les modifications et les images personnalisées sont conservées dans IndexedDB sur cet appareil. Sauvegarder régulièrement en JSON avant de changer d’appareil.

Le dépôt contient uniquement des objets fictifs de démonstration et des illustrations génériques originales. Importer localement `Gilmore-Catalogue-Prive.json` pour accéder au catalogue personnel. Ne jamais déposer les descriptions des ouvrages dans ce dépôt.

Le texte du catalogue est visible par défaut dans la carte d’objet, sauf si l’option de masquage est activée. Les notes personnelles du MJ ne sont pas exportées.
