# Contrôle du projet — 18 décembre 2026

## Dépôt GitHub
Dernier commit retrouvé au début du contrôle : `305af3aabde1c79e4a6b24efcc86c90c4b1e08d5`. Le guide stock indique correctement que le classeur ODS est une démonstration locale, non publiée dans le dépôt et non proposée à la livraison. Le catalogue du dépôt était daté du 16/12/2026.

## Site public
Les pages suivantes répondent :
- https://tabandfiles.github.io/tableaux-et-methodes/
- https://tabandfiles.github.io/tableaux-et-methodes/catalogue.html

Le catalogue public affichait le 16/12/2026 et correspondait au dépôt avant les modifications de cette session. La page d'accueil précise le service à distance partout en France, le cadrage du Tableau simple et la non-disponibilité des modèles automatisés.

La recherche GitHub Actions pour le commit `305af3aabde1c79e4a6b24efcc86c90c4b1e08d5`, événement `push`, retourne zéro workflow. Cela ne prouve pas l'absence de déploiement : Pages peut publier depuis une branche configurée dans les paramètres. Aucun réglage Pages n'a été modifié.

## Classeur de stock local
Le fichier `/mnt/data/Tableaux_Methodes_Suivi_Stock_v0.1.ods` existe dans l'espace de travail de cette session. Il a été converti en XLSX par LibreOffice le 18/12/2026 pour inspection :
- Articles (501 lignes), Mouvements (1001 lignes), Lisez-moi (11 lignes) ;
- une validation de données dans Articles, trois dans Mouvements ;
- une règle de mise en forme conditionnelle dans Articles ;
- formules SUMIFS, calcul du stock et alerte au seuil présents.

Valeurs relues après conversion : ART-001 : 8 / OK ; ART-002 : 2 / À COMMANDER ; ART-003 : 3 / OK. Ce contrôle confirme la structure et les valeurs recalculées antérieurement ; il ne constitue pas un test manuel interactif ni un test indépendant. Le blocage du stock négatif et le contrôle des doublons ne sont pas implémentés. Le classeur n'est pas commercialisable.

Le binaire ODS n'est pas dans le dépôt GitHub et n'est pas téléchargeable depuis le site public. Ne pas annoncer de lien public vers ce fichier.

## Prospection nationale
Le document `pistes-prospection-nationales-18-dec-2026.md` rassemble trois pistes vérifiées sur des pages Contact officielles : Proforclim (Occitanie), FL Énergies (Bretagne), Altivec (plusieurs implantations, dont Auvergne et Île-de-France). Les coordonnées sont accompagnées de leurs URL et de réserves. SLTMB est écartée de la liste de contact car le numéro affiché est libellé « Urgence & Standard ». Reno2i est écartée car l'e-mail repéré dans un résultat de recherche n'a pas été confirmé sur sa page Contact.

Aucun besoin de tableur n'est établi pour ces entreprises. Aucun contact n'a été effectué.

## Garde-fous
- Aucun e-mail commercial, appel ou formulaire envoyé.
- Aucune dépense engagée.
- Aucun engagement juridique pris.
- Les exemples et pistes sont des données de travail ; aucun besoin n'est présenté comme confirmé.
- Portée de prospection nationale : ne pas limiter les prochaines recherches à une région.
