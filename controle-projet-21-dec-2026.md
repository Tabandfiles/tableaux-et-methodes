# Contrôle Tableaux & Méthodes — 21 décembre 2026

## Dépôt GitHub

- Dépôt : [Tabandfiles/tableaux-et-methodes](https://github.com/Tabandfiles/tableaux-et-methodes), branche `main`.
- Dernier commit observé avant cette session : `6f129a2e8dbe0ce67c0cf0fb2fb517c56abf7e0b` (rapport du 20 décembre).
- Le catalogue du dépôt est daté du 20/12/2026 ; aucun changement de prix ou de disponibilité n'a été nécessaire aujourd'hui.
- Aucun workflow GitHub Actions associé à ce commit avec événement `push` n'a été retourné. Cela ne permet pas de conclure que Pages est désactivé : la publication peut être configurée depuis une branche.

## Site public

Consultation indépendante effectuée le 21/12/2026 :
- [Accueil public](https://tabandfiles.github.io/tableaux-et-methodes/) accessible.
- [Catalogue public](https://tabandfiles.github.io/tableaux-et-methodes/catalogue.html) accessible et daté du 20/12/2026.
- Le contenu public décrit toujours correctement les offres : Tableau simple en cadrage/validation, suivi de stock et autres modèles en préparation, aucun ODS annoncé comme téléchargeable.
- Le catalogue public est cohérent avec le fichier `catalogue.html` de la branche `main` consulté aujourd'hui.

## Classeur local de stock v0.2

Le fichier `/mnt/data/Tableaux_Methodes_Suivi_Stock_v0.2.ods` existe dans l'espace de travail. Une conversion ODS → XLSX avec LibreOffice a réussi. Inspection : 3 feuilles (Articles, Mouvements, Lisez-moi), 500 lignes Articles préparées, 1 000 lignes Mouvements préparées, 2 validations et 2 règles conditionnelles dans Articles, 3 validations dans Mouvements. Les formules de cumul, stock calculé, alerte et doublon sont présentes.

### Tests sur copies temporaires

- Jeu nominal recalculé : ART-001 = 8 / OK ; ART-002 = 2 / À COMMANDER ; ART-003 = 3 / OK.
- Stock négatif : ajout d'une sortie de 20 unités sur ART-001 dans une ligne de mouvement libre ; recalcul = -12 / STOCK NÉGATIF.
- Doublon : duplication de la référence ART-001 sur une seconde ligne Article ; les deux lignes signalent DOUBLON.

Le fichier ODS source n'a pas été modifié par ces tests. Ce sont des contrôles automatisés sur copies converties/recalculées, pas des essais interactifs dans l'interface graphique. Les validations de saisie peuvent être contournées par certains collages/imports ; les formules de détection sont des garde-fous et ne constituent pas un contrôle d'accès ou une garantie d'intégrité.

## Prospection nationale

Le CSV existant a été relu. Il contient des coordonnées professionnelles historiques sourcées, mais celles-ci ne sont pas individuellement revalidées dans ce contrôle. Aucun prospect n'a été ajouté. Aucun besoin de tableur n'est confirmé par la seule activité publiée ; aucun contact n'a été effectué.

## Prochaine priorité

1. Effectuer les essais interactifs dans l'interface Calc : saisie, validations, tri, filtres et collages.
2. Sauvegarder, fermer et rouvrir le fichier sur un poste indépendant.
3. Corriger tout défaut observé avant de publier un exemple téléchargeable.
4. Continuer la qualification nationale seulement avec pages officielles, URL et date de vérification.

Aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée et aucun engagement juridique pris.
