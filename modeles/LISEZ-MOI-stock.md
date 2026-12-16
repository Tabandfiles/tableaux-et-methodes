# Suivi de stock — modèle de démonstration v0.1

**Statut au 16/12/2026 :** un classeur ODS de démonstration a été généré avec trois onglets (Articles, Mouvements, Lisez-moi), puis ouvert et reconverti avec LibreOffice en mode sans interface pour vérifier les calculs et la conservation des validations. Il ne constitue pas encore un produit commercial certifié.

## Structure
- **Articles** : une ligne par référence, stock initial, cumuls calculés, stock théorique, seuil et alerte.
- **Mouvements** : journal daté avec référence, type Entrée/Sortie, quantité positive, motif, auteur et commentaire.
- **Lisez-moi** : mode d'emploi, limites et scénarios.
- Capacité préparée : 500 lignes d'articles et 1 000 lignes de mouvements.

## Contrôles automatisés réellement effectués
Le fichier ODS a été ouvert puis converti par LibreOffice Calc en XLSX pour relire les valeurs calculées :
- ART-001 : 12 initiaux + 5 entrées - 9 sorties = **8**, alerte **OK** (seuil 5).
- ART-002 : 8 initiaux + 0 entrée - 6 sorties = **2**, alerte **À COMMANDER** (seuil 3).
- ART-003 : 3 initiaux + 0 entrée - 0 sortie = **3**, alerte **OK** (seuil 2).
- Une ligne article vide reste vide : pas d'alerte parasite.
- Les formules ont été conservées après conversion.
- Les validations de données ont été retrouvées sur Articles (1 règle) et Mouvements (3 règles) ; une règle de mise en forme conditionnelle a été retrouvée sur Articles.

Ces contrôles ne remplacent pas un test manuel dans l'interface graphique ni un test utilisateur indépendant.

## Limites
- Le stock négatif est calculé mais pas bloqué automatiquement.
- Pas de contrôle de doublons sur les références.
- Pas de journal d'audit, de gestion multi-utilisateur ou de valorisation financière.
- Les listes de validation, filtres et règles doivent être vérifiés manuellement après saisie réelle.
- Compatibilité Microsoft Excel non certifiée.
- Les données d'exemple sont fictives.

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
