## Contrôle du 29 décembre 2026

Le dépôt public est actif sur la branche `main`. Le dernier commit observé avant ce contrôle est `db4c85805cf9e3c7a723bf70f1e6d87fc2dc8e65`, daté du 28/12/2026 à 18:10:55 UTC. Le dépôt indique `has_pages=true`, `default_branch=main`, `archived=false`, et la connexion dispose des permissions `push` et `admin`. Le dépôt est public.

Le site GitHub Pages a été récupéré par lecture indépendante le 29/12/2026. L'accueil et le catalogue sont accessibles. Les deux réponses indiquent `Last-Modified: Mon, 28 Dec 2026 18:11:49 GMT`. Le contenu publié correspond au contenu courant du dépôt : l'accueil présente le service à distance partout en France, le cadrage du Tableau simple et les prototypes automatisés comme non disponibles à la livraison ; le catalogue indique une référence au 27/12/2026. Aucun décalage entre les pages publiques récupérées et les fichiers du dépôt n'a été observé. L'ouverture par le navigateur web standard a échoué, mais la lecture indépendante a réussi ; ce n'est donc pas un échec d'accès du site.

Le dernier commit du 28/12 contient le rapport de contrôle du 28/12 et la correction de date du catalogue. Le présent contrôle n'a pas modifié le contenu commercial du site. L'endpoint GitHub permettant de lire les paramètres Pages et la liste des workflows Actions n'a pas été accepté par l'outil GitHub dans cette session ; le mode précis de publication n'est donc pas confirmé ici.

Le fichier local `Tableaux_Methodes_Suivi_Stock_v0.2.ods` est présent dans l'espace de travail. Une copie a été convertie le 29/12/2026 avec LibreOffice 25.2.3.2 en XLSX. L'inspection du fichier converti confirme 3 feuilles (Articles, Mouvements, Lisez-moi), 2 500 formules dans la feuille Articles, 3 validations de données dans Articles, 4 dans Mouvements et 2 règles de mise en forme conditionnelle dans Articles. Ce contrôle confirme la conversion et la conservation d'éléments structurels ; il ne valide pas les manipulations interactives, les calculs après saisie réelle, les tris/filtres/collages, l'impression physique, Excel en usage réel ni un test indépendant. Le fichier source n'a pas été modifié. Le prototype reste non disponible à la commande et à la livraison.

Aucune nouvelle entreprise n'a été ajoutée ou requalifiée pendant ce contrôle. Les coordonnées déjà présentes dans la base ne sont pas réputées revalidées par cette session. Aucun besoin commercial n'est confirmé et aucun contact n'a été effectué.

Garde-fous maintenus : aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée, aucun engagement juridique pris.

---

## Prospection nationale — ajout du 26 décembre 2026

Une piste professionnelle supplémentaire a été vérifiée sur les pages officielles de RH Plomberie Chauffage (Critot, Normandie) : contact@rhplomberie.fr et 07 55 15 08 31. Les URL officielles, la date de vérification, l'adresse publiée et les réserves sont consignées dans [la fiche de qualification](qualification-prospects-national-26-dec-2026.md) et dans `suivi-prospection.csv`. Le besoin de tableur est « Non - inconnu » ; aucun contact n'a été effectué.

## Contrôle du 26 décembre 2026

Le contrôle du 26/12/2026 confirme que l'accueil et le catalogue GitHub Pages sont accessibles via lecture indépendante. Le catalogue public indique la version du 24/12/2026 et renvoie le même contenu fonctionnel que le fichier `catalogue.html` de `main` ; son en-tête HTTP `Last-Modified` est le 25/12/2026 à 18:22:09 UTC. Le dernier commit observé avant ce rapport est `935c6bf7d6b892921ada09d00e2c0cd12696f735` (25/12/2026 à 18:21:20 UTC).

Une recette complémentaire du classeur ODS v0.2 a été exécutée le 26/12 dans LibreOffice via UNO, uniquement sur une copie temporaire : ART-001 démarre à 8 / OK ; une sortie additionnelle de 20 produit -12 / STOCK NÉGATIF ; l'ajout d'une référence ART-001 dupliquée signale DOUBLON sur les deux lignes. Après enregistrement, fermeture et réouverture de la copie ODS, le stock négatif et les deux alertes DOUBLON sont conservés. Les validations de référence unique, de référence de mouvement, de type Entrée/Sortie et de quantité entière positive ont été inspectées. Le fichier source n'a pas été modifié.

Ces essais ne valident pas encore le tri, les filtres, les collages multi-cellules, les références inexistantes, le parcours manuel complet au clic, le test indépendant ni Excel. Le prototype reste non disponible à la commande et à la livraison. La base nationale de prospection n'a pas été modifiée : les deux dernières entrées sont TEMPEA (Grand Est) et Team Piscines (La Réunion), datées du 25/12 ; aucun besoin n'est confirmé et aucun contact n'a été effectué.

Voir le [rapport détaillé du 26 décembre](controle-projet-26-dec-2026.md).

---

## Contrôle du 24 décembre 2026

Le contrôle indépendant de GitHub et du site public du 24/12/2026 confirme que le dépôt est public, actif, sur la branche `main`, avec GitHub Pages activé (`has_pages=true`) et des droits d'écriture disponibles pour la connexion. Le dernier commit avant les modifications du 24/12 était `58fab28a8035385a68d1f6d5151e496e732aca13`, daté du 23/12/2026 à 18:42:42 UTC. L'historique visible contient trois commits du 23/12. Le dossier `.github` est absent (404 à la lecture des chemins .github et .github/workflows) ; aucun workflow GitHub Actions de publication n'est donc présent dans ces chemins. Le mode de publication Pages depuis une branche reste plausible, mais la configuration détaillée n'a pas été lue.

Le site public a été récupéré avec un navigateur de lecture indépendant le 24/12/2026 : accueil et catalogue accessibles, avec `Last-Modified: Wed, 23 Dec 2026 18:43:48 GMT`. Le catalogue public et le dépôt présentaient le même contenu fonctionnel au 23/12, mais son pied de page disait encore « référence actualisée au 20 décembre » alors que l'en-tête et le tableau indiquaient le 23/12. Cette incohérence de date a été corrigée dans `catalogue.html` au 24/12 ; le déploiement de cette correction doit encore être confirmé après propagation.

Le prototype de stock ODS v0.2 n'a pas été retesté pendant ce contrôle. Les derniers résultats automatisés connus restent ceux du 21/12 sur copies temporaires ; recette interactive, sauvegarde/réouverture et test indépendant toujours en attente. Aucun prospect ajouté ni requalifié dans cette session ; aucun besoin n'est confirmé et aucun contact effectué.

