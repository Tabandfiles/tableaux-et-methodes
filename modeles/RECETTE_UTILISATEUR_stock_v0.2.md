# Recette utilisateur — suivi de stock ODS v0.2

**Statut : plan de test à exécuter.** Ce document ne constitue pas un résultat de recette. Les contrôles ci-dessous doivent être réalisés sur une copie du classeur, jamais sur le fichier maître.

## Environnement à consigner

- Date et heure :
- Version de LibreOffice Calc :
- Système :
- Nom de la copie testée :
- Opérateur :
- Résultat global : non exécuté

## Préparation

1. Dupliquer le fichier ODS v0.2.
2. Conserver une copie vierge de référence.
3. Vérifier que les trois feuilles attendues sont présentes : Articles, Mouvements et Lisez-moi.
4. Utiliser uniquement des données fictives.
5. Pour chaque test, noter le résultat observé et joindre une capture si nécessaire.

## Cas de test

| ID | Manipulation | Résultat attendu | Résultat observé | Statut |
|---|---|---|---|---|
| T01 | Ouvrir la copie ODS | Ouverture sans message de réparation | À renseigner | Non exécuté |
| T02 | Ajouter une référence article unique | Saisie acceptée | À renseigner | Non exécuté |
| T03 | Saisir une référence article déjà utilisée | Doublon détecté ou saisie bloquée selon la règle documentée | À renseigner | Non exécuté |
| T04 | Saisir une sortie inférieure ou égale au stock disponible | Stock recalculé correctement | À renseigner | Non exécuté |
| T05 | Saisir une sortie supérieure au stock disponible | Stock négatif signalé clairement | À renseigner | Non exécuté |
| T06 | Saisir un type de mouvement autre que Entrée/Sortie | Saisie refusée ou erreur explicite | À renseigner | Non exécuté |
| T07 | Saisir une quantité nulle, négative ou décimale | Validation conforme à la règle prévue | À renseigner | Non exécuté |
| T08 | Saisir une référence de mouvement inexistante | Erreur explicite, aucun mouvement silencieusement ignoré | À renseigner | Non exécuté |
| T09 | Trier la feuille Articles par référence puis par désignation | Chaque ligne reste cohérente, formules et alertes suivent les articles | À renseigner | Non exécuté |
| T10 | Filtrer les articles à commander | Filtrage correct, aucune donnée perdue | À renseigner | Non exécuté |
| T11 | Coller un bloc de plusieurs lignes dans les colonnes de saisie | Validations et formules restent cohérentes ; aucune écrasement involontaire | À renseigner | Non exécuté |
| T12 | Copier-coller une cellule contenant une formule | Formule et références restent correctes | À renseigner | Non exécuté |
| T13 | Enregistrer, fermer puis rouvrir le fichier | Données, formules, validations et mises en forme conservées | À renseigner | Non exécuté |
| T14 | Exporter une copie en XLSX puis la rouvrir | Pas de perte bloquante ; noter toute différence de validation ou de mise en forme | À renseigner | Non exécuté |
| T15 | Vérifier les feuilles avec un jeu de données élargi | Pas de décalage entre les plages préparées et les lignes réellement utilisées | À renseigner | Non exécuté |

## Critères de sortie

La recette ne peut être déclarée réussie que si :

- tous les cas bloquants T01 à T14 ont un résultat observé ;
- aucune formule ne produit un résultat incohérent ;
- les tris et filtres ne désolidarisent jamais les données ;
- les collages ne neutralisent pas silencieusement les validations ;
- la sauvegarde et la réouverture conservent les fonctions attendues ;
- les limites connues sont documentées ;
- un second utilisateur a réalisé un test indépendant.

## Décision

- [ ] Recette refusée — anomalies bloquantes
- [ ] Recette partielle — corrections nécessaires
- [ ] Recette acceptée pour LibreOffice Calc uniquement
- [ ] Compatibilité XLSX vérifiée séparément

**Ne pas publier ni vendre le classeur sur la seule base de ce plan.** Toute affirmation de compatibilité doit être appuyée par les tests correspondants.
