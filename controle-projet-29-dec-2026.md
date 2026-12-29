# Contrôle du projet — 29 décembre 2026

## Dépôt GitHub
- Dépôt : https://github.com/Tabandfiles/tableaux-et-methodes
- Branche par défaut : `main`
- Dépôt public, actif, non archivé ; GitHub Pages activé (`has_pages=true`).
- Dernier commit observé avant ce rapport : `db4c85805cf9e3c7a723bf70f1e6d87fc2dc8e65` (28/12/2026 18:10:55 UTC).
- La connexion GitHub dispose des permissions d'écriture.
- Lecture des endpoints de configuration Pages et des workflows refusée par l'outil pendant ce contrôle : le mécanisme de publication exact n'est pas confirmé.

## Site public
Contrôle indépendant du 29/12/2026 :
- Accueil : https://tabandfiles.github.io/tableaux-et-methodes/
- Catalogue : https://tabandfiles.github.io/tableaux-et-methodes/catalogue.html
- Les deux pages sont accessibles par extraction indépendante.
- Les deux en-têtes HTTP `Last-Modified` observés : 28/12/2026 18:11:49 UTC.
- Le contenu publié correspond au contenu actuel du dépôt lors du contrôle. L'accueil présente les services à distance partout en France ; les prototypes automatisés restent clairement non disponibles à la livraison. Le catalogue est référencé au 27/12/2026.
- L'ouverture via le navigateur web standard a échoué, mais le fetch indépendant a réussi. Ne pas confondre cette limitation de l'outil avec une indisponibilité du site.

## Contrôle du classeur ODS v0.2
Fichier source local : `/mnt/data/Tableaux_Methodes_Suivi_Stock_v0.2.ods`.

Une copie temporaire a été convertie en XLSX avec LibreOffice 25.2.3.2 le 29/12/2026. Inspection du fichier converti :
- 3 feuilles : Articles, Mouvements, Lisez-moi ;
- 2 500 formules dans Articles ;
- 3 validations de données dans Articles ;
- 4 validations de données dans Mouvements ;
- 2 règles de mise en forme conditionnelle dans Articles.

Ce contrôle est structurel et porte sur la conversion. Il ne valide pas la recette interactive, les tris/filtres, les collages multi-cellules, les références inexistantes, les tests de saisie en interface, l'impression physique, Excel en usage réel ou un test indépendant. Le fichier source n'a pas été modifié. Le prototype n'est pas disponible à la commande ni à la livraison.

## Prospection nationale
Aucun prospect ajouté ni requalifié aujourd'hui. Les entrées existantes ne sont pas réputées revalidées. Aucun besoin n'est confirmé et aucun contact n'a été effectué.

## Prochaine priorité
1. Exécuter les essais interactifs restants du stock v0.2 dans Calc (tris, filtres, collages, références inconnues et saisies invalides).
2. Faire tester le classeur par une personne indépendante.
3. Vérifier les exports et la compatibilité dans l'environnement réellement retenu.
4. Après validation seulement, préparer un téléchargement public et mettre à jour le catalogue.
5. Continuer la qualification de prospects dans toutes les régions françaises et les DROM, avec sources officielles datées.

## Garde-fous
Aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée et aucun engagement juridique pris.