Voir le [rapport de contrôle du 24 décembre](controle-projet-24-dec-2026.md).

---

## Contrôle du 23 décembre 2026

Le dépôt public `Tabandfiles/tableaux-et-methodes` est sur la branche `main` ; l'intégration dispose de l'autorisation `push`. Le catalogue a été actualisé le 23/12/2026 avec les derniers résultats de recette automatisée disponibles pour le stock v0.2 (tests sur copies temporaires du 21/12 : valeurs nominales 8 / 2 / 3, sortie excessive signalée `STOCK NÉGATIF`, doublon signalé sur les deux lignes). Les essais interactifs, filtres/tri, collages, sauvegarde-réouverture et test indépendant restent à faire ; le prototype n'est pas commercialisable.

Cinq nouvelles pistes ont été documentées depuis des pages officielles consultées le 23/12/2026 dans [qualification-prospects-national-23-dec-2026.md](qualification-prospects-national-23-dec-2026.md) : Techni Froid Service (Guadeloupe), SOCOMECO (Guadeloupe), EDHD Hydro-Maintenance et Meersschaert (Hauts-de-France), Mannino Plomberie (Corse). Les coordonnées professionnelles et URL sources sont indiquées. Pour les cinq, le besoin de tableur reste « Non — inconnu » et aucun contact n'a été effectué.

Le contrôle indépendant de GitHub Pages du 23/12 a retrouvé l'accueil public accessible, mais le catalogue servi affiche encore le 20/12/2026 après le commit qui actualise le catalogue du dépôt au 23/12/2026. La lecture du catalogue public est donc en retard. Aucun workflow Actions « push » n'a été retourné pour le commit de mise à jour ; cela ne suffit pas à déterminer si Pages publie depuis une branche ou via Actions. Les paramètres Pages ne sont pas modifiés à l'aveugle. Voir le commit catalogue et le document de qualification dans l'historique GitHub.

## Contrôle du 22 décembre 2026

Le 22/12/2026, quatre pistes nationales ont été documentées depuis leurs pages officielles dans [qualification-prospects-national-22-dec-2026.md](qualification-prospects-national-22-dec-2026.md) : Sanitherm (Bretagne), Entreprise Bedel (Bretagne), SAS Lancelot (Normandie) et Entreprise Perry (Nouvelle-Aquitaine). Les coordonnées professionnelles publiées et les URL sources sont indiquées. Pour les quatre, le besoin de tableur reste « Non - inconnu » et aucun contact n'a été effectué.

La page d'accueil du dépôt a été corrigée : elle indiquait encore une cible de 100 références / 500 mouvements pour le stock, alors que le prototype local v0.2 prépare 500 lignes Articles et 1 000 lignes Mouvements. La formulation précise désormais qu'il s'agit de plages préparées et non d'une capacité certifiée. Après le commit, le site public répond mais sert encore l'ancienne description ; le catalogue public reste daté du 20/12/2026. Aucun workflow Actions « push » n'a été retrouvé pour le commit contrôlé. La configuration Pages n'est pas accessible avec les actions disponibles et n'a pas été modifiée.

Le classeur ODS v0.2 n'a pas fait l'objet d'une nouvelle recette aujourd'hui : les tests automatisés sur copies du 21/12 restent les derniers contrôles. Le prototype demeure non publié et non commercialisable. Voir le [rapport du 22 décembre](controle-projet-22-dec-2026.md).

## Contrôle du 21 décembre 2026 — recette automatisée complémentaire du stock v0.2

Le classeur local `Tableaux_Methodes_Suivi_Stock_v0.2.ods` a été converti par LibreOffice et inspecté : 3 feuilles, 500 lignes Articles préparées, 1 000 lignes Mouvements préparées, 2 validations et 2 règles conditionnelles dans Articles, 3 validations dans Mouvements. Sur des copies temporaires recalculées : jeu nominal ART-001 = 8 / OK, ART-002 = 2 / À COMMANDER, ART-003 = 3 / OK ; sortie excessive sur ART-001 = -12 / STOCK NÉGATIF ; doublon ART-001 = DOUBLON sur les deux lignes. Le fichier source n'a pas été modifié par les tests. Ces contrôles automatisés ne remplacent pas la recette au clic, le tri/filtres/collages, la sauvegarde-réouverture et le test indépendant. Le classeur reste local, non publié et non commercialisable. Voir [le rapport du 21 décembre](controle-projet-21-dec-2026.md).

## Contrôle du 20 décembre 2026 — classeur local v0.2

Le fichier `/mnt/data/Tableaux_Methodes_Suivi_Stock_v0.2.ods` existe dans l'espace de travail. Sa conversion ODS → XLSX par LibreOffice a réussi. Inspection du fichier converti :
- 3 feuilles : Articles, Mouvements, Lisez-moi ;
- Articles : en-tête + 500 lignes préparées, 13 colonnes, 2 validations et 2 règles conditionnelles ;
- Mouvements : en-tête + 1 000 lignes préparées, 7 colonnes et 3 validations ;
- formules de cumul des mouvements et de stock théorique présentes dans les lignes préparées.

Les tests normaux, négatifs et doublons précédemment documentés ont été exécutés le 19/12 sur des copies temporaires. Le contrôle du 20/12 est structurel et ne constitue pas une nouvelle recette fonctionnelle. Les manipulations au clic, le tri, les filtres, les collages, la sauvegarde/réouverture et le test indépendant restent à effectuer. Excel n'est pas certifié. Le binaire demeure local, non publié dans le dépôt et non téléchargeable publiquement.

Le catalogue a été mis à jour au 20/12/2026 : le suivi de stock est toujours indisponible à la commande et à la livraison, mais son état local v0.2 et ses contrôles automatisés sont décrits sans les présenter comme une validation finale.

## Point de contrôle — 19 décembre 2026

Le 19/12/2026, une copie locale du classeur de stock v0.1 a été améliorée puis convertie en ODS v0.2. Les tests de recalcul sur copies temporaires distinguent désormais le stock négatif (`STOCK NÉGATIF`) de l'alerte de seuil et signalent les références en double. Les résultats normaux (8 / OK, 2 / À COMMANDER, 3 / OK), le cas de stock négatif (-3 / STOCK NÉGATIF) et le cas de doublon (les deux lignes signalées) ont été relus après recalcul LibreOffice. Le binaire v0.2 est joint à la conversation, non publié dans le dépôt. La recette au clic, les filtres/tri, le copier-coller, le test indépendant et Excel restent à faire ; le produit n'est pas commercialisable.

