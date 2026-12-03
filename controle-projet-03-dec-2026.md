# Contrôle du projet — 3 décembre 2026

## Vérification du dépôt et du site public

Le dépôt `Tabandfiles/tableaux-et-methodes` a été relu sur la branche par défaut. Les fichiers `README.md`, `index.html`, `catalogue.html`, `sitemap.xml`, `suivi-prospection.csv` et le rapport de recette du 2 décembre ont été consultés.

Le site public, son catalogue HTML et le sitemap ont été récupérés directement après publication. Les trois URL répondent et le contenu du site correspondait au dépôt avant les corrections de cette mise à jour.

## Recette du Tableau simple : état confirmé

Le rapport de recette graphique du 2 décembre décrit des essais effectués dans LibreOffice Calc 25.2.3.2 sur des copies temporaires :
- ouverture et sélection dans les listes Priorité et Statut ;
- refus d'un statut invalide par une alerte STOP, avec conservation de la valeur antérieure ;
- filtre Priorité = « Urgente », ne laissant visible que DEM-004 ;
- copie de F5 vers K5 avec copie de la validation, puis annulation.

Ces essais sont réussis, mais ne constituent pas une recette complète ni un test utilisateur indépendant.

Restent à tester : tri ascendant/descendant, filtres Statut/Date/Responsable, collage de plages et collage spécial, saisie de dates, références en double, dernière ligne, impression physique, compatibilité Excel et test extérieur.

## Corrections de contenu publiées

- La page d'accueil précise maintenant quels essais interactifs ont déjà réussi et lesquels restent à réaliser.
- Le catalogue HTML est daté du 3 décembre 2026 et donne le même état de validation.
- Le sitemap porte la date du 3 décembre pour les pages HTML mises à jour.
- Le README distingue explicitement les essais réussis du 2 décembre des essais encore en attente.

Aucun ODS n'a été publié et aucun statut « prêt à vendre » n'a été attribué.

## Prospection nationale

Le CSV contient 46 lignes de données (47 lignes avec l'en-tête), 17 colonnes et 46 entreprises distinctes. Les champs « Besoin confirmé? » restent à « Non - inconnu » et aucun contact n'est déclaré effectué. Aucun nouveau prospect n'a été ajouté pendant cette session : aucune nouvelle piste n'a été suffisamment vérifiée sur une source officielle pour justifier une ligne supplémentaire.

## Limites et garde-fous

- Le PDF binaire historique `catalogue.pdf` n'a pas été remplacé : le connecteur utilisé pour les modifications GitHub prend en charge ici les fichiers texte, pas le remplacement vérifié de ce binaire.
- Pas de test utilisateur indépendant, Excel ou impression physique.
- Aucun e-mail commercial, appel ou formulaire envoyé.
- Aucune dépense et aucun engagement juridique.
