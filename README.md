# Les Glorieuses Galeries de Gilmore — v0.2
Application locale de gestion des objets magiques, catalogue filtrable, Vestiges, générateur de butin pondéré, journal et export joueur PNG/PDF. Interface française, adaptée aux tablettes.

Le dépôt public contient uniquement les objets fictifs de démonstration et les illustrations génériques originales. Importer localement le JSON privé `Gilmore-Butin.json` pour accéder au catalogue personnel. Ne jamais déposer les descriptions des ouvrages dans ce dépôt public.

Servir ce dossier sur HTTPS (ou localhost) pour installer la PWA. Les données importées, les modifications et les images personnalisées sont conservées dans IndexedDB sur cet appareil. Utiliser régulièrement la sauvegarde JSON et vérifier son contenu avant de changer d'appareil. Les objets évolutifs sont toujours exclus du générateur. L'export joueur ne révèle les propriétés que si un texte joueur est renseigné et activé.

Les illustrations par type sont génériques et remplaçables. Pas de synchronisation serveur ; le service worker met en cache les ressources publiques.