Le contrôle du site public du 19/12 n'a pas abouti : l'outil de consultation a renvoyé une erreur interne / URL inaccessible pour l'accueil et le catalogue. Le catalogue de la branche `main` est toujours daté du 18/12/2026. Aucune exécution GitHub Actions `push` n'a été retournée pour le commit de référence du 18/12 ; le mode Pages n'est pas identifié et n'a pas été modifié. Voir le [rapport du 19 décembre](controle-projet-19-dec-2026.md).

La base de prospection n'a pas été modifiée ni revalidée individuellement le 19/12. Aucun besoin commercial n'est confirmé et aucun contact n'a été effectué.

---

## Point de contrôle — 18 décembre 2026

Le contrôle du 18/12/2026 a confirmé que l'accueil et le catalogue publics répondent et que le catalogue public correspondait à la version du dépôt datée du 16/12/2026 avant les modifications de cette session. La recherche d'exécutions GitHub Actions pour le commit de référence du 17/12, événement `push`, retourne zéro workflow ; cela ne prouve pas l'absence de publication Pages, qui peut être configurée depuis une branche. Aucun paramètre de publication n'a été modifié.

Le classeur `Tableaux_Methodes_Suivi_Stock_v0.1.ods` existe localement dans l'espace de travail et a été converti par LibreOffice en XLSX pour inspection structurelle le 18/12/2026 : trois feuilles, une validation dans Articles, trois dans Mouvements, une règle conditionnelle et formules de cumul/stock/alerte présentes. Les valeurs d'exemple restent 8 / OK, 2 / À COMMANDER et 3 / OK. Cette vérification ne remplace ni les tests manuels interactifs ni un test indépendant. Le stock négatif n'est pas bloqué, les doublons ne sont pas contrôlés et le classeur n'est pas commercialisable. Le binaire n'est ni publié dans le dépôt ni téléchargeable depuis le site.

Trois pistes nationales ont été documentées depuis leurs pages Contact officielles dans [pistes-prospection-nationales-18-dec-2026.md](pistes-prospection-nationales-18-dec-2026.md) : Proforclim (Occitanie), FL Énergies (Bretagne) et Altivec (plusieurs implantations). Les sources et réserves sont précisées ; aucun besoin de tableur n'est confirmé et aucun contact n'a été effectué. SLTMB n'est pas retenue comme contact car le numéro publié est libellé « Urgence & Standard ».

Voir le [rapport du 18 décembre](controle-projet-18-dec-2026.md).

---

## Point de contrôle — 17 décembre 2026

Le commit de la branche `main` a été relu via l'API GitHub : `e72846c5926112b507126d71523b4f190fb29837` (dernier commit connu au début du contrôle). Le catalogue du dépôt et le catalogue public affichent tous deux la date du 16/12/2026 ; l'accueil et le catalogue publics sont accessibles. Le contenu public est cohérent avec le dépôt sur les offres et les limites du prototype stock. Aucun déploiement postérieur au commit du 16/12 n'est attendu puisque le dépôt n'a pas été modifié pendant cette vérification.

