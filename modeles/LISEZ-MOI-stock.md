# Démarrage — suivi de stock (CSV pour LibreOffice Calc)

**Statut :** modèle de démonstration avec formules de base dans les trois lignes fictives. Ce n'est pas encore un suivi de mouvements historisé, ni un produit commercial certifié.

## Importation
1. Ouvrir le CSV dans LibreOffice Calc.
2. Choisir le séparateur **point-virgule** et l'encodage UTF-8.
3. Vérifier que les colonnes sont séparées correctement et que les formules sont interprétées comme des formules.
4. Remplacer les trois lignes explicitement fictives par vos références.

## Calculs présents
- **Stock théorique** : calcul par ligne Stock initial + Entrées - Sorties.
- **Alerte** : affiche « A COMMANDER » lorsque le stock théorique est inférieur ou égal au seuil, sinon « OK ».

Les formules sont présentes sur les trois lignes d'exemple. Après ajout d'une ligne, recopier les formules des colonnes H et J puis vérifier les références de cellules.

## Limites fonctionnelles
- Les entrées et sorties sont des cumuls saisis directement sur la fiche article : aucun journal horodaté des mouvements n'est inclus.
- Pas de contrôle automatique des références en double, des unités, des valeurs négatives ou des saisies incohérentes.
- Pas de listes déroulantes, de mise en forme conditionnelle ni de tableau de bord.
- Les formules et l'import CSV doivent être vérifiés dans la version de Calc réellement utilisée avant diffusion.

## Scénarios de recette à effectuer
1. Stock initial 12, entrées 0, sorties 0 : stock attendu 12, alerte OK si seuil 5.
2. Ajouter 2 entrées et 9 sorties : stock attendu 5, alerte A COMMANDER si seuil 5.
3. Saisir une sortie supérieure au stock : observer le stock négatif et décider de la règle métier (aucun blocage automatique n'est installé).
4. Modifier le seuil : vérifier que l'alerte se recalcule.
5. Enregistrer en ODS, fermer et rouvrir : vérifier que les formules sont conservées.

**Avertissement :** ces scénarios sont des cas de test proposés, pas des essais déjà exécutés. Ce support n'est pas un produit commercial prêt à livrer.
