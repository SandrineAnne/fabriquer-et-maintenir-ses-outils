# Défendre un outil sur serveur

À lire pour un outil du **format B**, et pour les accès d'un document Grist (dernière section). Un fichier HTML autonome n'est pas concerné. Tout ce qui est « exigé » ici est contrôlé par `fabriquer.py` ou par les playbooks.

## Ce contre quoi on se défend

- **La vitesse.** Le 21 décembre 2026, les services de l'État (C4, note CERTFR-2026-CTI-011) alertent sur des intrusions de masse menées avec des agents d'IA. Une faille de Microsoft a été attaquée treize heures et demie après son correctif. Une mise à jour « à la prochaine revue » arrive trop tard.
- **Le compte volé.** Le retour d'expérience de l'ANSSI sur les vols de données (octobre 2026 ; 196 incidents signalés en 2025, contre 130 en 2024) montre surtout des connexions normales, avec un vrai compte, et une application qui laisse tout aspirer.
- **Notre propre code.** Il est écrit par une IA. L'ANSSI demande de contrôler systématiquement ce code (guide ANSSI-PA-102, R30) et déconseille fortement de lui confier les parties critiques : chiffrement, droits d'accès, données sensibles (R31).

On raisonne donc ainsi : **un jour, un compte sera volé ou une faille exploitée. Que peut prendre l'attaquant, en combien de temps le voit-on, et comment coupe-t-on ?**

## Ce qui est exigé

| Sujet | Exigence | Vérifié par |
|---|---|---|
| **Connexion** | Jamais codée par Claude. Portail d'authentification ou annuaire, composant éprouvé et maintenu. Double facteur pour les administrateurs, les comptes extérieurs et l'accès à des données de personnes (clé d'accès « passkey » de préférence au code à usage unique) | contrôle (mots de passe gérés par l'outil : refusé), FV-3 |
| **Droits** | Refus par défaut : un compte sans groupe ne voit rien. Vérifiés sur le serveur, à chaque demande, **pour la fiche demandée** et pas seulement pour l'écran. Un essai par type de fiche et par opération (lire, modifier, supprimer, télécharger, partager, exporter) : un autre compte change le numéro dans l'adresse et reçoit un refus. Un essai de plus : **le droit vient d'être retiré**, la session est encore ouverte, et le refus est immédiat | contrôle (`test_droits_…` exigé, opérations manquantes signalées), FV-2 |
| **Volume** | La SPEC dit combien de fiches une personne consulte en une journée normale. Au-delà d'un seuil : alerte ; plus haut : blocage du compte (exemple de l'ANSSI : 40 dossiers par jour en usage normal, alerte à 50, blocage à 75). Listes par pages, jamais « tout renvoyer » ; export limité, tracé, réservé à un rôle | SPEC, FV-7 |
| **Débit** | Limité par adresse au frontal | contrôle (`limit_req`) |
| **Sessions** | Courtes (repère de la skill : 30 minutes sans activité, 10 heures au plus), fermées côté serveur à la déconnexion, renouvelées à la connexion ; cookies `HttpOnly`, `Secure`, `SameSite` | revue de sécurité |
| **Journal** | Date à la milliseconde en UTC, personne, adresse réelle, fiche ou ressource, action, résultat, taille de la réponse. Consultations comprises, réussies et refusées. Envoyé hors du serveur, gardé **au moins 6 mois** ; ni mot de passe, ni jeton, ni contenu des fiches | FV-7 |
| **Sorties réseau** | Bloquées, sauf `reseau-autorise.txt` : un outil compromis ne peut ni télécharger un programme, ni envoyer les données | `playbook_check.yaml`, FV-6 |
| **Conteneur** | Non root, lecture seule, sans capacités, mémoire et processus limités ; une exception s'écrit | contrôle (bloquant) |
| **Paquets** | Versions figées **avec empreintes**, un seul dépôt officiel, aucun programme lancé à l'installation (`--only-binary`, `--ignore-scripts`) ; nomenclature `build/sbom.cdx.json` | contrôle (bloquant) |
| **Sauvegarde** | Une copie hors du serveur, qu'un attaquant du serveur ne peut ni effacer ni chiffrer ; restauration essayée à partir de celle-là | FV-5 |
| **Coupure** | `playbook_isoler.yaml` coupe l'outil sans rien effacer. Essayé avant la production, puis chaque année ; l'outil a un mode dégradé si des agents en dépendent | contrôle, FV-4 |
| **Données d'essai** | Inventées, toujours ; serveur de test et production séparés, secrets différents | contrôle, relecture |

