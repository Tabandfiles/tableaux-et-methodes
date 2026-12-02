# Contrôle du projet Tableaux & Méthodes — 2 décembre 2026

## Dépôt et site

- Dépôt public : https://github.com/Tabandfiles/tableaux-et-methodes, branche `main`.
- État vérifié avant les changements : dernier commit connu `5104646ec6d03e0bca057de38e4274747e9e0b6f` du 1er décembre 2026.
- Site, catalogue HTML et aperçu PDF récupérés le 2 décembre ; aucune erreur de chargement lors de la lecture.
- La page d'accueil précisait déjà que le prototype ODS n'était pas disponible, mais cette réserve n'était pas placée au même endroit que le lien d'aperçu PDF. Une note explicite a été ajoutée près du lien : PDF fictif de présentation, ODS non téléchargeable et non livrable avant la fin de la recette interactive.
- Le sitemap met à jour le `lastmod` de la page d'accueil au 2 décembre. Le catalogue HTML n'a pas été redaté car ses tarifs et son périmètre n'ont pas changé depuis le 1er décembre.

## Tableau simple v1.1.1

Recette interactive effectuée dans LibreOffice Calc 25.2.3.2 sur des copies temporaires des deux ODS :
- listes déroulantes Priorité et Statut accessibles ;
- sélection de valeurs valides ;
- saisie invalide refusée par une alerte STOP ;
- valeur antérieure conservée après refus ;
- filtre Priorité « Urgente » fonctionnel : seule la demande DEM-004 reste visible ;
- copier-coller d'une cellule validée vers K5 copie la valeur et la validation ; l'annulation restaure la cellule cible.

Les copies temporaires n'ont pas été enregistrées dans le pack source. Le tri, les autres filtres, les collages multi-cellules, Excel, l'impression physique et le test utilisateur extérieur restent à valider. Le pack v1.1.1 demeure local et non publié.

Rapport détaillé : [contrôle interactif du Tableau simple](controle-tableau-simple-02-dec-2026.md).

## Prospection nationale

La base CSV a été contrôlée après ajout :
- 47 entreprises distinctes ;
- 17 colonnes ;
- 47 URL de source ;
- 34 e-mails professionnels publics ;
- 45 entreprises avec téléphone public ;
- 18 territoires représentés (13 régions métropolitaines et 5 DROM) ;
- aucun doublon ni ligne mal formée ;
- aucun besoin confirmé ;
- aucun contact effectué.

SITE EQUIP a été ajoutée en piste secondaire. Ses pages officielles décrivent l'installation et la maintenance d'aires de jeux et d'équipements sportifs. Les coordonnées générales publiées dans les mentions légales sont info@siteequip.fr et 01 88 60 10 42. Réserve : la page Contact affiche 13 route de Marcilly à Saint-Soupplets, tandis que les mentions légales affichent 11 route de Marcilly. Le site comporte un lien « E-link espace client », mais la page consultée n'en décrit pas le fonctionnement. Priorité basse ; besoin de tableur inconnu ; aucune démarche effectuée.

Sources officielles :
- https://www.siteequip.fr/
- https://www.siteequip.fr/contact/
- https://www.siteequip.fr/mentions-legales/
- https://www.siteequip.fr/entretien-et-maintenance/
- https://www.siteequip.fr/e-link-espace-client/

Une piste de marché n'a pas été ajoutée : VIVAPARC présente sur son site VIVASYSTEM, une solution d'archivage et de gestion centralisant les documents, historiques d'interventions et plannings de maintenance. Cela suggère un outillage existant, mais ne renseigne pas sur un éventuel besoin distinct ; l'entreprise est conservée comme référence de marché, pas comme prospect actif.

## Actions et limites

- Mise à jour du site à proximité de l'aperçu PDF.
- Sitemap actualisé.
- Base CSV et dossier de prospection mis à jour.
- README actualisé et rapports de contrôle ajoutés.
- Aucun e-mail commercial envoyé, aucun appel effectué, aucun formulaire soumis.
- Aucune dépense engagée et aucun engagement juridique pris.

La prochaine priorité est de compléter la recette du tri, des filtres secondaires et des collages, puis de faire réaliser un test indépendant avant toute publication ODS.
