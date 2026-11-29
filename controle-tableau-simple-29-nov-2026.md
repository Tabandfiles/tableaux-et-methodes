# Contrôle technique du Tableau simple v1.1 — 29 novembre 2026

## Environnement

LibreOffice Calc 25.2.3.2. Les deux ODS du pack du 25/11/2026 ont été ouverts, sauvegardés sur des copies temporaires et rouverts via UNO. Les exports PDF ont été réexportés depuis Calc.

## Résultats

| Vérification | Démonstration | Vierge |
|---|---:|---:|
| Feuilles | 3 | 3 |
| Lignes prévues | 50 | 50 |
| Demandes fictives | 6 | 0 |
| Cellules de validation inspectées | 100 | 100 |
| Validations de type liste correctes | 100 | 100 |
| Messages d'erreur activés | 100/100 | 100/100 |
| Validations conservées après sauvegarde/réouverture | 100 | 100 |
| Définitions de validation | 2 | 2 |
| Plage de filtre déclarée | 1 | 1 |
| Formules | 0 | 0 |
| PDF | 2 pages | 3 pages |

Les validations portent sur `Suivi.F5:F54` (liste `Priorites`) et `Suivi.H5:H54` (liste `Statuts`). La plage de filtre déclarée est `Suivi.A4:I54` avec `display-filter-buttons=true`. La démonstration imprime `Suivi.A1:I12`, la version vierge `Suivi.A1:I54`.

## Limites

Aucun essai à la souris n'a été effectué : sélection des listes, refus d'une valeur hors liste, filtres, tri et copier-coller restent à tester manuellement. Aucun test utilisateur extérieur, Excel ou impression physique n'a été réalisé. Le produit reste un prototype et n'est pas déclaré prêt à la livraison.
