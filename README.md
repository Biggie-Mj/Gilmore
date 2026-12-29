# Les Glorieuses Galeries de Gilmore

Prototype de validation artistique et fonctionnelle (phase 1).

## Essayer

Ouvrir index.html dans un navigateur. Les illustrations et la police sont dans assets/. Le prototype comporte un accueil peint, 6 rayonnages pilotes, un catalogue, une fiche, un coffre, une galerie séparée des Vestiges et un atelier d'export PNG.

Le dépôt public contient 19 objets de démonstration originaux, jamais les fiches du recueil. Pour utiliser le catalogue privé, ouvrir « Base privée » puis importer Gilmore-Butin.json. Les 1 513 fiches sont stockées dans IndexedDB sur l'appareil. La sauvegarde JSON exporte les objets et les illustrations personnalisées.

## Règles

Les quantités et pondérations reprennent les tables Gilmore. Un filtre réduit le répertoire et conditionne les probabilités aux puissances et familles disponibles. Les Vestiges et autres objets évolutifs sont exclus de toutes les propositions de butin. Les objets de démonstration n'ont pas la valeur d'un audit d'équilibrage.

## Périmètre

Six illustrations génériques et deux décors de coffre (givre et neutre), mode privé, recherche, édition simple, tirage et remplacement, aperçu et export PNG. L'édition complète des états/variantes, la bibliothèque d'art définitive, la PWA installable, les exports PDF longue description et le registre de distribution seront développés après validation. Les 21 autres thèmes utilisent provisoirement le coffre neutre.

## Contrôles

Tests JavaScript : 10 000 tirages sur la base privée, 976 candidats, 105 objets évolutifs exclus, contrôle de masquage du nom dans le rendu Canvas. Le rendu iPad réel n'a pas encore été testé. Aucun contenu privé n'est publié.
