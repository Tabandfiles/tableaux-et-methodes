# Recette restante — Tableau simple v1.1.1

Mise à jour : 4 décembre 2026  
Périmètre : essais restant à réaliser après la recette graphique du 2 décembre dans LibreOffice Calc 25.2.3.2.

## État de départ vérifié

Sur les copies temporaires des classeurs démonstration et vierge, les essais suivants ont réussi : ouverture des listes Priorité et Statut, sélection de valeurs proposées, refus d'une valeur de statut invalide avec alerte STOP, conservation de la valeur précédente, filtre Priorité = Urgente (DEM-004 seul visible dans la démonstration) et copie d'une validation de F5 vers K5 suivie d'une annulation.

Ces résultats ne valent pas validation complète du produit ni test utilisateur indépendant. Les fichiers sources n'ont pas été modifiés pendant ces essais.

## Protocole restant

| ID | Essai | Procédure | Résultat attendu | Preuve à conserver |
|---|---|---|---|---|
| R01 | Tri priorité croissant | Sur une copie de démonstration, trier toute la plage du tableau par Priorité croissante | Chaque ligne reste cohérente ; aucune cellule n'est désolidarisée de sa demande | Capture avant/après et ordre obtenu |
| R02 | Tri date | Trier toute la plage par date, du plus ancien au plus récent | Dates interprétées comme dates ; lignes complètes conservées | Capture et vérification de 3 références |
| R03 | Filtre statut | Filtrer successivement chaque statut disponible | Seules les lignes correspondantes restent visibles ; retirer le filtre restitue toutes les lignes | Valeurs sélectionnées et nombre de lignes visibles |
| R04 | Filtre responsable | Filtrer sur un responsable présent puis effacer le filtre | Résultats cohérents et retour à toutes les demandes | Capture et comptage |
| R05 | Collage multi-cellules | Copier un bloc de plusieurs lignes/colonnes dans une zone de test hors tableau | Aucun écrasement des données utiles ; comportement des validations documenté | Capture et cellules testées |
| R06 | Collage dans le tableau | Coller un bloc dans plusieurs cellules de saisie d'une copie | Les validations restent présentes ou toute perte est clairement signalée | Vérifier une cellule Priorité et une Statut après collage |
| R07 | Date invalide | Saisir du texte non-date dans une cellule Date | Refus ou comportement explicitement documenté ; aucune date trompeuse | Message affiché et valeur finale |
| R08 | Date vide | Laisser la date vide puis filtrer/trier | Pas d'erreur de calcul ni de classement incohérent | Capture et observation |
| R09 | Référence en double | Saisir deux fois la même référence | Si aucune règle anti-doublon n'existe, le noter comme limite ; ne pas prétendre qu'un contrôle existe | Résultat exact, sans supposer un blocage |
| R10 | Dernière ligne | Saisir une demande à la ligne 54 dans la version vierge | Saisie accessible et imprimable dans la zone prévue | Capture de la ligne 54 et export PDF |
| R11 | Test extérieur | Faire exécuter le guide par une personne n'ayant pas conçu le fichier | Les tâches sont comprises sans explication orale ; relever les hésitations | Date, logiciel/version, anomalies et retour du testeur |
| R12 | Excel | Ouvrir une copie dans une version identifiée d'Excel si disponible | Relever précisément les écarts ; ne pas annoncer une compatibilité générale sur un seul test | Version Excel, captures et écarts |
| R13 | Impression physique | Imprimer une copie en A4 paysage, échelle réelle ou ajustement documenté | Texte lisible, colonnes non coupées, pagination compréhensible | Modèle d'imprimante, réglages et constat |

## Règles de conduite

- Travailler exclusivement sur des copies ; conserver les ODS de référence intacts.
- Ne pas déclarer un essai réussi sans l'avoir exécuté et consigné.
- Distinguer « non testé », « réussi », « échoué » et « non applicable ».
- Ne pas ajouter de garantie anti-doublon, de compatibilité Excel ou d'impression tant qu'elle n'a pas été vérifiée.
- Si une anomalie est trouvée, la reproduire sur une copie minimale avant correction.
- Après correction, rejouer l'essai concerné et les essais de non-régression : ouverture, listes, refus des valeurs invalides, filtre et sauvegarde/réouverture.

## Critère de sortie

Le Tableau simple ne pourra être présenté comme prêt à livrer qu'après consignation des essais pertinents, résolution des défauts bloquants, contrôle du fichier final sauvegardé/réouvert et clarification explicite des limites restantes. Le test extérieur est requis pour parler de validation par un utilisateur indépendant.

## Fiche de résultat à remplir

Pour chaque ID : date/heure, fichier et copie utilisés, logiciel/version, étapes exactes, résultat observé, statut (réussi/échoué/non testé/non applicable), capture ou preuve, anomalie, correction et re-test.
