# Contrôle technique du Tableau simple v1.1.1 — 1er décembre 2026

## Environnement et périmètre

LibreOffice Calc 25.2.3.2. Le pack local du 29/11/2026 a été extrait ; les originaux ont été conservés. Une copie de la version vierge a reçu un correctif de mise en page. La démonstration a été conservée sans modification fonctionnelle.

## Correction d'impression

La version vierge imprimait ses 50 lignes en deux pages de tableau, mais la réduction nécessaire pour tenir en hauteur laissait une grande partie de la largeur A4 paysage inutilisée. La hauteur des 50 lignes de saisie a été ramenée uniformément à environ 6,5 mm (UNO : 651 unités de 1/100 mm après sauvegarde). Les quatre premières lignes, les colonnes, les données, les listes et les validations n'ont pas été modifiées.

## Résultats

| Vérification | Démonstration | Vierge corrigée |
|---|---:|---:|
| Feuilles | 3 | 3 |
| Lignes de saisie prévues | 50 | 50 |
| Cellules de validation inspectées | 100 | 100 |
| Validations de type liste correctes | 100 | 100 |
| Alertes d'erreur activées / style STOP | 100/100 | 100/100 |
| Plage d'impression Suivi | A1:I12 | A1:I54 |
| Export PDF | 2 pages | 3 pages |

Les validations portent sur `Suivi.F5:F54` (liste `Priorites`) et `Suivi.H5:H54` (liste `Statuts`). Les valeurs contrôlées dans l'ODS sont :

- Priorités : Basse, Normale, Haute, Urgente.
- Statuts : À traiter, En cours, En attente, Terminé, Annulé.

La version vierge conserve sa zone d'impression A1:I54 et son style de page A4 paysage ; l'export comprend une page Guide puis deux pages de tableau. Les deux pages de tableau ont été inspectées visuellement : colonnes sur la largeur utile du paysage, titres répétés, lignes lisibles, pas de page blanche détectée.

## Non validé

- Manipulation réelle des listes déroulantes à la souris.
- Refus effectif d'une valeur hors liste par saisie utilisateur.
- Filtres et tri interactifs.
- Copier-coller manuel et conservation des validations sur une ligne copiée.
- Test utilisateur extérieur.
- Compatibilité Microsoft Excel.
- Impression sur une imprimante physique.

## Conclusion

La révision v1.1.1 améliore le rendu PDF de la version vierge et les validations structurelles restent présentes. Le produit demeure un prototype : il n'est pas déclaré prêt à la livraison et n'est pas publié en téléchargement public.
