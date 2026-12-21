## Contrôle du 20 décembre 2026 — classeur local v0.2

Le fichier `/mnt/data/Tableaux_Methodes_Suivi_Stock_v0.2.ods` existe dans l'espace de travail. Sa conversion ODS → XLSX par LibreOffice a réussi. Inspection du fichier converti :
- 3 feuilles : Articles, Mouvements, Lisez-moi ;
- Articles : en-tête + 500 lignes préparées, 13 colonnes, 2 validations et 2 règles conditionnelles ;
- Mouvements : en-tête + 1 000 lignes préparées, 7 colonnes et 3 validations ;
- formules de cumul des mouvements et de stock théorique présentes dans les lignes préparées.

Les tests normaux, négatifs et doublons précédemment documentés ont été exécutés le 19/12 sur des copies temporaires. Le contrôle du 20/12 est structurel et ne constitue pas une nouvelle recette fonctionnelle. Les manipulations au clic, le tri, les filtres, les collages, la sauvegarde/réouverture et le test indépendant restent à effectuer. Excel n'est pas certifié. Le binaire demeure local, non publié dans le dépôt et non téléchargeable publiquement.

Le catalogue a été mis à jour au 20/12/2026 : le suivi de stock est toujours indisponible à la commande et à la livraison, mais son état local v0.2 et ses contrôles automatisés sont décrits sans les présenter comme une validation finale.

# Suivi de stock — modèle de démonstration v0.1

**Statut au 17/12/2026 :** classeur ODS local de démonstration contrôlé par ouverture et conversion/recalcul avec LibreOffice. Il comporte trois onglets (Articles, Mouvements, Lisez-moi). Il ne constitue pas encore un produit commercial certifié.

## Structure
- **Articles** : une ligne par référence, stock initial, cumuls calculés, stock théorique, seuil et alerte.
- **Mouvements** : journal daté avec référence, type Entrée/Sortie, quantité positive, motif, auteur et commentaire.
- **Lisez-moi** : mode d'emploi, limites et scénarios.
- Capacité préparée : 500 lignes d'articles et 1 000 lignes de mouvements.

## Contrôle automatisé effectué le 17/12/2026
Le fichier ODS a été ouvert et converti par LibreOffice en XLSX ; les valeurs recalculées ont ensuite été relues :
- ART-001 : 12 initiaux + 5 entrées - 9 sorties = **8**, alerte **OK** (seuil 5).
- ART-002 : 8 initiaux + 0 entrée - 6 sorties = **2**, alerte **À COMMANDER** (seuil 3).
- ART-003 : 3 initiaux + 0 entrée - 0 sortie = **3**, alerte **OK** (seuil 2).
- Une ligne article vide conserve ses cellules calculées vides.
- Les formules sont présentes et les valeurs calculées sont lisibles après recalcul.
- Les validations de données sont retrouvées : 1 règle dans Articles et 3 dans Mouvements.
- Une règle de mise en forme conditionnelle est retrouvée dans Articles.
- Les trois onglets et les plages préparées (500 lignes Articles, 1 000 lignes Mouvements) sont présents.

Ce contrôle automatise une ouverture, conversion et recalcul ; il ne remplace pas un test manuel dans l'interface graphique ni un test utilisateur indépendant.

## Limites
- Le stock négatif est calculé mais pas bloqué automatiquement.
- Pas de contrôle de doublons sur les références.
- Pas de journal d'audit, de gestion multi-utilisateur ou de valorisation financière.
- Les listes de validation, filtres et règles doivent être vérifiés manuellement après saisie réelle.
- Compatibilité Microsoft Excel non certifiée.
- Les données d'exemple sont fictives.
- Le classeur ODS est un fichier de démonstration local ; il n'est pas publié dans le dépôt ni téléchargeable depuis le site public.

## Recette manuelle restante
1. Ouvrir le fichier ODS dans l'interface graphique de Calc.
2. Ajouter un article puis un mouvement Entrée et vérifier le cumul.
3. Ajouter un mouvement Sortie et vérifier le stock et l'alerte.
4. Essayer une quantité nulle, négative et une référence absente.
5. Essayer une sortie supérieure au stock et vérifier que le stock négatif est signalé.
6. Modifier le seuil et vérifier l'alerte.
7. Filtrer les alertes, enregistrer, fermer et rouvrir le fichier.
8. Faire tester le classeur sur un poste indépendant.

