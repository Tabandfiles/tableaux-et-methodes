# Recette interactive du Tableau simple v1.1.1 — 2 décembre 2026

**Environnement :** LibreOffice Calc 25.2.3.2, interface graphique exécutée sur écran virtuel Xvfb.  
**Fichiers testés :** copies temporaires de la démonstration et de la version vierge extraites du pack local du 1er décembre 2026. Les fichiers sources n'ont pas été enregistrés après les essais.

## Résultats

| Essai | Démonstration | Vierge | Résultat |
|---|---|---|---|
| Ouverture de la liste Priorité avec Alt+Bas | Oui | Oui | Réussi |
| Choix d'une valeur valide dans Priorité | Oui | Oui | Réussi ; valeurs de test restaurées/annulées |
| Ouverture et sélection dans la liste Statut | Oui | — | Réussi |
| Saisie du statut « Statut impossible » | Oui | Oui | Alerte STOP affichée ; valeur refusée |
| Valeur après refus | En cours conservé | Cellule vide conservée | Réussi |
| Filtre de Priorité sur « Urgente » | Oui | — | Une seule demande visible : DEM-004 ; les autres lignes sont masquées ; filtre ensuite effacé |
| Copier-coller F5 vers K5, hors plage de validation | Oui | — | Valeur et validation Priorité copiées ; Annuler restaure K5 vide et sans validation |

### Observations

- La liste Priorité affiche Basse, Normale, Haute et Urgente.
- La saisie invalide dans Statut affiche le message « Choisir un statut dans la liste. » avec style STOP.
- Après fermeture de l'alerte, la cellule conserve sa valeur antérieure (En cours dans la démonstration ; vide dans le modèle vierge).
- Le filtre interactif de la colonne Priorité réduit l'affichage à DEM-004 lorsque seule la valeur Urgente est sélectionnée.
- Le copier-coller d'une cellule validée vers K5 copie également la validation ; l'action a été annulée immédiatement.

## Essais restant à réaliser

- Tri ascendant et descendant.
- Filtres par statut, date et responsable.
- Collage de plages multi-cellules et collage spécial.
- Saisie de dates, références en double et dernière ligne de saisie.
- Impression sur imprimante physique.
- Compatibilité Microsoft Excel.
- Test par un utilisateur extérieur.

Cette recette est une vérification technique assistée dans une interface graphique, pas un test utilisateur indépendant. Elle ne suffit pas à déclarer le produit prêt à la vente.
