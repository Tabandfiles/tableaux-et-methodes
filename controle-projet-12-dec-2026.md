# Contrôle du projet — 12 décembre 2026

## État vérifié dans le dépôt

Le dernier commit retrouvé par la recherche GitHub est `dbb727d1c62f5540bc2d644f3fa0d64329014678`. Le catalogue HTML actuellement présent dans `main` porte la date du 11/12/2026. Le README contient encore un résumé daté du 09/12/2026 : il ne reflète donc pas complètement l'état du catalogue.

Les fichiers `.github/workflows/pages.yml`, `.github/workflows/publish.yml` et `.nojekyll` ne sont pas présents aux chemins contrôlés. La recherche des exécutions Actions pour le commit `dbb727d1c62f5540bc2d644f3fa0d64329014678`, événement `push`, renvoie zéro exécution. Cela ne permet pas de conclure que Pages est désactivé : le site peut être publié depuis une branche ou une autre configuration.

La consultation HTTP du site public n'a pas pu être effectuée dans cet environnement (échec de résolution DNS vers `tabandfiles.github.io`). La version publique du site est donc **non vérifiée** ; aucune affirmation de synchronisation n'est faite.

## Catalogue et produit

Le catalogue décrit le Tableau simple comme « cadrage uniquement — prototype en validation ». Les premiers essais documentés du 02/12/2026 dans LibreOffice Calc 25.2.3.2 concernent les listes Priorité/Statut, le refus d'une valeur invalide, le filtre Priorité=Urgente et la copie d'une validation. Tri, filtres secondaires, collages de plages, dates, doublons, test indépendant, Excel et impression physique restent à effectuer. Aucun ODS n'est déclaré prêt à livrer.

Les autres familles (stock, interventions, maintenance) restent des prototypes en préparation selon le README existant ; elles ne sont pas présentées comme disponibles à la commande ou à la livraison.

## Prospection nationale

Le CSV contient 17 champs par enregistrement et des sources URL par entreprise. Il comprend des pistes dans plusieurs régions métropolitaines et DROM. Les coordonnées sont issues de collectes antérieures et ne sont pas revalidées individuellement le 12/12/2026. Aucun besoin de tableur n'est confirmé par la seule activité d'une entreprise. Aucun contact n'a été effectué pendant ce contrôle.

## Actions de cette session

- Création d'une fiche de cadrage réutilisable pour mieux définir les futurs tableurs avant chiffrage.
- Actualisation de la date du catalogue HTML, sans changement des prix, des états de disponibilité ni des périmètres.
- Ajout de ce rapport de contrôle.

## Prochaines priorités

1. Vérifier dans les paramètres GitHub le mode réel de publication Pages et identifier la branche/dossier source ou le workflow utilisé.
2. Dès que la résolution réseau est disponible, comparer le catalogue public avec le fichier du dépôt.
3. Exécuter les essais restants du Tableau simple dans Calc et consigner chaque résultat réel.
4. Revalider individuellement les coordonnées professionnelles sur les pages officielles avant toute utilisation.
5. Ne publier aucun classeur comme livrable tant que sa recette n'est pas terminée.

Aucun e-mail commercial envoyé, aucun appel effectué, aucune dépense engagée et aucun engagement juridique pris.