Le classeur local `Tableaux_Methodes_Suivi_Stock_v0.1.ods` a été réellement ouvert et converti avec LibreOffice le 17/12/2026. La conversion confirme les trois onglets (Articles, Mouvements, Lisez-moi), les plages préparées (500 lignes d'articles et 1 000 mouvements), une validation de données dans Articles, trois dans Mouvements et une règle conditionnelle dans Articles. Après recalcul, les valeurs observées sont ART-001 : stock 8 / OK ; ART-002 : stock 2 / À COMMANDER ; ART-003 : stock 3 / OK ; une ligne article vide conserve des cellules calculées vides. Les formules sont présentes et les valeurs calculées sont lisibles après conversion.

Cette vérification est un contrôle automatisé par conversion/recalcul, pas une recette manuelle en interface graphique ni un test indépendant. Le stock négatif n'est pas bloqué, les doublons ne sont pas contrôlés et Excel n'est pas certifié. Le modèle reste une démonstration non commercialisable. Le fichier ODS est présent dans la conversation, mais n'est pas publié dans le dépôt ni téléchargeable depuis le site public.

La base nationale de prospection n'a pas été modifiée ni revalidée individuellement. Aucun besoin commercial n'est confirmé et aucun contact n'a été effectué.

---

## Point de contrôle — 16 décembre 2026

Le dépôt a été relu le 16/12/2026. Le dernier commit retrouvé avant les modifications de cette session est 618619320d91c5f14acd81eba69124ab228d2490. Le catalogue du dépôt a été daté du 16/12/2026. Les pages GitHub Pages n'ont pas pu être ouvertes par l'outil de consultation pendant ce contrôle ; la publication de cette version n'est donc pas confirmée. Aucune exécution GitHub Actions déclenchée par push n'a été retournée pour le commit de référence.

Un classeur ODS de démonstration pour le suivi de stock a été créé et contrôlé par conversion avec LibreOffice Calc en mode headless. Les calculs sur les trois lignes fictives donnent respectivement 8 / OK, 2 / À COMMANDER et 3 / OK ; une ligne article vide reste vide. Les formules, validations de données et une règle de mise en forme conditionnelle sont conservées après conversion. La recette manuelle dans l'interface graphique et le test indépendant restent à faire. Le modèle n'est pas commercialisable à ce stade.

La base nationale de prospection n'a pas été modifiée ni revalidée individuellement le 16/12/2026. Aucun besoin commercial n'est confirmé et aucun contact n'a été effectué.

---

## Point de contrôle — 15 décembre 2026

Le site public a été relu le 15/12/2026 : l'accueil et le catalogue répondent. Le catalogue public et celui de la branche `main` affichent tous deux la version du 14/12/2026 ; aucun décalage n'a été constaté lors de ce contrôle. Cette observation ne permet pas de confirmer le mécanisme de déploiement ni d'attribuer une exécution GitHub Actions au dernier commit.

Le support `modeles/stock-demarrage.csv` a été amélioré avec deux calculs par ligne sur les trois exemples fictifs : stock théorique (stock initial + entrées - sorties) et alerte au seuil. Le guide associé décrit les limites et cinq scénarios de recette à effectuer. Les scénarios n'ont pas été exécutés dans LibreOffice Calc pendant ce contrôle ; le CSV ne constitue donc pas un produit validé. Il n'inclut pas de journal historisé des mouvements, de contrôles de saisie ni de mise en forme conditionnelle.

La base de prospection n'a pas été modifiée ni revalidée individuellement le 15/12/2026. Aucun besoin commercial n'est confirmé et aucun contact n'a été effectué.

---
## Point de contrôle — 14 décembre 2026

Le catalogue du dépôt a été actualisé au 14/12/2026. Le contrôle public du 14/12/2026 a retrouvé le site accessible, mais le catalogue servi affiche encore le 13/12/2026 : le dépôt et Pages sont donc désynchronisés. Le dernier commit de cette session n'a retourné aucune exécution GitHub Actions déclenchée par `push`. Le dépôt est public, la branche par défaut est `main` et les permissions de l'intégration permettent les écritures ; en revanche, la lecture de la configuration Pages n'a pas été possible avec les endpoints disponibles. Ne pas modifier le mode de publication à l'aveugle.

Un support de démarrage CSV pour le suivi de stock a été ajouté dans `modeles/stock-demarrage.csv`, avec son guide `modeles/LISEZ-MOI-stock.md`. Il s'agit d'une base tabulaire de départ avec trois lignes fictives : aucune formule, validation, alerte ou automatisation n'est préinstallée. Ce support n'est pas un produit prêt à livrer.

La recette du Tableau simple demeure incomplète. Les seuls essais interactifs acquis restent ceux du 02/12/2026 dans LibreOffice Calc 25.2.3.2. La base de prospection contient des pistes antérieures sourcées, mais les coordonnées ne sont pas revalidées individuellement lors de ce contrôle ; aucun besoin n'est confirmé et aucun contact n'a été effectué.

---

## Point de contrôle — 13 décembre 2026

Le catalogue HTML du dépôt a été relu et sa date de référence actualisée au 13/12/2026. Une méthode réutilisable de contrôle des coordonnées professionnelles a été ajoutée dans [controle-coordonnees-prospection-nationale.md](controle-coordonnees-prospection-nationale.md). Cette méthode impose de conserver les URL officielles, la date de vérification, les éventuelles contradictions et le statut « Non - inconnu » tant qu'aucune demande explicite n'est établie.

Le site public et sa version actuellement servie n'ont pas pu être vérifiés pendant ce contrôle : l'accès direct à GitHub Pages a échoué dans l'outil de consultation. Ne pas déduire de la modification de la branche `main` que le catalogue est déjà publié. Le dépôt ne doit pas être considéré comme déployé avant vérification publique.

La recette du Tableau simple demeure incomplète. Les seuls essais interactifs acquis restent ceux documentés le 02/12/2026 : listes Priorité/Statut, refus d'une valeur invalide, filtre Priorité et copie d'une validation dans LibreOffice Calc 25.2.3.2. Aucun ODS n'est déclaré prêt à livrer. La base de prospection n'est pas revalidée individuellement par la seule création du guide de contrôle ; aucun besoin n'est confirmé et aucun contact n'a été effectué.

---

## Contrôle du 12 décembre 2026

Le dernier commit retrouvé avant ce contrôle est `dbb727d1c62f5540bc2d644f3fa0d64329014678`. Le catalogue du dépôt était daté du 11/12/2026 ; il est actualisé au 12/12/2026 dans cette session. Le résumé du 09/12/2026 ci-dessous est conservé comme historique et ne doit pas être interprété comme l'état courant.

Le site public n'a pas pu être relu : la résolution DNS de `tabandfiles.github.io` a échoué dans l'environnement. Aucun workflow `push` n'a été retourné pour le commit contrôlé. Les chemins `.github/workflows/pages.yml`, `.github/workflows/publish.yml` et `.nojekyll` sont absents. Ces constats ne prouvent pas que Pages est désactivé : le mode de publication peut être une branche configurée dans les paramètres du dépôt.

Une fiche de cadrage réutilisable a été ajoutée : `fiche-cadrage-tableur.md`. Elle aide à définir objectifs, données, règles, restitutions, environnement, volumes et critères d'acceptation avant estimation.

La recette du Tableau simple demeure incomplète : seuls les essais interactifs documentés le 02/12/2026 (listes, refus de saisie invalide, filtre Priorité et copie d'une validation) sont acquis. Aucun ODS n'est déclaré prêt à livrer. Le CSV national contient des pistes sourcées, mais les coordonnées ne sont pas revalidées individuellement le 12/12/2026 et aucun besoin n'est confirmé par la seule activité publiée.

Voir [le contrôle détaillé du 12 décembre](controle-projet-12-dec-2026.md).

---

# Tableaux & Méthodes

## Contrôle du 9 décembre 2026

Le contrôle du 09/12/2026 confirme que le dépôt contient un catalogue HTML daté du 08/12/2026 avant cette mise à jour. La nouvelle version du catalogue vient d'être enregistrée sur `main`, datée du 09/12/2026. La publication GitHub Pages de ce nouveau commit n'est pas encore confirmée : les recherches de workflows déclenchés par `push` pour les commits contrôlés n'ont retourné aucune exécution. Le site public n'a pas pu être relu de manière indépendante pendant cette session (accès navigateur et résolution réseau indisponibles dans l'environnement). Ne pas affirmer que le site est à jour avant contrôle HTTP/public.

Le dernier commit retrouvé dans l'historique accessible du dépôt avant cette session était `1fc54ce597a8511a58bad2718ae435b08926ae10` (contrôle du 08/12/2026). Les anciennes références à des commits ou déploiements plus récents ne sont pas confirmées par cet historique et ne sont pas reprises comme faits.

La base nationale a été relue dans le CSV : sa structure comporte 17 champs par ligne et les entrées visibles incluent des coordonnées professionnelles sourcées. Le comptage exact des entreprises et des coordonnées n'est pas certifié dans ce contrôle ; les coordonnées ne sont pas déclarées revalidées au 09/12/2026. Aucun nouveau prospect n'a été ajouté, aucun besoin n'est confirmé et aucun contact n'a été effectué.

Le Tableau simple reste en cadrage uniquement. Les essais interactifs documentés le 02/12/2026 ont réussi pour les listes Priorité/Statut, le refus d'une valeur invalide, le filtre Priorité=Urgente et la copie d'une validation. Les essais R01 à R13 du protocole restent à consigner selon leur résultat réel. Aucun ODS n'est déclaré prêt à livrer.

- Site public : https://tabandfiles.github.io/tableaux-et-methodes/
- Catalogue : https://tabandfiles.github.io/tableaux-et-methodes/catalogue.html
- Dépôt : https://github.com/Tabandfiles/tableaux-et-methodes

## État du projet au 7 décembre 2026

Le 07/12/2026, le catalogue HTML du dépôt a été relu puis mis à jour : ses mentions de date portent désormais le 07/12/2026. La recette interactive documentée le 02/12/2026 couvre les listes Priorité/Statut, le refus d'une valeur invalide, le filtre Priorité=Urgente et la copie d'une validation ; ces essais ont réussi dans LibreOffice Calc 25.2.3.2. Les essais de tri, filtres secondaires, collage de plages, dates, doublons, dernière ligne, test indépendant, Excel et impression physique restent à effectuer. Aucun ODS n'est déclaré prêt à la livraison.

Contrôle de cohérence effectué le 07/12/2026 : le CSV national relu contient 47 lignes d'entreprises et 17 champs par ligne selon la structure actuelle du fichier ; les dernières dates documentées de collecte sont fin novembre/début décembre. Ce contrôle structurel ne revalide pas individuellement les coordonnées ni ne confirme un besoin commercial. Aucun contact n'a été effectué.

Le dernier contrôle de déploiement connu dans l'historique de travail n'avait pas confirmé une publication Pages à jour. La disponibilité du site public doit être vérifiée séparément avant d'affirmer que les modifications du dépôt sont en ligne.

## État du projet au 3 décembre 2026

Mise à jour du 03/12/2026 : les premiers essais interactifs décrits ci-dessous ont réussi, mais la recette complète reste inachevée. Le site et le catalogue HTML ont été actualisés pour refléter précisément cet état. Voir le [contrôle du projet du 3 décembre](controle-projet-03-dec-2026.md).

## État du projet au 2 décembre 2026

Le 02/12/2026, les deux fichiers ODS du Tableau simple v1.1.1 (démonstration et vierge) ont été testés dans l'interface graphique de LibreOffice Calc 25.2.3.2, sur des copies temporaires non sauvegardées dans le pack source. Les listes Priorité et Statut s'ouvrent et permettent de choisir une valeur ; une valeur de statut invalide déclenche l'alerte STOP et est refusée ; le filtre de Priorité sur « Urgente » ne laisse visible que DEM-004 ; un copier-coller de F5 vers K5 copie la valeur et la validation, puis l'annulation restaure K5. La version vierge a également été testée : liste Priorité accessible et saisie de statut invalide refusée. Le tri, les filtres par autres colonnes, le collage de plages, Excel, l'impression physique et le test utilisateur extérieur restent à valider. Cette recette technique assistée n'est pas un test utilisateur indépendant. Voir le [rapport interactif du 2 décembre](controle-tableau-simple-02-dec-2026.md).

Le 02/12/2026, la base nationale contient 47 entreprises distinctes dans 18 territoires, 34 e-mails professionnels publics et 45 téléphones publics. SITE EQUIP (Saint-Soupplets, activité publiée en Île-de-France et Centre-Val de Loire) a été ajouté en piste secondaire depuis ses pages officielles. L'adresse diffère entre la page Contact et les mentions légales ; le site affiche aussi un lien E-link espace client dont les fonctions ne sont pas décrites. Priorité basse, besoin inconnu, aucun contact effectué. Voir le [dossier national](premiers-prospects.md) et le [contrôle du projet du 2 décembre](controle-projet-02-dec-2026.md).

Le site public a été revérifié. Une précision a été ajoutée à côté de l'aperçu PDF pour rappeler qu'il s'agit d'un document fictif de présentation et que le classeur ODS correspondant n'est pas disponible à la livraison avant la fin de la validation interactive. Le sitemap de la page d'accueil a été actualisé. Le pack ODS v1.1.1 du 1er décembre reste local et non publié.

## Historique au 1er décembre 2026

Le 01/12/2026, le Tableau simple v1.1.1 a reçu un correctif local de mise en page sur une copie de la version vierge : les 50 lignes de saisie ont été ramenées à environ 6,5 mm pour utiliser la largeur utile du paysage sans réduction excessive. Les 100 validations de liste et leurs alertes STOP sont conservées ; les PDF font 2 pages pour la démonstration et 3 pages pour la version vierge (1 guide + 2 pages de tableau). Les tests interactifs au clic, le test extérieur, Excel et l'impression physique restent non validés. Le pack est local et non publié. Voir le [contrôle technique du 1er décembre](controle-tableau-simple-01-dec-2026.md).

Le 01/12/2026, la base de prospection compte 46 entreprises distinctes dans 18 territoires, 33 e-mails professionnels publics et 44 téléphones publics. Une nouvelle piste a été ajoutée après consultation de l'accueil et de la page Contact officielles de FBE ANTILLES HYDRO SUD (Ducos, Martinique). Aucun besoin de tableur n'est confirmé et aucun contact n'a été effectué. Voir le [contrôle du projet du 1er décembre](controle-projet-01-dec-2026.md).

Le site public a été revérifié ; la méthode de livraison a été clarifiée, le catalogue HTML daté du 1er décembre et le sitemap complété avec l'aperçu PDF public.


Le 29/11/2026, le Tableau simple v1.1 a fait l'objet d'un contrôle complémentaire avec LibreOffice Calc 25.2.3.2 : les deux ODS s'ouvrent, comportent les trois feuilles Guide/Suivi/Listes, portent 100 validations de type liste (50 cellules Priorité et 50 cellules Statut), conservent ces validations après sauvegarde/réouverture et déclarent une plage de filtre sur Suivi.A4:I54. Les exports PDF ont été régénérés (2 pages pour la démonstration, 3 pour la version vierge). Les manipulations au clic, le blocage réel des valeurs interdites, les filtres/tri interactifs, le copier-coller manuel, le test extérieur, Excel et l'impression physique restent non validés. Voir le [contrôle technique du 29 novembre](controle-tableau-simple-29-nov-2026.md).

Le 01/12/2026, la base de prospection compte 46 entreprises distinctes dans 18 territoires, 33 e-mails professionnels publics et 44 téléphones publics. La dernière piste ajoutée est FBE ANTILLES HYDRO SUD (Ducos, Martinique), vérifiée sur son accueil et sa page Contact officiels. Les activités publiées ne prouvent aucun besoin de tableur ; aucun besoin n'est confirmé et aucun contact n'a été effectué. Voir le [contrôle du projet du 1er décembre](controle-projet-01-dec-2026.md) et la [segmentation nationale actualisée](segmentation-prospection-nationale-01-dec-2026.md). Voir le [contrôle de prospection du 29 novembre](controle-prospection-29-nov-2026.md).

Le 25/11/2026, le Tableau simple a été porté en v1.1 après découverte d'une zone d'impression trop courte dans la version vierge : elle s'arrêtait à A1:I24 et n'imprimait que 20 lignes. La zone a été étendue à A1:I54 ; le nouvel export PDF montre les 50 lignes prévues sur deux pages de tableau. Le pack de contrôle v1.1 reste local au projet et n'est pas publié en téléchargement public. Les essais interactifs au clic, le test utilisateur extérieur, Excel et l'impression physique restent à réaliser.

Trois familles de prototypes ODS existent en démonstration fictive et en version vierge. Les six fichiers de travail sont conservés hors du dépôt public et regroupés dans l'archive locale `Tableaux_Methodes_Prototypes_21-11-2026.zip`. Le catalogue HTML actualisé le 01/12/2026 est la référence commerciale ; le PDF du 25/11/2026 reste une version archivée dans `catalogue.pdf`.

| Produit | Version | Feuilles | Formules par fichier | Validations | Filtres | Capacité de conception |
|---|---:|---:|---:|---:|---:|---|
| Suivi de stock | v2.2 | 5 | 507 | 7 | 2 | 100 références / 500 mouvements |
| Registre d'interventions | v1.0 | 4 | 210 | 5 | 1 | 200 interventions |
| Suivi de maintenance | v1.1 | 5 | 508 | 9 | 2 | 100 équipements / 500 interventions |

Le 19/11/2026, les trois familles ont fait l'objet de tests fonctionnels via LibreOffice Calc (UNO) sur des copies temporaires : mouvements et alertes du stock, mise à jour du tableau de bord du registre, détection des doublons et synchronisation automatique de la dernière maintenance préventive depuis le journal. Les filtres et règles de validation ont été inspectés. Les six classeurs du pack ont été recalculés et contrôlés ; aucune erreur de formule visible n'a été détectée dans le XML. Le 20/11/2026, une incohérence de données fictives a été corrigée dans la démonstration maintenance : VAN-003 possède maintenant l'intervention préventive réalisée du 10/11/2026 qui alimente la date et l'échéance affichées. Des tests temporaires confirment qu'une préventive plus récente met à jour la date et qu'une corrective ultérieure ne la modifie pas.

**Le 21/11/2026, la recette d’impression PDF a mis en évidence puis corrigé des zones qui couvraient des centaines de lignes vides : les six classeurs exportent désormais chacun 5 pages non vides. Les guides et notes de tableaux de bord sont renvoyés à la ligne ; le journal du registre est imprimé en deux panneaux ; les vues imprimées Stock et Équipements conservent les colonnes principales. Le rappel du tableau de bord Maintenance a été corrigé. L’impression physique reste à tester.

Aucun de ces prototypes n'est déclaré prêt à la vente.** Les clics réels dans l'interface graphique de Calc, les messages de validation, le copier-coller, l'impression et un test utilisateur extérieur restent à vérifier. Excel n'a pas été testé. Les doublons sont signalés mais non bloqués.

Voir le [rapport de contrôle du 17 novembre](controle-prototypes-17-nov-2026.md), le [contrôle maintenance v1.1 du 19 novembre](controle-suivi-maintenance-v1-1-19-nov-2026.md), le [contrôle de cohérence maintenance du 20 novembre](controle-maintenance-20-11-2026.md), les [tests de calcul des trois classeurs du 20 novembre](controle-calculs-classeurs-20-nov-2026.md), le [contrôle du site du 20 novembre](controle-site-20-nov-2026.md) et le [plan de recette manuelle](plan-recette-acceptation-ods.md).

## Résumé des produits

### Suivi de stock v2.2
- Feuilles : Guide, Mouvements, Stock, Tableau de bord, Listes.
- Stock actuel calculé à partir du stock initial et du journal Entrées/Sorties.
- Alertes : stock négatif, à commander, OK.
- Références en double signalées, sans blocage.
- Démonstration recalculée : GNT-001 = 8, CLN-002 = 24, JNT-003 = 3 ; 3 références, 2 alertes, 0 stock négatif, 1 OK, 4 mouvements, 35 unités et 0 doublon.

### Registre d'interventions v1.0
- Feuilles : Guide, Interventions, Tableau de bord, Listes.
- Journal prévu pour 200 interventions.
- Six statuts, priorités, dates, intervenants, compte rendu et durée.
- Identifiants en double signalés, sans blocage.
- Démonstration recalculée : 6 interventions, une dans chacun des six statuts, 1 urgente non terminée, 0 doublon et 2 heures.

### Suivi de maintenance v1.1
- Feuilles : Guide, Interventions, Équipements, Tableau de bord, Listes.
- Capacité de conception : 100 équipements et 500 interventions.
- La dernière préventive est calculée automatiquement depuis le journal : même ID, type `Préventive`, résultat `Réalisée` ; la date la plus récente est retenue.
- La prochaine échéance est calculée à partir de cette date et de la périodicité en jours. Une corrective ou une préventive non réalisée ne repousse pas l'échéance.
- Ce classeur n'est pas une GMAO.
- Démonstration : 3 équipements, 1 en retard, 1 à planifier sous 30 jours, 1 à jour, 4 interventions, 5 heures, 0 doublon et 0 fiche à compléter.

## Offres affichées sur le site

Les tarifs ci-dessous sont des prix de lancement affichés pour un besoin simple et un périmètre défini. Les offres sont des créations à la demande, pas des fichiers immédiatement téléchargeables. Le contenu, le format, la faisabilité et le prix doivent être confirmés avant toute réalisation.

| Offre | Prix de lancement affiché |
|---|---:|
| Tableau simple | 15 € |
| Suivi de stock | 20 € |
| Registre d'interventions | 25 € |
| Suivi de maintenance | 25 € |
| Tableau de bord | Dès 40 € |
| Besoin spécifique | Sur devis |

Le suivi de stock, le registre d'interventions et le suivi de maintenance sont présentés comme prototypes en préparation et non disponibles à la livraison tant que les contrôles restants ne sont pas terminés. Les montants correspondants sont indicatifs et ne signifient pas que ces produits sont commandables.

## Prospection nationale

Le fichier `suivi-prospection.csv` contient 46 entreprises distinctes dans 18 territoires (13 régions métropolitaines et 5 DROM). Il comporte 17 colonnes, une URL source par entreprise, 33 e-mails professionnels publics et 44 entreprises disposant d'au moins un numéro de téléphone publié. Le contrôle structurel du 01/12/2026 confirme : 46 entreprises distinctes, 17 colonnes, une URL source par ligne, aucune ligne mal formée, aucun doublon, aucun besoin marqué confirmé et aucun contact marqué comme effectué.

Les dates de recherche vont du 05/11 au 29/11/2026. Quatre pistes supplémentaires (Anthony OLIVEIRA, Aquitaine Plomberie 3 Étoiles, APSC Azur Plomberie Sanitaire et Chauffage, I.D.PLOMBERIE) ont été ajoutées le 18/11 à partir de leurs pages officielles ; deux pages consultées portent des dates anciennes et doivent être revalidées avant toute démarche. Deux pistes supplémentaires (RS Chauffage, Grand Est ; Aquitaine Energies Plomberie, Nouvelle-Aquitaine) ont été vérifiées le 19/11 sur leurs pages officielles. Une piste V.I.C. Plomberie (Dijon, Bourgogne-Franche-Comté) a été ajoutée le 20/11 à partir de son site officiel ; deux adresses différentes figurent sur ses pages et restent à confirmer. Voir [les sources et réserves](premiers-prospects.md) le [contrôle de prospection du 19 novembre](controle-prospection-19-nov-2026.md) et le [contrôle de prospection du 20 novembre](controle-prospection-20-nov-2026.md). Une piste AÏDIYO (Guadeloupe) a été ajoutée le 21/11 à partir des mentions légales, de la page Contact et de l’accueil officiels ; les prestations d’entretien préventif pour professionnels sont publiées, mais aucun besoin de tableur n’est confirmé. Le 22/11, trois pistes ont été ajoutées à partir de sites officiels : E.T.C Normandie (Normandie, téléphone public sans e-mail direct relevé), Occitanie Sports Loisirs (Occitanie, e-mail et téléphone publics) et Winovatio (PACA, e-mail et téléphone publics). Leurs activités de maintenance sont publiées, mais aucun besoin de tableur n’est confirmé. Le 23/11, quatre pistes existantes (AÏDIYO en Guadeloupe, E.T.C Normandie, Occitanie Sports Loisirs et Winovatio) ont été revalidées sur leurs pages officielles : coordonnées générales et activités publiées confirmées, aucun besoin de tableur confirmé, aucun contact effectué. Le 24/11, Liagre Plomberie (Hauts-de-France) et S.M.T — Salazienne de Maintenances et Techniques (La Réunion) ont été ajoutées après consultation de leurs sites officiels ; coordonnées professionnelles publiées, besoin de tableur inconnu, aucun contact effectué. Pour Winovatio, contact@winovatio.fr figure sur l’accueil et dg@winovatio.com dans les mentions légales ; pour E.T.C Normandie, aucun e-mail direct n’a été relevé sur la page Contact. Le 26/11, Le Breton - Basselot (Bretagne) et CPC Services (Centre-Val de Loire) ont été ajoutées depuis leurs pages Professionnel/Contact officielles : e-mails et téléphones publiés, activité décrite, besoin de tableur inconnu et aucun contact effectué. Le contrôle du 17/11 est structurel et ne revalide pas individuellement chaque coordonnée. Avant toute démarche, vérifier à nouveau la page officielle, le rôle du destinataire, le canal approprié et toute opposition. Ne jamais utiliser un numéro d'urgence ou de dépannage comme canal commercial.

- [Liste nationale des prospects et sources](premiers-prospects.md)
- [Contrôle de prospection du 20 novembre](controle-prospection-20-nov-2026.md)
- [Contrôle des impressions du 21 novembre](controle-impression-classeurs-21-nov-2026.md)
- [Contrôle du site public du 21 novembre](controle-site-21-nov-2026.md)
- [Contrôle de prospection du 21 novembre](controle-prospection-21-nov-2026.md)
- [Contrôle de prospection du 22 novembre](controle-prospection-22-nov-2026.md)
- [Contrôle du site du 22 novembre](controle-site-22-nov-2026.md)
- [Contrôle de l'exemple Tableau simple du 22 novembre](controle-tableau-simple-22-nov-2026.md)
- [Contrôle de prospection du 24 novembre](controle-prospection-24-nov-2026.md)
- [Contrôle partiel du Tableau simple du 24 novembre](controle-tableau-simple-24-nov-2026.md)
- [Correction de la zone d'impression du Tableau simple v1.1 — 25 novembre](controle-tableau-simple-25-nov-2026.md)
- [Contrôle de clarté du site public — 25 novembre](controle-site-25-nov-2026.md)
- [Contrôle de prospection du 26 novembre](controle-prospection-26-nov-2026.md)
- [Contrôle de prospection du 29 novembre](controle-prospection-29-nov-2026.md)
- [Contrôle technique du Tableau simple du 29 novembre](controle-tableau-simple-29-nov-2026.md)
- [Contrôle technique du Tableau simple v1.1.1 du 1er décembre](controle-tableau-simple-01-dec-2026.md)
- [Contrôle du projet du 1er décembre](controle-projet-01-dec-2026.md)
- [Segmentation nationale du 1er décembre](segmentation-prospection-nationale-01-dec-2026.md)
- [Contrôle du site public du 29 novembre](controle-site-29-nov-2026.md)
- [Contrôle du site public du 26 novembre](controle-site-26-nov-2026.md)
- [Guide de recette externe du Tableau simple](guide-recette-externe-tableau-simple.md)
- [Plan de recette du Tableau simple](plan-recette-acceptation-ods.md)
- [Contrôle du site du 24 novembre](controle-site-24-nov-2026.md)
- [Contrôle et publication de l'aperçu Tableau simple du 23 novembre](controle-exemple-public-23-nov-2026.md)
- [Aperçu PDF du suivi des demandes](exemples/suivi-demandes-apercu.pdf)
- [Suivi de prospection CSV](suivi-prospection.csv)
- [Grille de qualification nationale](grille-qualification-prospects-nationale.md)

## Documents de travail

- [Cahier des charges du stock](modele-suivi-stock-specification.md)
- [Cahier des charges du registre d'interventions](modele-registre-interventions-specification.md)
- [Cahier des charges du suivi de maintenance](modele-suivi-maintenance-specification.md)
- [Grille de contrôle qualité des tableurs](grille-controle-qualite-tableurs.md)
- [Fiche de cadrage client](fiche-cadrage-client.md)
- [Plan de développement](plan-de-developpement.md)
- [Brouillons de mentions légales et confidentialité](brouillon-mentions-legales-confidentialite.md)

Le 22/11/2026, un exemple local de l'offre « Tableau simple » a été créé en démonstration et en version vierge : suivi de demandes sur 50 lignes, listes de priorité/statut, filtres et guide. Les propriétés de validation ont été inspectées via LibreOffice Calc ; le test visuel au clic, Excel et la personnalisation à partir d'un besoin réel restent à faire. Les classeurs ODS ne sont pas publiés dans le dépôt. Le 23/11/2026, un aperçu PDF de présentation d'une page A4 paysage a été créé à partir des six lignes fictives du classeur puis publié dans `exemples/suivi-demandes-apercu.pdf`. Il montre les champs, listes, filtres et limites de l'offre ; il ne remplace pas le classeur ODS et ne constitue pas une validation interactive. Le 24/11/2026, le Tableau simple (démonstration et version vierge) a été ouvert, sauvegardé sur copie puis rouvert avec LibreOffice Calc 25.2.3.2 via UNO : feuilles présentes, 50 lignes prévues, six demandes fictives dans la démonstration et aucune dans la version vierge, validations Priorité/Statut présentes sur la première et dernière ligne et conservées après réouverture, validation conservée après copie temporaire. Les PDF exportés depuis Calc ont été inspectés (2 pages pour la démonstration, 3 pour la version vierge). La plage de filtre est déclarée dans le XML ODS, mais les menus n'ont pas été testés au clic. Les saisies interdites, le tri, le copier-coller manuel, le test extérieur, Excel et l'impression physique restent à faire ; le produit n'est pas déclaré prêt à la vente. Voir le [contrôle partiel du 24 novembre](controle-tableau-simple-24-nov-2026.md).

## Points bloquants

- Les tests interactifs dans l'interface de LibreOffice Calc et un test utilisateur extérieur restent à faire.
- Excel n'a pas été testé.
- Les doublons sont détectés, mais pas bloqués.
- Les mentions légales et la politique de confidentialité ne sont pas publiées : les informations exactes de l'exploitant et les vérifications nécessaires manquent. Ne pas inventer ni publier de coordonnées juridiques.
- Les binaires ODS ne sont pas publiés dans le dépôt public. Seul le catalogue PDF informatif est publié.

## Garde-fous

- Aucun e-mail commercial, appel ou formulaire envoyé.
- Aucune dépense engagée.
- Aucun engagement juridique pris.
- Les exemples de tableurs sont fictifs.
- Aucun besoin de prospect n'est présenté comme confirmé sans preuve.


Le 25/11/2026, la recette PDF du Tableau simple a révélé que la version vierge n'imprimait que 20 des 50 lignes prévues. La plage d'impression a été corrigée sur une copie en A1:I54 ; les deux exports ont été régénérés. Le PDF vierge comporte toujours trois pages au total : une page de guide puis deux pages de tableau, chacune présentant 25 lignes. Les deux ODS conservent 100 cellules validées, deux règles de validation et une plage de filtre déclarée. Les interactions à la souris et les autres essais listés dans le plan de recette restent non exécutés. Voir le [rapport du 25 novembre](controle-tableau-simple-25-nov-2026.md).


Le 27/11/2026, SANCYTI (La Chevrolière, Pays de la Loire) a été ajouté après consultation de sa page Contact et de son site officiels : contact@sancyti.fr et 06 37 40 33 51 sont publiés ; l'activité de plomberie, chauffage, climatisation et ventilation ainsi que la clientèle de particuliers et professionnels sont décrites. Le besoin de tableur, la taille, les outils internes et le rôle du destinataire restent inconnus. La base atteint 43 entreprises, 30 e-mails publics et 41 téléphones publics ; aucun besoin n'est confirmé et aucun contact n'a été effectué. Voir le [rapport du 27 novembre](controle-projet-27-nov-2026.md).


Le 27/11/2026, le pack de travail Tableau simple v1.1 (archive locale du 25/11, non publiée dans le dépôt) a été contrôlé à nouveau sans modification des originaux : intégrité ZIP valide, deux fichiers ODS ouvrables et convertibles en PDF avec LibreOffice en mode sans interface, trois feuilles (Guide, Suivi, Listes) par fichier, deux définitions de validation et 100 références de cellules validées par fichier. Les plages d'impression observées sont Guide A1:F12 et Suivi A1:I12 pour la démonstration, Guide A1:F12 et Suivi A1:I54 pour le vierge. Les exports obtenus comportent respectivement 2 et 3 pages A4. Ces contrôles structurels et de conversion ne remplacent pas les tests interactifs au clic, les saisies interdites, le test utilisateur extérieur, Excel ou l'impression physique.

- [Contrôle du projet et de la prospection du 27 novembre](controle-projet-27-nov-2026.md)


## Mise à jour du 28 novembre 2026

Le site et le dépôt ont été relus. La page `catalogue.html` devient la référence actualisée ; le PDF du 25/11 reste une version antérieure archivée. La description du Tableau simple a été clarifiée : les filtres, listes déroulantes et autres fonctions interactives ne sont inclus que si leur fonctionnement est validé dans le logiciel et la version retenus. Le prix de lancement affiché de 15 € est un repère pour un besoin simple ; le prix final, le format et les fonctions retenues sont confirmés par écrit avant réalisation. Le périmètre de correction éventuel est défini avant réalisation.

Le contrôle structurel du CSV du 28/11 retrouve 43 entreprises distinctes, 17 colonnes, 43 URL sources, 30 e-mails publics, 41 téléphones publics et 18 territoires. Aucun besoin n'est marqué confirmé et aucun contact n'est marqué effectué. Une segmentation par activités publiées, avec catégories qui se chevauchent et sans inférence de besoin, est disponible dans [segmentation-prospection-nationale-28-nov-2026.md](segmentation-prospection-nationale-28-nov-2026.md). Voir le [rapport du 28 novembre](controle-projet-28-nov-2026.md).


## Mise à jour du 27 décembre 2026

Le dépôt public est actif sur `main` et les permissions de lecture/écriture sont disponibles pour la connexion utilisée. Le dernier historique consulté avant cette mise à jour date du 26/12/2026 (dernier commit observé : `b2291ca258dce80c4078530b3f909a71f3ea81f3`). Le contrôle du site public par lecture web indépendante confirme que l'accueil et le catalogue sont accessibles ; leurs en-têtes HTTP `Last-Modified` indiquent le 26/12/2026 à 18:18:35 UTC pour l'accueil et 18:18:33 UTC pour le catalogue. Le catalogue public reste la version du 24/12/2026, cohérente avec `catalogue.html` sur `main`. Les URLs publiques ont répondu à la lecture indépendante le 27/12/2026 ; l'outil web standard a toutefois échoué à les ouvrir directement.

Une grille de recette utilisateur a été ajoutée dans [modeles/RECETTE_UTILISATEUR_stock_v0.2.md](modeles/RECETTE_UTILISATEUR_stock_v0.2.md). Il s'agit d'un plan de test à exécuter, pas d'une recette réussie. Elle couvre ouverture, saisies, doublons, mouvements, stock négatif, références inconnues, tris, filtres, collages, sauvegarde/réouverture et export XLSX. Le classeur de stock v0.2 reste un prototype non validé pour livraison.

Une piste professionnelle supplémentaire a été ajoutée le 27/12 : Entreprise Patrice Mercier, Ancenis-Saint-Géréon (Pays de la Loire). Le site officiel publie le téléphone 02 40 83 18 88, son adresse et des activités de plomberie, chauffage, climatisation, électricité, ventilation et maintenance. Aucun e-mail exploitable n'a été extrait de la page Contact ; aucun n'a été deviné. Le besoin de tableur est inconnu et aucun contact n'a été effectué. Voir [la fiche de qualification](qualification-prospects-national-27-dec-2026.md) et `suivi-prospection.csv`.
