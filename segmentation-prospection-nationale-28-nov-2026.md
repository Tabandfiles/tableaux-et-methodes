# Segmentation de la prospection nationale — 28 novembre 2026

## Source et méthode

Analyse du fichier `suivi-prospection.csv` présent sur la branche `main`, contrôlé le 28/11/2026 : 43 entreprises distinctes, 17 colonnes, une URL source renseignée par ligne, 18 territoires (13 régions métropolitaines et 5 DROM), 30 e-mails professionnels publics et 41 entreprises avec téléphone public.

Les catégories ci-dessous sont des **étiquettes de recherche basées uniquement sur les activités publiées** dans les fiches. Elles se chevauchent : une entreprise peut apparaître dans plusieurs catégories. Elles ne décrivent ni un besoin exprimé, ni un intérêt commercial, ni une qualification de prospect.

## Répartition par activités publiées

| Catégorie d'activité publiée | Entreprises repérées | Interprétation autorisée |
|---|---:|---|
| Plomberie, chauffage, climatisation ou ventilation | 31 | Secteur d'activité mentionné sur le site ou la page officielle |
| Maintenance industrielle ou technique | 19 | Activité de maintenance, réparation, froid ou régulation publiée |
| Équipements sportifs ou loisirs (mots-clés explicites) | 3 | Activité sportive, aire de jeux ou loisirs explicitement mentionnée |
| Collectivités ou établissements (mots-clés explicites) | 3 | Clientèle ou établissement explicitement mentionné |
| Bâtiment, travaux ou rénovation | 14 | Activité de travaux, rénovation, électricité ou bâtiment publiée |

Les catégories se recoupent ; ne pas additionner leurs effectifs. Les mots-clés ont été resserrés pour ne pas classer automatiquement tout équipement technique comme équipement sportif.

## Répartition géographique actuelle

| Territoire | Entreprises |
|---|---:|
| Île-de-France | 2 |
| Hauts-de-France | 2 |
| Nouvelle-Aquitaine | 4 |
| Occitanie | 3 |
| Bretagne | 3 |
| Centre-Val de Loire | 3 |
| Bourgogne-Franche-Comté | 2 |
| Grand Est | 3 |
| Provence-Alpes-Côte d’Azur | 4 |
| Pays de la Loire | 3 |
| Corse | 2 |
| Normandie | 3 |
| Auvergne-Rhône-Alpes | 2 |
| Guadeloupe | 2 |
| Martinique | 1 |
| La Réunion | 2 |
| Guyane | 1 |
| Mayotte | 1 |
| **Total** | **43** |

## Questions de qualification à documenter avant toute proposition

1. Quel outil est actuellement utilisé pour suivre les demandes, interventions, stocks ou échéances ?
2. Le suivi est-il fait dans un tableur, un logiciel métier, un carnet, un formulaire ou plusieurs outils ?
3. Quel volume est réellement traité par mois et combien de personnes interviennent ?
4. Quelle tâche précise est répétitive, lente ou source d'erreur, si une telle difficulté existe ?
5. Le besoin concerne-t-il un simple registre, un calcul, un historique, une alerte ou une synthèse ?
6. Le destinataire est-il bien la personne chargée de choisir ou de gérer cet outil ?
7. Quel environnement est utilisé : LibreOffice Calc, Excel, autre logiciel ou aucun tableur ?
8. Un exemple fictif ou anonymisé peut-il suffire pour cadrer le besoin ?

## Règles de qualification

- Statut initial : **besoin inconnu**.
- Ne passer à « besoin confirmé » qu'après une expression explicite et documentée de l'entreprise ou de son représentant.
- Une activité de maintenance ne prouve pas l'absence ou l'insuffisance d'un logiciel métier.
- Une adresse e-mail ou un téléphone publié est un canal professionnel, pas une demande entrante ni une autorisation de conclure à l'intérêt.
- Avant toute démarche ultérieure, revalider la page source, la fonction du destinataire, le canal approprié et toute opposition.
- Ne jamais utiliser un numéro d'urgence ou de dépannage comme canal commercial.
- Aucun message n'a été envoyé, aucun appel effectué et aucun formulaire soumis dans le cadre de cette analyse.

## Prochaine étape

Requalifier individuellement un petit lot réparti entre plusieurs territoires en consultant les pages officielles et en recherchant uniquement des informations publiques sur les outils et processus réellement décrits. Si aucune information n'est publiée, conserver « inconnu » plutôt que d'inférer un besoin.


### Vérification des mots-clés sportifs

Les trois fiches dont l'activité publiée mentionne explicitement le sport, les loisirs, les aires de jeux ou des équipements sportifs sont : Occitanie Sports Loisirs (OSL), Winovatio et Le Breton - Basselot. Les trois fiches qui mentionnent explicitement une collectivité ou un établissement sont ETS Jumelle, Clean Plomberie et Occitanie Sports Loisirs (OSL). Ces étiquettes ne révèlent pas les outils internes ni un besoin de tableur.
