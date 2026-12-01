# Contrôle du projet — 1er décembre 2026

## État initial vérifié

- Dépôt public : [Tabandfiles/tableaux-et-methodes](https://github.com/Tabandfiles/tableaux-et-methodes), branche `main`.
- Dernier commit avant cette session : `30c943cf0fff2609d1d547d65ce44539f6b2dc8d`, daté du 29/11/2026.
- Le site public, le catalogue HTML, le sitemap et l'aperçu PDF ont été récupérés le 01/12/2026.
- Le sitemap listait les deux pages HTML mais pas l'aperçu PDF pourtant accessible publiquement.

## Améliorations du site

- La méthode de la page d'accueil précise désormais que le fichier est livré après réalisation et contrôle dans le logiciel convenu.
- Les corrections incluses sont distinguées des évolutions distinctes, qui nécessitent une proposition séparée.
- Le catalogue HTML est daté du 01/12/2026 ; les offres et les prix affichés n'ont pas été modifiés.
- Le sitemap comprend maintenant la page d'accueil, le catalogue HTML et l'aperçu PDF du suivi des demandes. Les dates de dernière modification correspondent aux fichiers réellement publiés.

Le site conserve la distinction entre cadrage, prototypes en préparation et études préalables. Aucun ODS n'est rendu téléchargeable publiquement.

## Tableau simple v1.1.1

Une copie locale de la version vierge a reçu un correctif de mise en page : hauteur des 50 lignes de saisie ramenée à environ 6,5 mm pour éviter une réduction excessive à l'impression. Les 100 validations de type liste, leurs alertes STOP, la zone A1:I54 et les trois feuilles sont conservées. Les exports PDF ont été générés depuis LibreOffice : 2 pages pour la démonstration, 3 pages pour la version vierge (1 guide + 2 pages de tableau). Les pages de tableau de la version vierge ont été inspectées visuellement et occupent maintenant la largeur utile de la page paysage.

Pack local créé : `Tableaux_Methodes_Tableau_Simple_v1_1_1_01-12-2026.zip`. Il n'est pas publié dans le dépôt public.

Les manipulations au clic, le refus effectif des valeurs hors liste, les filtres/tri interactifs, le copier-coller manuel, le test utilisateur extérieur, Excel et l'impression physique restent non validés. Le prototype n'est pas déclaré prêt à la livraison.

Voir le [contrôle technique du 1er décembre](controle-tableau-simple-01-dec-2026.md).

## Prospection nationale

Le CSV contient maintenant **46 entreprises distinctes** dans 18 territoires (13 régions métropolitaines et 5 DROM), 17 colonnes, 33 e-mails professionnels publics et 44 entreprises avec téléphone public. Chaque ligne comporte une URL source ; aucun doublon ni ligne mal formée n'a été détecté. Toutes les lignes portent `Besoin confirmé ? = Non - inconnu` et `Contact effectué ? = Non`.

Une nouvelle entreprise a été ajoutée après vérification de ses pages officielles :

- **FBE ANTILLES HYDRO SUD**, Ducos (Martinique) : `fbepiscine972@gmail.com`, `05 96 42 32 88`. Le site décrit construction, rénovation, dépannage et entretien de piscines, ainsi que la vente d'équipements ; il mentionne une clientèle de particuliers et professionnels. [Accueil officiel](https://www.fbe-antilles.fr/) · [Page Contact](https://www.fbe-antilles.fr/contact).
- Les activités publiées ne prouvent aucun besoin de tableur ; aucun contact n'a été effectué.

La segmentation nationale a été recalculée et datée du 01/12/2026. Ses catégories se chevauchent et décrivent uniquement des activités publiées, pas des besoins.

## Contrôles structurels du CSV

- 46 lignes d'entreprise et 17 colonnes.
- 46 noms distincts.
- 18 territoires : 13 régions métropolitaines et 5 DROM.
- 33 e-mails publics et 44 téléphones publics.
- 46 lignes avec URL source renseignée.
- Aucun doublon, aucune ligne mal formée.
- Aucun besoin confirmé ; aucun contact effectué.

## Garde-fous

Aucun e-mail commercial envoyé, aucun appel passé, aucun formulaire soumis, aucune dépense engagée et aucun engagement juridique pris. Les coordonnées doivent être revalidées et le rôle du destinataire qualifié avant toute démarche ultérieure.
