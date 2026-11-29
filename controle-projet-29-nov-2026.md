# Contrôle du projet — 29 novembre 2026

## État initial vérifié

- Dépôt public : [Tabandfiles/tableaux-et-methodes](https://github.com/Tabandfiles/tableaux-et-methodes), branche `main`.
- Dernier commit avant cette session : `476b19137353cce2cb00d21f4ce5257edc7692bd`, daté du 28/11/2026 à 18:22 UTC.
- Le site public, le catalogue HTML, le sitemap et le PDF d'exemple ont été récupérés le 29/11/2026. Les quatre ressources répondaient et le sitemap listait deux pages HTML.
- La page d'accueil présentait l'offre Tableau simple comme ouverte à la demande, mais ne disait pas aussi explicitement que le prototype ODS n'était pas disponible en téléchargement ni en livraison. Le catalogue le précisait déjà ; le message était donc harmonisé.

## Contrôle technique du Tableau simple v1.1

Les deux ODS du pack du 25/11/2026 ont été ouverts dans LibreOffice Calc 25.2.3.2, sauvegardés sur des copies temporaires, puis rouverts. Résultats : trois feuilles (`Guide`, `Suivi`, `Listes`) ; 50 lignes de saisie ; six demandes fictives dans la démonstration et aucune dans la version vierge ; 100 validations de type liste (50 cellules Priorité, 50 Statut) ; messages d'erreur activés sur les 100 cellules ; deux définitions de validation conservées après sauvegarde/réouverture ; une plage de filtre déclarée sur `Suivi.A4:I54` avec boutons de filtre déclarés. Aucun calcul n'est présent dans ce modèle simple.

Les PDF ont été réexportés depuis Calc : 2 pages pour la démonstration et 3 pour la version vierge. La page guide est en A4 portrait ; les pages du tableau sont en A4 paysage. Les pages de tableau ont été inspectées visuellement.

**Non validé :** choix réel dans les listes à la souris, blocage d'une valeur hors liste, filtres et tri à la souris, copier-coller manuel, test utilisateur extérieur, Excel et impression physique. Le prototype reste non livrable.

Pack local de contrôle : `Tableaux_Methodes_Tableau_Simple_Controle_29-11-2026.zip` (ODS sources, PDF réexportés, notice et rapport).

## Prospection nationale

Deux nouvelles entreprises ont été ajoutées après vérification de pages officielles :

- **Doussot Service Energie**, Dijon (Bourgogne-Franche-Comté) : `contact@doussot.fr`, numéro service devis `03 80 65 41 55`. Le site décrit entretien et dépannage en plomberie/chauffage/climatisation et des interventions auprès de particuliers et professionnels. [Page Contact](https://www.doussot.fr/contact).
- **AS Équipement Sportif**, Bourgbarré (Bretagne) : `contact@as-equipement.fr`, `02 99 05 10 78`. Le site indique six collaborateurs, une clientèle d'écoles, collectivités et clubs, et des prestations d'installation/maintenance après installation. [Contact](https://as-equipement.fr/contactez-nous/) · [Présentation](https://as-equipement.fr/qui-sommes-nous/).

Après ajout, le CSV contient 45 entreprises distinctes dans 18 territoires (13 régions métropolitaines et 5 DROM), 32 e-mails professionnels publics et 43 téléphones publics. Il conserve 17 colonnes, une URL source par ligne, aucun doublon et aucune ligne mal formée. Les deux nouvelles lignes indiquent `Besoin confirmé ? = Non - inconnu` et `Contact effectué ? = Non`.

Deux entreprises consultées n'ont pas été ajoutées : Sport Équipement présente déjà sur son site l'application WALTER avec QR codes et tableau de bord pour le suivi des équipements ; SPORTEST précise dans ses mentions légales que les informations de son site sont destinées à un usage personnel et non commercial. Ces vérifications servent à éviter des pistes mal qualifiées, pas à affirmer un besoin ou une opposition.

## Modifications publiées

- Base CSV et dossier des sources actualisés avec deux pistes nationales.
- README actualisé avec l'état du 29/11/2026.
- Page d'accueil et catalogue HTML harmonisés : prise de besoin = cadrage seulement ; prototype ODS non téléchargeable et non livrable avant validation interactive.
- Sitemap actualisé au 29/11/2026.

## Garde-fous

Aucun e-mail, appel ou formulaire commercial n'a été envoyé ou soumis. Aucune dépense et aucun engagement juridique. Aucun besoin supposé n'est marqué comme confirmé.