**Règle de publication :** ne pas présenter ce modèle comme prêt à livrer avant réussite de la recette manuelle et d'un test indépendant.


## Contrôle complémentaire — 19 décembre 2026 : version locale v0.2

Une copie de travail du classeur v0.1 a été améliorée localement puis convertie par LibreOffice en ODS v0.2. Le fichier livré dans la conversation est `Tableaux_Methodes_Suivi_Stock_v0.2.ods` ; il n'est pas publié dans le dépôt et ne remplace pas le fichier de référence sans recette manuelle.

### Corrections apportées dans la copie v0.2
- L'alerte distingue désormais un stock inférieur à zéro (`STOCK NÉGATIF`) d'un stock positif ou nul sous le seuil (`À COMMANDER`).
- Une colonne `Contrôle référence` signale `DOUBLON` sur toutes les lignes partageant la même référence.
- Une validation personnalisée demande une référence unique ; la colonne de contrôle reste un filet de détection si des données sont collées ou importées.
- Les validations de saisie existantes ont été configurées avec un message d'erreur de type arrêt.
- Une mise en forme conditionnelle supplémentaire met en évidence les doublons.

### Scénarios recalculés le 19/12/2026 avec LibreOffice
- Jeu normal : ART-001 = 8 / OK ; ART-002 = 2 / À COMMANDER ; ART-003 = 3 / OK.
- Copie de diagnostic avec sortie excessive sur ART-001 : stock calculé = -3 et alerte `STOCK NÉGATIF`.
- Copie de diagnostic avec ART-001 dupliqué : les deux lignes portent `DOUBLON`.
- Après conversion ODS → XLSX : 3 feuilles ; 2 validations dans Articles ; 3 dans Mouvements ; 2 règles conditionnelles dans Articles ; formules jusqu'aux lignes de capacité.

Ces scénarios ont été exécutés sur des copies temporaires, pas sur le fichier ODS de démonstration original. Les clics réels dans l'interface Calc, le tri/filtrage manuel, le copier-coller utilisateur, la sauvegarde/réouverture par un testeur indépendant et Excel restent à tester. Le modèle reste non commercialisable.


## Contrôle complémentaire — 21 décembre 2026

Le fichier ODS local `Tableaux_Methodes_Suivi_Stock_v0.2.ods` a été converti en XLSX par LibreOffice, puis inspecté avec lecture des formules et des valeurs recalculées.

### Structure observée
- Feuilles : Articles, Mouvements, Lisez-moi.
- Articles : 501 lignes (en-tête + 500 lignes préparées), 13 colonnes, 2 validations et 2 règles conditionnelles.
- Mouvements : 1 001 lignes (en-tête + 1 000 lignes préparées), 7 colonnes et 3 validations.
- Les formules de cumul Entrées/Sorties, stock calculé, alerte et contrôle de doublon sont présentes.

### Scénarios recalculés dans des copies temporaires
- Jeu nominal : ART-001 = 8 / OK ; ART-002 = 2 / À COMMANDER ; ART-003 = 3 / OK.
- Stock négatif : ajout temporaire d'une sortie de 20 unités pour ART-001 dans la première ligne de mouvement libre ; résultat recalculé = -12 / STOCK NÉGATIF.
- Doublon : duplication temporaire de la référence ART-001 sur une deuxième ligne Article ; les deux lignes retournent DOUBLON.

Ces scénarios ont été exécutés sur des copies de travail converties/recalculées avec LibreOffice. Le fichier ODS source n'a pas été modifié par les tests. Cette vérification automatisée ne prouve pas que la saisie manuelle est bloquée dans toutes les situations : les validations peuvent être contournées par certains collages/imports. La colonne de contrôle signale les anomalies, elle ne remplace pas un contrôle opérationnel.

### Toujours non validé
- Manipulations au clic dans l'interface graphique de Calc par un utilisateur.
- Tri, filtres, collages de plages et comportement après suppression/modification de lignes.
- Sauvegarde puis fermeture/réouverture manuelle par un testeur.
- Test indépendant sur un autre poste et compatibilité Microsoft Excel.
- Le classeur reste un prototype local, non publié dans le dépôt et non disponible à la commande ou à la livraison.
