# Contrôle du projet — 16 décembre 2026

## Dépôt GitHub
Dépôt : https://github.com/Tabandfiles/tableaux-et-methodes

Le dernier commit retrouvé avant les modifications de cette session est 618619320d91c5f14acd81eba69124ab228d2490. Les fichiers README, catalogue, CSV de démarrage et guide stock ont été relus depuis la branche par défaut.

Le catalogue du dépôt a été actualisé au 16/12/2026. Les deux pages GitHub Pages (accueil et catalogue) n'ont pas pu être ouvertes par l'outil de consultation ; leur accessibilité et la version servie restent non vérifiées. La recherche d'exécutions Actions pour le commit de référence et l'événement push a retourné une liste vide. Cela ne permet pas de conclure sur une éventuelle publication manuelle depuis les paramètres Pages.

## Classeur de stock ODS
Un classeur local de démonstration a été créé : Tableaux_Methodes_Suivi_Stock_v0.1.ods. Il comporte trois onglets : Articles, Mouvements et Lisez-moi. Il prépare 500 articles et 1 000 mouvements, avec cumul Entrées/Sorties par référence, stock calculé, seuil, alerte, validations de données et mise en forme conditionnelle.

Le classeur a été converti en ODS avec LibreOffice, puis rouvert/reconverti en XLSX pour contrôler les résultats :
- ART-001 : 12 + 5 - 9 = 8 ; alerte OK.
- ART-002 : 8 + 0 - 6 = 2 ; alerte À COMMANDER.
- ART-003 : 3 + 0 - 0 = 3 ; alerte OK.
- Ligne article vide : cellules calculées vides.
- Formules, validations de données et règle conditionnelle retrouvées après conversion.

Ce contrôle automatise la vérification des calculs et de la conservation des règles ; il ne remplace pas une recette manuelle en interface graphique ni un test indépendant. Le stock négatif n'est pas bloqué. Excel n'est pas certifié. Le modèle n'est pas encore commercialisable.

Guide : modeles/LISEZ-MOI-stock.md.

## Prospection nationale
Le CSV de prospection n'a pas été modifié. Les coordonnées existantes ne sont pas déclarées revalidées individuellement le 16/12/2026. Aucun besoin commercial n'est confirmé et aucun contact n'a été effectué.

## Prochaines priorités
1. Faire la recette manuelle du classeur ODS dans Calc : saisies, validations, stock négatif, filtres, sauvegarde/réouverture.
2. Faire tester le classeur par une personne indépendante.
3. Réussir à vérifier la configuration et la version publique GitHub Pages.
4. Reprendre la qualification des prospects à partir de pages officielles, en enregistrant URL et date de vérification.

Aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée et aucun engagement juridique pris.
