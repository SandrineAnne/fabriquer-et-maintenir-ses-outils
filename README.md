# Fabriquer et maintenir ses outils maison — deux skills Claude

<p align="center">
<a href="https://sandrineanne.github.io/reprendre/#fabriquer"><img src="https://sandrineanne.github.io/images/boutons/methode.png" width="200" alt="Voir la méthode, pas à pas"></a>
<a href="https://sandrineanne.github.io/mettre-a-jour/#autres"><img src="https://sandrineanne.github.io/images/boutons/mettre-a-jour.png" width="200" alt="Mettre à jour, pas à pas, sans rien casser"></a>
<a href="https://sandrineanne.github.io/ecrire/?outil=methode"><img src="https://sandrineanne.github.io/images/boutons/aide.png" width="200" alt="Poser une question sur une carte postale"></a>
</p>

<p align="center"><b>Première visite ici ?</b> Rien à comprendre, rien à casser, pas de compte à créer. <a href="https://sandrineanne.github.io/premiere-visite/">GitHub, en deux minutes</a></p>

**Version 0.10.0 · utilisée chaque jour, améliorée avec vos retours.**

> 🟢 **Utilisable dès maintenant.** La méthode sert chaque jour au Département du Loiret, où elle est née (il va bien, merci). Cette version publique y ajoute les repères de l'ANSSI, sans label ni certification. [Ce qui n'a pas encore été essayé](#ce-qui-nest-pas-encore-fait) est écrit.
>
> Un défaut, une idée ? [Écrire une carte postale](https://sandrineanne.github.io/ecrire/?outil=methode), sans compte, ou [ouvrir un ticket](https://github.com/SandrineAnne/fabriquer-et-maintenir-ses-outils/issues) (compte GitHub gratuit nécessaire). Le 17 novembre 2026, des défauts signalés le matin [étaient corrigés avant midi](https://github.com/SandrineAnne/fabriquer-et-maintenir-ses-outils/releases/tag/V0.1.1).
>
> **DSI, OPSN, intercommunalité ?** [Comment s'en servir, l'installer, l'adapter à sa collectivité](https://sandrineanne.github.io/reprendre/#fabriquer).

Avec Claude, un agent peut fabriquer lui-même, en quelques heures, l’outil dont son service a besoin. Entretenir cet outil dure des années. Ces deux skills génériques encadrent les deux temps, pour toute collectivité ou administration qui veut laisser ses agents créer sans renoncer à la sûreté. Elles sont nées d’un premier usage au Département du Loiret ; nous les partageons pour que d’autres les essaient et nous aident à les améliorer.

<p align="center">
  <img src="docs/images/fabrique-outils.png" alt="Affiche : fabriquer ses outils maison avec l’IA, du besoin à la livraison, avec ce que le contrôle vérifie" width="49%">
  <img src="docs/images/entretien-outils.png" alt="Affiche : maintenir ses outils maison, un outil naît en quelques heures et vit des années" width="49%">
</p>

| Skill | À quoi elle sert |
|---|---|
| [`fabrique-outils`](skills/fabrique-outils) | Fabriquer un outil : questions en mots simples, fiche d’une page validée avant de coder, tutoriel et assistant « Une question ? » intégrés, contrôle automatique, revue de sécurité des outils durables, paquet d’installation pour la DSI |
| [`entretien-outils`](skills/entretien-outils) | L’entretenir : dépannage, évolution, reprise d’un outil sans dossier, veille, revue annuelle du parc, assistant du support pour la DSI |

Un même dossier suit chaque outil de la fabrication à l’entretien.

## Les principes

- **Libérer la création, cadrer sans freiner.** Le socle de sûreté s’applique toujours, même à un brouillon : aucun secret dans le code, aucune donnée réelle de personne, aucun appel vers Internet non déclaré, aucun code dangereux, aucune écriture dans les fichiers du poste. Le reste (documentation, tests, composants à jour) n’est exigé que lorsque l’outil est installé pour d’autres.
- **Accessible, même petit.** Tout outil partagé est construit pour être utilisable par une personne handicapée (clavier, lecteur d’écran, contrastes, zoom), et affiche « Accessibilité : non conforme » tant qu’aucun audit RGAA ne dit mieux : c’est ce que demande la loi, y compris pour les outils internes.
- **Aidé sans être dérangé.** Le tutoriel ne s’ouvre seul qu’à la première utilisation ; ensuite un bouton. Quand c’est utile, un assistant « Une question ? » répond avec les mots de l’agent et montre l’endroit sur l’écran : 100 % local, sans IA, rien ne quitte le poste.
- **Le support répond seul.** Chaque outil durable a sa fiche du support ; un assistant du support 100 % local, de la même famille que celui des agents, les rassemble pour la DSI avec le dossier de fabrication de chaque outil (règles, versions, exploitation, incidents) et se met à jour à chaque version.
- **Rien n’est écrit sur le poste.** Un outil ne modifie, n’écrase ni ne supprime jamais un fichier du poste de l’agent : il ne crée que de nouveaux fichiers, à sa demande. Claude non plus : il fabrique dans son espace et livre des fichiers à télécharger. Les serveurs ne sont pas concernés.
- **Une revue de sécurité quand elle est utile.** Pour un outil durable, Claude lit le code comme un attaquant (méthode adaptée de la commande `/security-review` de Claude Code), contre-examine chaque constat et ne garde que les failles sûres, corrigées avec un test. Le contrôle refuse le paquet tant que la revue ne porte pas sur la version livrée. Pas en voie courte : le socle de sûreté y suffit.
- **Intransigeant pour les serveurs, léger pour le reste.** Un outil sur serveur ne va pas en production sans un « feu vert » : neuf vérifications faites et signées par des personnes, jamais par Claude (relecture du code critique, droits essayés avec deux comptes, double facteur, coupure d’urgence, restauration, sorties réseau bloquées, journal, composants, avis de la cybersécurité). La connexion n’est jamais codée par l’IA. Au moindre soupçon d’attaque, un playbook coupe l’outil sans rien effacer. Un fichier HTML, un outil jetable ou partagé n’a rien de plus à faire.
- **« Aucune faille trouvée » se prouve.** Pour un outil sur serveur, la revue de sécurité liste chaque adresse de l’application, avec qui peut l’appeler et la ligne qui refuse ; le contrôle compare avec le code et refuse le paquet s’il en manque. Les droits s’essaient sur toute la vie d’une fiche : lire, modifier, supprimer, télécharger, partager, exporter, puis réessayer après le retrait du droit.
- **Claude ne se laisse pas donner d’ordres par un fichier.** Un journal, un vieux dossier ou une page web peut contenir une phrase cachée destinée à l’IA. Avant de lire un contenu écrit par quelqu’un d’autre, un script repère les pièges courants, sans jamais les recopier ; rien n’en est exécuté avant, et rien n’est envoyé, publié ou installé sans un accord donné dans la conversation. Aucun filtre n’étant sûr à cent pour cent, la vraie protection reste votre accord et le moins de connecteurs possible.
- **Aligné sur les repères de l’ANSSI, sans alourdir.** Comptes, droits, journal, configuration du serveur : les mesures des fiches « ReCyF en pratique » qui touchent un outil maison sont reprises selon son format. Pour un outil qui utilise une IA, le guide de l’ANSSI sur les IA qui répondent à partir de documents est repris aussi : une consigne cachée dans un document ne doit rien pouvoir déclencher, et un essai le vérifie. Rien de plus pour un simple fichier HTML. Ce n’est ni une certification ni une preuve de conformité.
- **Zéro régression.** Modifier, jamais réécrire : ce qui disparaît sans être annoncé est refusé ; sorties de référence, dates limites et barèmes datés sont vérifiés ; les données sont sauvegardées avant chaque mise à jour et le retour arrière les remet.
- **La méthode suit le risque, pas la durée.** Un curseur à quatre niveaux : jetable, partagé, durable, avis d’abord.
- **L’entretien suit ce que coûte une panne.** Trois classes d’outils, un mode dégradé pour les outils essentiels, une journée d’entretien par an.
- **Claude prépare, une personne habilitée exécute** en production.

## Essayer les skills

1. Lire [`docs/adapter-a-votre-collectivite.md`](docs/adapter-a-votre-collectivite.md) et remplir `skills/fabrique-outils/references/environnement-collectivite.md`.
2. Installer les deux skills ensemble : `entretien-outils` va chercher les gabarits et le contrôle dans `fabrique-outils`.
3. Fabriquer les paquets : un fichier `.skill` par dossier de `skills/` (archive zip du dossier), ou les télécharger depuis la page des versions du dépôt.
4. Les ajouter à Claude comme skills (claude.ai ou Claude Cowork), selon la documentation d’Anthropic sur les skills.
5. Lancer les essais automatiques (Python 3.10+, bibliothèque standard ; Node.js facultatif) :

```bash
python3 skills/fabrique-outils/scripts/autotest_fabrique.py
python3 skills/fabrique-outils/scripts/autotest_surete.py
python3 skills/entretien-outils/scripts/autotest_entretien.py
# facultatif : navigateur (pip install playwright && playwright install chromium) et playbooks (pip install ansible-core)
python3 skills/fabrique-outils/scripts/test_prise_en_main.py skills/fabrique-outils/assets/prise-en-main/exemple.html \
        --questions skills/fabrique-outils/assets/prise-en-main/exemple-questions.md
python3 skills/fabrique-outils/scripts/essai_playbooks.py
```

## Ce que le contrôle automatique garantit, et ce qu’il ne garantit pas

Le contrôle lit tout ce qui part dans le paquet et refuse les défauts qu’il connaît : secret, donnée réelle de personne, adresse non déclarée, code dangereux, et les défauts d’accessibilité qui se lisent dans le code (image sans texte de remplacement, champ sans étiquette, bouton sans nom, mention absente). Il ne vérifie ni les contrastes, ni l’usage au clavier, ni le lecteur d’écran : un test de cinq minutes est demandé avant chaque livraison, et seul un audit établit la conformité au RGAA. Il ne prouve pas leur absence : un code qui cache ce qu’il fait peut lui échapper. Pour un fichier HTML, une balise de sécurité fait bloquer par le navigateur tout appel hors de la liste déclarée ; pour une application sur serveur, c’est à la DSI de bloquer les sorties ; le playbook de contrôle vérifie que c’est fait. Le contrôle ne remplace ni la relecture, ni l’avis de la cybersécurité.

Il compare aussi chaque version à la précédente : un test, une règle ou une réponse qui disparaît sans être annoncé, une sortie de référence modifiée en silence, un barème périmé ou des dates sans tests aux bornes font refuser le paquet.

Les contournements connus sont rejoués par `autotest_surete.py`. Vous en trouvez un autre ? Écrivez-nous selon [`SECURITY.md`](SECURITY.md) : il deviendra un essai.

## Ce qui n’est pas encore fait

La méthode sert chaque jour, mais tout n’a pas été essayé, et nous le disons franchement :

- les skills n’ont pas encore été éprouvées sur un vrai incident ;
- les playbooks de déploiement ont été essayés sur un vrai Docker par un contributeur : quatre des six défauts relevés sont corrigés (santé du conteneur, retour arrière, rechargement de nginx, propriétaire du dossier des données), les autres restent à faire (ticket n° 4) ; la sauvegarde avant mise à jour, `playbook_retour.yaml`, la coupure d’urgence (`playbook_isoler.yaml`) et le durcissement de la 0.8.0 ne sont essayés qu’à blanc ;
- les cas d’essai du comportement de Claude (`evals/evals.json`) n’ont pas encore été joués (`fiche_essais_claude.py` prépare la fiche) ;
- l’assistant « Une question ? » et l’assistant du support ne savent que ce qui est écrit pour eux ;
- la grille de vigilance est un modèle vide : chaque collectivité la remplit avec sa cybersécurité ;
- le contenu est en français et pensé pour une collectivité française.

## Contribuer

Vos retours d’essai nous intéressent autant que vos corrections : voir [`CONTRIBUTING.md`](CONTRIBUTING.md). Pour une question de sécurité, voir [`SECURITY.md`](SECURITY.md).

## Licence

[EUPL 1.2](LICENSE), licence européenne avec obligation de réciprocité, inscrite parmi les licences que l’administration peut utiliser pour ses logiciels (code des relations entre le public et l’administration, art. D323-2-1). Une amélioration diffusée profite à tous.

Titulaire des droits : Département du Loiret (code de la propriété intellectuelle, art. L113-9). Ce dépôt est publié avec son accord, qui seul permet de concéder la licence.

Aucune garantie, aucun support n’est promis : ces skills sont partagées en l’état, dans un esprit de partage entre collectivités.
