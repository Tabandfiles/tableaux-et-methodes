# Contrôle complémentaire du suivi de stock v0.2 — 2 janvier 2027

## Périmètre

Contrôle réalisé sur une copie du fichier ODS fourni dans la conversation. Le fichier source n'a pas été modifié. La copie corrigée est disponible dans la conversation sous le nom `Tableaux_Methodes_Suivi_Stock_v0.2-correction-filtre.ods`.

## Défaut détecté

Lors de la conversion de contrôle ODS vers XLSX avec LibreOffice, le filtre automatique de la feuille **Articles** couvrait `A1:L501`, alors que la feuille comporte 13 colonnes, de A à M. La colonne **Contrôle référence** (M) était donc exclue de la plage de filtre.

## Correction réversible

Sur une copie du fichier ODS, la plage de base de données de la feuille Articles a été étendue de `Articles.A1:Articles.L501` à `Articles.A1:Articles.M501`. Aucune autre plage n'a été modifiée.

## Vérification après correction

Une nouvelle conversion de la copie corrigée avec LibreOffice a confirmé :

- Articles : filtre `A1:M501`, 2 validations de données et 2 règles de mise en forme conditionnelle.
- Mouvements : filtre `A1:G1001`, 3 validations de données.
- Lisez-moi : aucune plage de filtre attendue.
- Valeurs calculées des exemples : ART-001 = 8 / OK ; ART-002 = 2 / À COMMANDER ; ART-003 = 3 / OK.

## Limites

Ce contrôle confirme la plage de filtre après conversion, pas le comportement manuel complet du tri et des filtres dans Calc. Les essais interactifs, collages multiples, dates, références inexistantes, test indépendant et compatibilité Excel restent à réaliser. Le classeur ne doit pas être présenté comme validé pour livraison.

## Site et dépôt

Le 2 janvier 2027, le dépôt public `Tabandfiles/tableaux-et-methodes` est accessible sur la branche `main`. Le catalogue du dépôt indique l'état au 1er janvier 2027. Le déploiement GitHub Pages n°346, associé au commit `c965c8c3a8b2d7ace97f203cb9bd5965a8b4dad4`, est terminé avec la conclusion `success`.

Une lecture publique indépendante du site et du catalogue a confirmé le contenu du 1er janvier 2027, avec une dernière modification HTTP au 1er janvier 2027 à 18:14:22 GMT pour l'accueil et 18:14:23 GMT pour le catalogue.

Aucun prospect n'est ajouté dans ce contrôle. Aucun contact commercial n'a été effectué.
