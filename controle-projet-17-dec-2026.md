# Contrôle du projet — 17 décembre 2026

## Dépôt GitHub
- Dépôt : https://github.com/Tabandfiles/tableaux-et-methodes
- Commit de tête lu au début du contrôle : `e72846c5926112b507126d71523b4f190fb29837`.
- Le README et le guide du modèle stock ont été actualisés dans cette session pour consigner les vérifications du 17/12/2026.

## Site public
Les deux URL publiques ont été récupérées :
- Accueil : https://tabandfiles.github.io/tableaux-et-methodes/
- Catalogue : https://tabandfiles.github.io/tableaux-et-methodes/catalogue.html

Le catalogue public affiche la date du 16/12/2026, comme le fichier `catalogue.html` de la branche `main`. Les offres et leurs états sont cohérents : le suivi de stock est indiqué comme prototype en préparation, non disponible à la commande ni à la livraison. Aucun ODS n'est téléchargeable depuis le site. L'accueil indique également que les modèles automatisés de stock, interventions et maintenance restent en préparation.

Le chemin `.github/workflows/pages.yml` retourne NOT_FOUND. Cela ne permet pas de conclure que Pages est désactivé : une publication depuis une branche configurée dans les paramètres reste possible. Aucun changement de configuration n'a été effectué.

## Classeur ODS local
Fichier contrôlé : `/mnt/data/Tableaux_Methodes_Suivi_Stock_v0.1.ods`.

Le fichier a été ouvert et converti avec LibreOffice en XLSX. L'inspection du classeur converti confirme :
- Onglets : Articles, Mouvements, Lisez-moi.
- Articles : 501 lignes de feuille (en-tête inclus), 12 colonnes ; 1 validation de données et 1 règle conditionnelle.
- Mouvements : 1 001 lignes de feuille (en-tête inclus), 7 colonnes ; 3 validations de données.
- Formules de cumuls Entrées/Sorties par référence, stock calculé et alerte.

Valeurs recalculées relues :
- ART-001 : stock 8 ; alerte OK.
- ART-002 : stock 2 ; alerte À COMMANDER.
- ART-003 : stock 3 ; alerte OK.
- Ligne article vide : cellules calculées vides.

Limites non levées :
- Pas de blocage des sorties qui rendent le stock négatif.
- Pas de contrôle de doublons de références.
- Pas de test manuel en interface graphique ni de test indépendant.
- Compatibilité Excel non certifiée.
- Le classeur est une démonstration locale, non publié dans le dépôt et non téléchargeable sur le site.

## Prospection nationale
Le fichier `suivi-prospection.csv` n'a pas été modifié. Les coordonnées existantes ne sont pas individuellement revalidées au 17/12/2026. Aucun besoin commercial n'est confirmé et aucun contact n'a été effectué.

## Prochaines priorités
1. Recette manuelle du classeur ODS dans Calc : validations, filtres, saisies, stock négatif, sauvegarde et réouverture.
2. Faire tester le classeur par une personne indépendante.
3. Décider ensuite si le modèle peut être publié comme exemple téléchargeable, avec ses limites clairement affichées.
4. Continuer la qualification nationale des pistes avec coordonnées et sources officielles datées.

Aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée et aucun engagement juridique pris.
