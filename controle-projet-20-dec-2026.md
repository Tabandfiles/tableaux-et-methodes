# Contrôle du projet — 20 décembre 2026

## Contrôle du 20 décembre 2026 — classeur local v0.2

Le fichier `/mnt/data/Tableaux_Methodes_Suivi_Stock_v0.2.ods` existe dans l'espace de travail. Sa conversion ODS → XLSX par LibreOffice a réussi. Inspection du fichier converti :
- 3 feuilles : Articles, Mouvements, Lisez-moi ;
- Articles : en-tête + 500 lignes préparées, 13 colonnes, 2 validations et 2 règles conditionnelles ;
- Mouvements : en-tête + 1 000 lignes préparées, 7 colonnes et 3 validations ;
- formules de cumul des mouvements et de stock théorique présentes dans les lignes préparées.

Les tests normaux, négatifs et doublons précédemment documentés ont été exécutés le 19/12 sur des copies temporaires. Le contrôle du 20/12 est structurel et ne constitue pas une nouvelle recette fonctionnelle. Les manipulations au clic, le tri, les filtres, les collages, la sauvegarde/réouverture et le test indépendant restent à effectuer. Excel n'est pas certifié. Le binaire demeure local, non publié dans le dépôt et non téléchargeable publiquement.

Le catalogue a été mis à jour au 20/12/2026 : le suivi de stock est toujours indisponible à la commande et à la livraison, mais son état local v0.2 et ses contrôles automatisés sont décrits sans les présenter comme une validation finale.



## Dépôt et site public

La branche `main` a été inspectée directement. Le catalogue du dépôt était daté du 18/12/2026 ; il a été actualisé au 20/12/2026. Avant cette modification, les pages publiques accueil et catalogue étaient accessibles et le catalogue public affichait le 18/12/2026. La propagation de la modification du 20/12 reste à confirmer par une nouvelle lecture publique. Aucun workflow GitHub Actions `push` n'a été retourné pour le commit de référence antérieur ; le mode de publication Pages n'est pas identifié et n'a pas été modifié.

## Prospection nationale

Aucune nouvelle coordonnée ajoutée ou revalidée ce jour. Les pistes existantes ne constituent pas des besoins confirmés. Aucun contact n'a été effectué.

## Actions réalisées

1. Relecture du README, catalogue, guide stock et rapport précédent dans `main`.
2. Conversion réelle du fichier ODS v0.2 en XLSX par LibreOffice et inspection de la structure.
3. Mise à jour du catalogue pour distinguer l'existence du prototype local de sa disponibilité commerciale.
4. Actualisation du guide et du README.
5. Création du présent rapport.

## Prochaine priorité

1. Recette interactive du classeur v0.2 dans Calc : validations, erreurs, tri, filtres, copier-coller, sauvegarde et réouverture.
2. Rejouer les cas négatif et doublon dans une copie de test et conserver les résultats.
3. Faire réaliser un test indépendant.
4. Vérifier la propagation du catalogue sur GitHub Pages et identifier le mode de publication si le déploiement ne se fait pas.
5. Reprendre la qualification nationale uniquement avec des coordonnées de pages officielles et une date/source par entrée.

Aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée et aucun engagement juridique pris.
