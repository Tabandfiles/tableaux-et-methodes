# Contrôle du 26 décembre 2026 — recette complémentaire du suivi de stock v0.2

## Dépôt et site public

- Dépôt : [Tabandfiles/tableaux-et-methodes](https://github.com/Tabandfiles/tableaux-et-methodes), branche `main`.
- Dernier commit observé avant ce rapport : `935c6bf7d6b892921ada09d00e2c0cd12696f735`, daté du 25/12/2026 à 18:21:20 UTC.
- Accueil public récupéré le 26/12/2026 : https://tabandfiles.github.io/tableaux-et-methodes/
- Catalogue public récupéré le 26/12/2026 : https://tabandfiles.github.io/tableaux-et-methodes/catalogue.html
- Le catalogue servi indique « Version actualisée du 24 décembre 2026 » et son en-tête HTTP `Last-Modified` est `Fri, 25 Dec 2026 18:22:09 GMT`. Le contenu public est cohérent avec le catalogue de la branche `main` récupéré lors de ce contrôle.
- Le contrôle web direct via le moteur de recherche n'a pas ouvert les URL, mais la lecture indépendante des deux pages a réussi ; il ne s'agit donc pas d'un site indisponible.

## Recette exécutée sur une copie temporaire

Le fichier source `Tableaux_Methodes_Suivi_Stock_v0.2.ods` a été copié vers `/tmp`. Les tests ont été exécutés dans LibreOffice Calc via UNO sur cette copie ; le fichier source n'a pas été modifié.

| Essai | Manipulation sur copie | Résultat observé |
|---|---|---|
| Référence nominale | Lecture ART-001 avant modification | Stock calculé = 8 ; alerte = OK ; contrôle référence = OK |
| Sortie excessive | Ajout d'une sortie de 20 pour ART-001 | Stock calculé = -12 ; alerte = STOCK NÉGATIF |
| Référence dupliquée | Ajout de ART-001 en deuxième ligne article | Les deux lignes portent le contrôle DOUBLON |
| Persistance | Enregistrement de la copie ODS, fermeture et réouverture | Valeur -12, alerte STOCK NÉGATIF et deux contrôles DOUBLON conservés |
| Validation référence | Inspection de la cellule de référence | Validation personnalisée active avec message d'erreur ; formule de contrôle d'unicité présente |
| Validation mouvements | Inspection des cellules de référence, type et quantité | Listes de référence et Entrée/Sortie actives ; quantité entière strictement positive |

Le fichier de test recalculé est resté dans l'espace temporaire de la session et n'a pas été publié. Aucun nouveau classeur commercial n'a été créé.

## Ce que ces essais ne valident pas

- Utilisation manuelle complète avec la souris et les listes déroulantes dans une session utilisateur.
- Tri et filtres sur les plages complètes.
- Collage multi-cellules et collage de données externes.
- Tests de dates et de références inexistantes.
- Test indépendant sur un autre poste et compatibilité Excel.
- Test d'impression physique.

Le prototype reste **non disponible à la commande et à la livraison**.

## Prospection nationale

Le fichier `suivi-prospection.csv` a été relu. Les dernières entrées datent du 25/12/2026 (TEMPEA, Grand Est ; Team Piscines, La Réunion). Aucune nouvelle entreprise n'a été ajoutée pendant ce contrôle. Les besoins restent « Non - inconnu » et aucun contact n'a été effectué. Les coordonnées historiques doivent être revalidées sur leurs pages officielles avant toute utilisation.

## Prochaine priorité

1. Tester tri, filtres, collage multi-cellules et références inexistantes sur copies.
2. Effectuer un parcours utilisateur complet au clic dans Calc.
3. Faire réaliser un test indépendant et vérifier Excel séparément si nécessaire.
4. Seulement après validation, préparer un exemple ODS public et mettre à jour le catalogue.

Aucun e-mail commercial envoyé, aucune dépense engagée, aucun engagement juridique pris.
