# Revue de sécurité — {{TITRE}}

Méthode : `references/revue-securite.md` de la skill de fabrication. Deux passes : recherche, puis contre-examen de chaque constat ; seuls les constats sûrs (8/10 au moins), de gravité élevée ou moyenne, sont gardés. À refaire à chaque nouvelle version, sur les changements.

Réservée à la cellule, à la DSI et à l'équipe cybersécurité : elle peut décrire une faille. Elle ne quitte pas le dossier de l'outil.

- Version revue : À COMPLÉTER (la version de VERSION au moment de la revue)
- Date : À COMPLÉTER
- Périmètre : À COMPLÉTER (tout le code, ou les changements depuis la version x.y.z)
- Revue faite par : À COMPLÉTER (Claude, deux passes ; relecture humaine éventuelle)
- Résultat : À COMPLÉTER (aucun constat retenu, ou n constat(s) : n corrigé(s), n en exception)

## Constats

| N° | Fichier:ligne | Gravité | Catégorie | Ce qui ne va pas | Scénario d'exploitation | Correction | Statut |
|---|---|---|---|---|---|---|---|

Statut : « corrigé en x.y.z (test : tests/…) », « exception (docs/derogations.md) » ou « ouvert ». Un constat ouvert bloque la livraison.

<!-- serveur -->
## Ce qui a été examiné (outil sur serveur)

« Aucune faille trouvée » ne vaut que si l'on voit ce qui a été regardé. Une ligne par adresse de l'application ; le contrôle compare avec le code et signale celles qui manquent.

| Adresse | Qui peut l'appeler | Où est la ligne qui refuse (fichier:ligne) |
|---|---|---|
| À COMPLÉTER | À COMPLÉTER | À COMPLÉTER |

| Famille de failles | Ce qui a été regardé, ou « sans objet » et pourquoi |
|---|---|
| Droits, fiche par fiche | À COMPLÉTER |
| Droit retiré | À COMPLÉTER |
| Champs en trop | À COMPLÉTER |
| Aspiration | À COMPLÉTER |
| Adresses oubliées | À COMPLÉTER |
| Étapes sautées, double validation | À COMPLÉTER |
| Mémoire partagée | À COMPLÉTER |
| Entrées | À COMPLÉTER |
| Envoi forcé | À COMPLÉTER |
| Secrets et journaux | À COMPLÉTER |

## À creuser par la personne qui relit (outil sur serveur)

- À COMPLÉTER (constats notés 5 à 7 sur 10 : pas assez sûrs pour bloquer, trop sérieux pour se taire ; ou « aucun »)

<!-- /serveur -->
## Ce que la revue n'a pas couvert

- À COMPLÉTER (par exemple : bibliothèques embarquées non relues, configuration du serveur, règles du frontal)
