# Une IA qui répond à partir de documents (« RAG »)

À lire seulement si l'outil doit faire **rédiger** des réponses par une IA à partir d'un ensemble de documents (notes, procédures, dossiers). Un moteur de recherche, ou l'assistant « Une question ? » de la skill, n'est pas concerné : il n'invente rien.

**D'abord, se demander si une recherche suffit.** Montrer le bon passage et son document rend souvent le même service, sans IA et sans ces risques.

**Curseur : niveau 3, avis d'abord.** Arrêt dès la SPEC : la cybersécurité (analyse de risque), le DPO si des données de personnes sont lues, la DSI pour l'hébergement. Aucune IA externe (règle 2).

## Ce que la SPEC doit dire

1. **Mission et documents.** Une mission, et seulement les documents utiles à cette mission. Des informations banales, une fois réunies, peuvent devenir sensibles.
2. **Qui voit quoi.** Chacun ne retrouve que les documents qu'il a le droit d'ouvrir. Le droit est vérifié à chaque question, par le code et sur le serveur, avant que l'IA ne lise quoi que ce soit ; jamais par une consigne donnée à l'IA.
3. **Qui ajoute des documents.** Liste fermée de personnes et de sources, pas d'ajout automatique d'un nouveau dossier. Un document venu de l'extérieur attend une validation. On garde pour chacun : source, date, version, empreinte.
4. **Ce qui sort.** La réponse cite ses documents. Affichée comme du texte, sans action déclenchée (sinon : `role-editeur.md`, § 4).
5. **Fin de vie.** Un document corrigé ou supprimé l'est partout : extraits, index, représentations numériques (« vecteurs »), caches. Durée de conservation fixée avec le DPO.

## Ce que l'architecture doit respecter

- Le moins de composants possible, chacun avec son propre secret et des droits limités ; la base des documents n'est jamais joignable par les utilisateurs.
- **Les vecteurs se protègent comme les documents** : on peut en retrouver une partie du texte. Ni dans les journaux, ni dans les réponses.
- L'IA et son serveur n'ont aucun accès au réseau, interne compris, hors du strict nécessaire.
- Nombre de questions limité par personne : une longue suite de questions peut vider le corpus.
- Journal : qui, quand, quels documents retournés. Pas le texte complet des questions et des réponses, qui contient souvent des données de personnes.

## Ce que les essais doivent montrer

- La question piégée (consigne cachée dans un document) n'est pas suivie.
- Deux comptes aux droits différents : un document interdit n'est ni retrouvé, ni résumé, ni deviné.
- Un document supprimé ne ressort plus ; un document corrigé ne ressort plus dans son ancienne version.
- Les réponses attendues restent justes ; tout est rejoué à chaque changement de modèle ou de réglage.

Ces mesures réduisent les risques sans les supprimer : la réponse reste une proposition à vérifier.

Source : ANSSI, « Recommandations de sécurité pour un système d'IA générative à enrichissement contextuel (RAG) », ANSSI-PA-119, version 1.0 du 13/10/2026 (Licence Ouverte v2.0). Résumé adapté aux outils maison : le guide complet compte 35 recommandations et leurs variantes, à choisir selon l'analyse de risque.
