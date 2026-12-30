# Contrôle du 30 décembre 2026 — Tableaux & Méthodes

## Dépôt et site public

- Dépôt : public, actif, non archivé, branche par défaut `main`.
- Droits de la connexion : `push` et `admin`.
- Dernier commit observé avant ce contrôle : `1a91c3f4f4ccf8e127bf67e19d59f631c18e50ac`, daté du 29/12/2026 à 18:24:05 UTC.
- GitHub Pages est activé (`has_pages=true`).
- Accueil et catalogue publics récupérés le 30/12/2026 ; les deux réponses indiquent `Last-Modified: Tue, 29 Dec 2026 18:24:48 GMT`.
- Le catalogue public présente encore « Version actualisée du 27 décembre 2026 » et « référence actualisée au 27 décembre 2026 » avant la correction de cette session.
- La lecture du site public a réussi via extraction web indépendante. Les ouvertures directes par d'autres voies ont échoué ; cela ne signifie pas que le site est indisponible.
- Le mode précis de publication Pages n'est pas confirmé : l'outil GitHub n'a pas permis de lire l'endpoint de configuration Pages ni la collection des workflows Actions.

## Contrôle du classeur ODS v0.2 fourni dans cette session

Fichier source contrôlé : `/mnt/data/Tableaux_Methodes_Suivi_Stock_v0.2.ods` (47 432 octets). Le fichier source n'a pas été modifié.

Une copie a été convertie avec LibreOffice en XLSX dans un répertoire temporaire, puis inspectée avec openpyxl.

Résultats observés dans la copie XLSX :
- Feuilles : `Articles`, `Mouvements`, `Lisez-moi`.
- Dimensions utilisées par Calc : Articles 501 lignes × 13 colonnes ; Mouvements 1001 lignes × 7 colonnes ; Lisez-moi 11 lignes × 2 colonnes.
- Validations de données conservées : 2 dans Articles, 3 dans Mouvements.
- Mises en forme conditionnelles conservées : 2 dans Articles.
- Formules présentes dans les colonnes de calcul de la feuille Articles ; les valeurs mises en cache pour les trois exemples sont respectivement 8, 2 et 3.
- Conversion ODS vers XLSX effectuée sans erreur signalée par LibreOffice.

Limites : ce contrôle démontre uniquement que la conversion s'est terminée et que ces éléments structurels étaient présents dans le XLSX obtenu. Il ne valide pas les interactions dans Excel, les saisies, les tris, les filtres, les collages, les alertes, l'impression, ni l'équivalence de comportement entre Calc et Excel. Aucun test utilisateur indépendant n'a été réalisé. Le classeur reste un prototype non disponible à la commande ou à la livraison.

## État de la recette

Le plan de recette `modeles/RECETTE_UTILISATEUR_stock_v0.2.md` reste un plan à exécuter. Les scénarios T01 à T15 ne sont pas déclarés réussis par ce contrôle. La prochaine étape est d'exécuter chaque scénario dans LibreOffice Calc sur une copie, de consigner les résultats observés, puis de demander un test indépendant.

## Prospection nationale

Aucune nouvelle entreprise n'a été ajoutée ou requalifiée pendant ce contrôle. Les coordonnées déjà inscrites ne sont pas réputées revalidées aujourd'hui. Les besoins restent inconnus tant qu'ils ne sont pas confirmés par les entreprises. Aucun contact n'a été effectué.

## Garde-fous

Aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée, aucun engagement juridique pris.

## Prospection nationale — ajout du 30 décembre 2026

Deux pistes corses ont été vérifiées sur les sites officiels et ajoutées à `suivi-prospection.csv` :
- SariH2O, Corse-du-Sud : secretariat@sarih2o.fr, 04 95 26 49 40, coordonnées publiées sur https://sarih2o.fr/ ; commune du siège non confirmée.
- Climaticorse, Linguizzetta (Haute-Corse) : climaticorse@wanadoo.fr, 04 95 38 83 57, adresse et coordonnées publiées sur https://www.climaticorse.fr/contact.

Les deux besoins de tableur restent inconnus ; aucun contact n'a été effectué. La fiche de qualification est `qualification-prospects-corse-30-dec-2026.md`.

## Publication après actualisation du catalogue

Le fichier `catalogue.html` dans `main` a été actualisé au 30/12/2026. Une lecture publique immédiatement après les commits a toutefois encore renvoyé l'ancien contenu au 27/12/2026 avec `Last-Modified: Tue, 29 Dec 2026 18:24:48 GMT`. La publication du nouveau catalogue n'est donc pas encore confirmée ; ne pas annoncer la mise à jour comme visible publiquement tant que le contrôle live ne la constate pas.
