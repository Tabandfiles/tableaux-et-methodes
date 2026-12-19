# Contrôle du projet — 19 décembre 2026

## Dépôt GitHub

- Dépôt public : https://github.com/Tabandfiles/tableaux-et-methodes
- Branche par défaut : `main`.
- Permissions de l'intégration : lecture et écriture autorisées.
- Dernier commit observé au début du contrôle : `11ae805fa22524bda20066c407249165a4a28d88` (rapport du 18 décembre).
- Le catalogue dans `main` est daté du 18/12/2026 et annonce correctement le suivi de stock comme prototype en préparation, sans téléchargement public.

Le contrôle des exécutions Actions pour le commit `11ae805fa22524bda20066c407249165a4a28d88`, événement `push`, retourne zéro workflow. Le statut combiné ne retourne aucun contrôle. Cela ne permet pas de conclure que GitHub Pages est désactivé : la publication peut être configurée depuis une branche. Aucun paramètre de Pages n'a été changé.

## Site public

Les deux URL ont été soumises à une ouverture directe pendant ce contrôle :
- https://tabandfiles.github.io/tableaux-et-methodes/
- https://tabandfiles.github.io/tableaux-et-methodes/catalogue.html

L'outil de consultation a renvoyé une erreur interne / URL inaccessible pour les deux pages. L'état public du 19/12/2026 est donc **non vérifié**. Ne pas reprendre comme fait actuel le constat d'accessibilité du 18/12.

## Suivi de stock : v0.2 locale créée et recalculée

Le fichier de départ `/mnt/data/Tableaux_Methodes_Suivi_Stock_v0.1.ods` existe dans l'espace de travail. Il a été converti avec LibreOffice en XLSX pour inspection. Constat de la v0.1 :
- 3 feuilles : Articles, Mouvements, Lisez-moi ;
- 500 lignes de données Articles et 1 000 lignes de données Mouvements préparées ;
- 1 validation dans Articles, 3 dans Mouvements ;
- l'alerte d'origine ne distinguait pas un stock négatif de l'état À COMMANDER ;
- aucun contrôle de doublon n'était présent.

Une copie a été améliorée, convertie en ODS puis recalculée :
- nouvelle alerte explicite `STOCK NÉGATIF` ;
- colonne `Contrôle référence` avec détection des doublons ;
- validation personnalisée d'unicité de la référence ;
- messages de validation de type arrêt ;
- mise en forme conditionnelle supplémentaire pour les doublons.

Scénarios rejoués sur des copies temporaires :
- jeu normal : ART-001 = 8 / OK ; ART-002 = 2 / À COMMANDER ; ART-003 = 3 / OK ;
- sortie excessive sur ART-001 : stock -3 / STOCK NÉGATIF ;
- référence ART-001 dupliquée : les deux lignes indiquent DOUBLON.

Après aller-retour ODS → XLSX, inspection : 3 feuilles, 2 validations dans Articles, 3 dans Mouvements, 2 règles conditionnelles dans Articles. Le fichier v0.2 est joint à la conversation sous `Tableaux_Methodes_Suivi_Stock_v0.2.ods`. Il n'est pas publié dans le dépôt ni sur le site.

Limites : les interactions au clic dans l'interface graphique, le tri, les filtres, les collages utilisateur, la sauvegarde/réouverture manuelle, le test indépendant et Excel restent à vérifier. Les tests de scénarios ont été exécutés sur des copies temporaires. Le modèle n'est pas commercialisable.

## Prospection nationale

Aucune nouvelle entreprise ni coordonnée ajoutée le 19/12. Le CSV existant contient des pistes de plusieurs régions et DROM, mais les coordonnées ne sont pas individuellement revalidées dans ce contrôle. Aucun besoin de tableur n'est confirmé ; aucun contact n'a été effectué.

## Actions réalisées ce jour

1. Inspection du dépôt, de la branche, du catalogue, du guide stock et du CSV de prospection.
2. Contrôle du site public tenté, mais non concluant.
3. Création et recalcul local du classeur ODS v0.2 avec les contrôles stock négatif et doublons.
4. Mise à jour du guide technique dans GitHub pour documenter précisément les changements et limites.
5. Aucune publication binaire ni modification du catalogue public.

## Prochaine priorité

1. Recette manuelle du classeur v0.2 dans Calc (listes, saisies invalides, filtres, tri, copier-coller, sauvegarde/réouverture).
2. Faire exécuter un scénario par un testeur indépendant.
3. Diagnostiquer le mode GitHub Pages depuis les paramètres de publication ou l'interface GitHub ; ne pas créer un workflow concurrent sans identifier le mode actuel.
4. Reprendre la qualification des prospects nationaux uniquement à partir de pages officielles et avec date/source pour chaque coordonnée.

Aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée, aucun engagement juridique pris.
