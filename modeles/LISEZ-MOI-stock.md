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