## Avant d'ajouter un paquet

Une IA peut proposer un paquet qui n'existe pas, et un pirate publier sous ce nom. Avant tout ajout, Claude vérifie sur le dépôt officiel : le nom exact, l'éditeur, l'ancienneté, l'activité, le nombre d'utilisateurs. Un doute, ou quelques lignes de code à la place : pas de paquet. Version publiée depuis au moins 14 jours, **sauf correctif d'une faille exploitée : tout de suite**. Les outils d'analyse sont figés de la même façon : eux aussi ont été piégés en 2026.

## Le feu vert de production (`docs/feu-vert.md`)

Le paquet se fabrique sans lui et va au **serveur de test**. La production demande neuf vérifications faites par des personnes ; `playbook_deploy.yaml` refuse `serveur=production` sans `feu_vert=<version>`. Claude prépare chaque vérification (que regarder, dans quels fichiers, avec quelles commandes) et **ne signe jamais**.

- **FV-1, relecture humaine** : donner au relecteur la liste courte des fichiers critiques, la revue de sécurité et sa rubrique « À creuser ». Si personne ne sait relire ce code, l'outil ne va pas en production : simplifier, passer par Grist ou un logiciel existant, ou faire auditer.
- **FV-9, avis de la cybersécurité** : l'homologation de sécurité s'impose aux administrations ; l'équipe cybersécurité dit si l'outil entre dans une homologation existante ou s'il lui en faut une. Outil ouvert à l'extérieur : audit ou test d'intrusion **avant** l'ouverture.

## Quand une faille est annoncée

Délais proposés par la skill, **à valider par la DSI** (l'ANSSI demande d'aller plus vite sans fixer de chiffre) :

| Situation | Outil joignable d'Internet | Outil interne |
|---|---|---|
| Faille critique **déjà exploitée** | Couper tout de suite, corriger, rouvrir | Corriger dans les 24 heures ; sinon couper |
| Faille critique, pas encore exploitée | 24 heures | 7 jours |
| Autre faille | 7 jours | Mise à jour mensuelle |

## Grist (format D)

- Partage nominatif ou par groupe ; **jamais d'accès public**, ni de lien « toute personne ayant le lien ».
- Règles d'accès essayées avec deux comptes (ou « Voir en tant que ») : lignes, colonnes, pièces jointes, téléchargement du document entier.
- Droit de télécharger ou de copier le document réservé aux propriétaires dès qu'il contient des données de personnes.
- Un widget personnalisé lit ce qu'on lui ouvre : code hébergé par la collectivité, accès « lecture de la table » plutôt que « document entier », jamais une adresse extérieure.

## Sources

ANSSI et C4, note CERTFR-2026-CTI-011 (21/12/2026) · ANSSI, retour d'expérience sur les vols de données applicatives (octobre 2026), diffusé par la CNIL · ANSSI, « Recommandations de sécurité pour un système d'IA générative », ANSSI-PA-102 (R30, R31) · ANSSI et BSI, « AI Coding Assistants » (octobre 2024) · ANSSI, « Recommandations pour la mise en œuvre d'un site web », ANSSI-PA-009 · fiches ReCyF (`socle-technique.md`, § 8). Les repères de la skill (durées de session, délais) sont signalés comme tels : ils n'engagent pas l'ANSSI.
