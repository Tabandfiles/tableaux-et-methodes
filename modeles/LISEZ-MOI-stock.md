# Démarrage — suivi de stock (CSV pour LibreOffice Calc)

**Statut :** support de démarrage, pas un modèle automatisé validé ni une offre disponible à la livraison.

## Importation
1. Ouvrir le CSV dans LibreOffice Calc.
2. Choisir le séparateur **point-virgule** et l'encodage UTF-8.
3. Vérifier que les colonnes sont séparées correctement.
4. Remplacer les trois lignes explicitement fictives par vos références.

## Colonnes et calculs à construire dans Calc
- **Référence** : identifiant unique de l'article.
- **Stock initial** : quantité de départ.
- **Entrées / Sorties** : mouvements cumulés.
- **Stock théorique** : formule à créer, par exemple `=E2+F2-G2`.
- **Seuil d'alerte** : quantité minimale définie par l'utilisateur.
- **Alerte** : règle à créer après validation de la logique métier.
- **Emplacement, Fournisseur, Dernière mise à jour, Commentaire** : informations facultatives.

## Contrôles avant usage
- Éviter de saisir un mouvement deux fois.
- Vérifier les unités et les références en double.
- Définir le traitement des retours, corrections d'inventaire et stocks négatifs.
- Tester entrées, sorties et seuil atteint.
- Conserver une sauvegarde.

Ce CSV ne contient aucune formule préinstallée, validation de données, filtre garanti ni alerte automatique. Ces fonctions doivent être construites et testées dans le classeur final. Ce support n'est pas un produit commercial prêt à livrer.
