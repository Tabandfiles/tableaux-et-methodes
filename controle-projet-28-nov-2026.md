# Contrôle du projet — 28 novembre 2026

## Dépôt et site

- Dépôt contrôlé : https://github.com/Tabandfiles/tableaux-et-methodes
- Branche contrôlée : `main`
- Dernier commit observé avant intervention : `9578d10c53b05bc180af6980a6c5851aa3cd391d` (27/11/2026).
- Site contrôlé : https://tabandfiles.github.io/tableaux-et-methodes/
- Catalogue PDF antérieur : `catalogue.pdf`, daté du 25/11/2026.
- Aperçu PDF : `exemples/suivi-demandes-apercu.pdf`, daté du 23/11/2026.

La page d'accueil, le catalogue PDF antérieur et l'aperçu PDF étaient accessibles au moment du contrôle. La page d'accueil précise que les modèles automatisés de stock, d'interventions et de maintenance ne sont pas disponibles à la livraison.

## Contrôle structurel de la prospection

Lecture du CSV réellement présent sur `main` avec un parseur respectant les champs entre guillemets :

- 43 entreprises distinctes et 17 colonnes.
- 43 lignes de données avec une URL source renseignée.
- 30 e-mails professionnels publics.
- 41 entreprises avec un téléphone public.
- 18 territoires : 13 régions métropolitaines et 5 DROM.
- Aucune ligne de largeur différente de l'en-tête.
- Aucun doublon sur le nom d'entreprise.
- Aucun besoin marqué comme confirmé.
- Aucun contact marqué comme effectué.

Cette vérification est structurelle ; elle ne revalide pas individuellement les 43 coordonnées au 28/11.

## Corrections de clarté apportées

Le site présentait le Tableau simple avec les « filtres » comme fonctionnalité générique alors que les essais interactifs au clic dans Calc restent incomplets. La formulation a été rendue conditionnelle : filtres, listes déroulantes et autres fonctions interactives ne sont inclus que si leur fonctionnement est validé dans le logiciel et la version retenus.

La mention de correction incluse a été remplacée par une formulation indiquant que le périmètre de correction éventuel est défini avant réalisation. Le prix de lancement affiché de 15 € est présenté comme un repère pour un besoin simple ; le prix final et le contenu doivent être confirmés par écrit.

Une nouvelle page `catalogue.html` a été créée comme référence actualisée au 28/11/2026. Le PDF du 25/11 reste accessible comme version antérieure, sans être présenté comme la version la plus récente.

## Segmentation nationale créée

Le document `segmentation-prospection-nationale-28-nov-2026.md` répartit les activités publiées en catégories qui se chevauchent : plomberie/chauffage/climatisation/ventilation (31), maintenance industrielle/technique (19), sport/loisirs explicitement mentionnés (3), collectivités/établissements explicitement mentionnés (3), bâtiment/travaux/rénovation (14). Le premier comptage « équipements sportifs/loisirs/collectivités » (11) a été resserré après contrôle des libellés : le mot générique « équipement » pouvait classer à tort des activités techniques comme sportives.

Ces nombres sont des étiquettes de recherche tirées des descriptions officielles, pas des besoins, intentions d'achat ou scores de qualification.

## Limites toujours présentes

- Les interactions au clic dans Calc (filtres, listes déroulantes, saisies interdites, tri et copier-coller) ne sont pas validées.
- Aucun test utilisateur extérieur documenté.
- Excel non testé ; impression physique non testée.
- Aucun classeur ODS n'est publié en téléchargement public.
- Mentions légales et politique de confidentialité non publiées : les informations exactes de l'exploitant et les vérifications nécessaires manquent.
- Les coordonnées des prospects ne sont pas toutes revalidées individuellement le 28/11.

## Garde-fous

Aucun e-mail commercial envoyé, aucun appel effectué, aucun formulaire soumis, aucune dépense engagée et aucun engagement juridique pris. Aucun besoin de prospect n'est présenté comme confirmé.


## Vérification de publication

Le workflow GitHub Pages n°215 (run ID `46175294982`) a terminé avec la conclusion `success`. Après déploiement, la page d'accueil, `catalogue.html` et le sitemap ont été relus sur le domaine public. Le nouveau catalogue HTML répond et affiche la date du 28/11/2026 ; le sitemap contient deux URL (accueil et catalogue HTML). Le PDF du 25/11 est conservé comme version antérieure.
