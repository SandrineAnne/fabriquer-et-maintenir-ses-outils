# Feu vert de production — {{TITRE}}

Neuf vérifications faites par des personnes, sur le serveur de test, avant d'ouvrir l'outil à ses utilisateurs. Claude prépare et explique ; il ne signe aucune ligne. Tant qu'il en manque une, le contrôle affiche « serveur de test seulement ». Méthode : `references/defense-serveur.md` de la skill de fabrication.

- Version validée : à faire
- Ouverture : interne

| N° | Vérification | Fait le | Par (fonction) | Preuve, ou raison d'un « sans objet » |
|---|---|---|---|---|
| FV-1 | **Relecture humaine** du code critique : connexion, droits, chiffrement, données de personnes, fichiers déposés. Par une personne qui sait lire le code et ne l'a pas fabriqué | à faire | à faire | à faire |
| FV-2 | **Droits** essayés avec deux comptes différents : chacun ne voit, ne modifie, ne supprime, ne partage et n'exporte que ce qui lui revient, pièces jointes comprises, même en changeant un numéro dans l'adresse ; puis **retirer un droit et réessayer tout de suite**, session encore ouverte et ancien lien gardé | à faire | à faire | à faire |
| FV-3 | **Double facteur** actif : administrateurs, comptes extérieurs, accès à des données de personnes | à faire | à faire | à faire |
| FV-4 | **Coupure d'urgence** essayée (`playbook_isoler.yaml`), puis reprise ; les personnes qui peuvent la lancer sont connues, week-end compris | à faire | à faire | à faire |
| FV-5 | **Restauration** essayée à partir d'une copie gardée hors du serveur, qu'un attaquant du serveur ne pourrait pas effacer | à faire | à faire | à faire |
| FV-6 | **Sorties réseau** bloquées, sauf les hôtes de `reseau-autorise.txt` (`playbook_check.yaml` le vérifie) | à faire | à faire | à faire |
| FV-7 | **Journal** envoyé hors du serveur, gardé au moins 6 mois ; seuils d'alerte et de blocage de la SPEC réglés et essayés | à faire | à faire | à faire |
| FV-8 | **Composants** : aucune faille connue ce jour (`pip-audit`, `npm audit`, analyse de l'image) ; image figée par son empreinte `@sha256` | à faire | à faire | à faire |
| FV-9 | **Avis de l'équipe cybersécurité**, homologation comprise ; audit ou test d'intrusion si l'outil est ouvert à l'extérieur | à faire | à faire | à faire |

« sans objet » n'est admis que pour FV-2 et FV-3 (outil sans compte ni donnée de personne), avec la raison. Une vérification vaut un an ; FV-1, FV-8 et la version validée sont à refaire à chaque version.
