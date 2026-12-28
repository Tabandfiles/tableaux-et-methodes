# Contrôle du projet — 28 décembre 2026

## Dépôt GitHub

- Dépôt : `Tabandfiles/tableaux-et-methodes`
- Visibilité : public
- Branche par défaut : `main`
- Accès de l'intégration : lecture et écriture
- Dernier commit vérifié pendant ce contrôle : `1aec1a6b36da87cc4146d1baad7e5587cb811fdf`
- Modification : correction de l'en-tête du tableau des offres dans `catalogue.html`, de « État au 24/12/2026 » vers « État au 27/12/2026 ».

Après écriture, le fichier a été relu depuis GitHub : le nouvel en-tête est présent et l'ancien libellé absent.

## Site public

Contrôle indépendant de l'accueil et du catalogue via extraction de contenu web le 28/12/2026.

- Accueil : accessible ; dernière modification HTTP observée : 27/12/2026 18:33:10 GMT.
- Catalogue : accessible, mais sert encore l'ancien en-tête « État au 24/12/2026 ».
- Le catalogue public conserve la mention de référence HTML au 27/12/2026, mais son en-tête de tableau n'est pas cohérent.
- Après le commit du 28/12/2026, une nouvelle lecture du catalogue public renvoie toujours le contenu précédent et le même ETag / Last-Modified du 27/12/2026 18:33:10 GMT.

Le déploiement du dernier commit n'est donc pas confirmé. Aucun workflow GitHub Actions déclenché par `push` n'a été retourné pour ce commit. Cela ne permet pas, à lui seul, de conclure sur la configuration Pages ; le mode et la source de publication doivent encore être inspectés dans les paramètres GitHub Pages.

## Produit — suivi de stock ODS v0.2

Le protocole de recette `modeles/RECETTE_UTILISATEUR_stock_v0.2.md` a été relu. Il contient 15 cas T01 à T15 et précise explicitement que les tests sont à exécuter sur une copie. Les résultats restent « Non exécuté » dans ce protocole.

Derniers résultats précédemment documentés : essais automatisés sur copies temporaires, alertes stock négatif et doublons conservées après sauvegarde / fermeture / réouverture d'une copie ODS le 26/12/2026. Les tris, filtres, collages multi-cellules, références inexistantes, test indépendant et compatibilité XLSX restent à vérifier.

Le prototype n'est pas publié en téléchargement et n'est pas disponible à la commande ni à la livraison.

## Prospection nationale

La base `suivi-prospection.csv` a été relue. Elle contient des pistes dans plusieurs régions métropolitaines et DROM. Les entrées indiquent « Non - inconnu » pour le besoin confirmé et « Non » pour le contact effectué. Aucune nouvelle entreprise n'a été ajoutée pendant ce contrôle : priorité donnée à la correction et au diagnostic de publication. Les coordonnées existantes doivent être revalidées sur leurs pages officielles avant toute utilisation.

## Actions et limites

- Une correction réversible a été apportée à `catalogue.html` et relue sur GitHub.
- Le site public a été contrôlé après cette correction ; le contenu public est encore en retard.
- Aucun paramètre de publication n'a été changé faute de visibilité sur la configuration Pages.
- Aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée et aucun engagement juridique pris.

## Prochaine priorité

1. Inspecter la configuration de publication GitHub Pages et identifier la branche / le dossier source.
2. Vérifier la propagation de la correction du catalogue après identification de la source.
3. Exécuter les cas T01 à T15 de la recette stock sur une copie, en enregistrant chaque résultat observé.
4. Continuer la qualification de prospects dans les régions et DROM, uniquement avec coordonnées publiées sur les sites officiels et sans inférer de besoin.
