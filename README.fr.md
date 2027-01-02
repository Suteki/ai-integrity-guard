# AI Integrity Guard

[![Version 0.25.1](badges/fr/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Tests 457/457](badges/fr/total.svg)](#sécurité-et-transparence) [![Tests séparés 5/5](badges/fr/separate.svg)](#sécurité-et-transparence) [![Sécurité et confidentialité 8/8](badges/fr/checks.svg)](#sécurité-et-transparence) [![macOS Notarisé](badges/fr/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Rapports Signés](badges/fr/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[Contrôles du développeur et historique des versions](#sécurité-et-transparence)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Guide d’utilisation](https://suteki.github.io/ai-integrity-guard/0.25.1/fr/)** · [Télécharger pour Mac](https://github.com/Suteki/ai-integrity-guard/releases) · [Notes de version · 0.25.1](NOTES.fr.md)

**AI Integrity Guard** pour macOS suit les actions des agents de programmation IA et permet d’annuler les modifications indésirables apportées aux fichiers.

Guard peut enregistrer une snapshot locale de votre projet avant que l'agent ne soit lancé. Pendant que l'agent fonctionne, vous pouvez observer les fichiers qu'il modifie, les outils qu'il exécute et les lieux vers lesquels il se connecte. Comparez les différences entre une ou plusieurs sessions et restaurez uniquement les fichiers que vous avez sélectionnés.

Guard fonctionne seul. Associez-le à [Veil](https://github.com/Suteki/veil) pour surveiller les travaux sur une copie masquée de votre code.

[GateCheck](https://github.com/Suteki/gatecheck) vérifie les réglages de sécurité de macOS, le DNS et les dépôts Git sans rien modifier.

[Premier lancement](#installer-guard-et-vérifier-la-protection) · [Cas pratiques](#travailler-avec-des-agents) · [Essayer Moonpost](#gardez-la-route-annulez-le-changement-de-carburant) · [Veil + Guard](#utiliser-guard-avec-veil) · [CLI / MCP](#terminal-et-mcp)

![De Kiro et cinq ouvriers à deux fichiers sélectionnés et un enregistrement de rollback](media/fr/moonpost.gif)

*Moonpost, vol MP-07. Écrans réels de Guard avec des agents fictifs et du trafic. Le démo modifie cinq fichiers sur disque et effectue un retour en arrière de deux. Les valeurs de CPU, de quota et de token sont des exemples.*

Les données de Moonpost sont fictives, y compris les identifiants de session et de carte.

## Installer Guard et vérifier la protection

Pour changer la langue, ouvrez **Paramètres** et utilisez le menu globe situé en haut à droite.

1. Ouvrez le DMG signé et notarié pour Apple silicon sur macOS 14 ou ultérieur. Glissez **AI Integrity Guard** dans Applications et lancez-le depuis là-bas. Gardez une copie active en cours. Terminez les enregistrements avant de remplacer l’application.
2. Dans **Paramètres → Protection**, connectez votre client. Codex Desktop et CLI, Antigravity, Gemini CLI et Claude Code peuvent envoyer des hooks. Confirmez la confiance dans le client si demandé, puis démarrez une session fraîche. Pour un autre outil, utilisez **Exécution protégée** et sélectionnez sa commande.
3. Ouvrez **Health Check** et exécutez **Recovery Test** sur les fichiers jetables. Vérifiez le dossier du projet, la réserve de stockage et l'état de capture avant de dépendre d'un retour en arrière. Un hook connecté seul ne prouve pas l'existence d'un snapshot.

[Connexions des agents](media/fr/protection.png) · [Historique des sessions](media/fr/history.png) · [Activité en direct](media/fr/activity.png)

**Réglages → Protection → Protection automatique des agents**

La case est cochée à la première installation. Connecte chaque client séparément. Décoche-la pour suspendre les instantanés automatiques et le contrôle des adresses de ces clients. Guard demande confirmation avant de terminer les enregistrements actifs. À la fermeture de la fenêtre, choisis **Garder en arrière-plan** pour maintenir la protection. Si tu quittes Guard, rouvre-le manuellement pour réactiver le démarrage automatique.

![Installer Guard et vérifier la protection](media/fr/protection.png)

[Protection automatique des agents](media/fr/integrations.png) · [Surveillance](media/fr/monitoring.png)

## Travailler avec des agents

**Codex apparaît sur la carte. Pourrai-je annuler sa prochaine modification ?** Vérifiez la [connexion de l’agent](media/fr/protection.png) et ouvrez une nouvelle conversation dans le dossier du projet. Attendez que l’instantané de ce dossier soit prêt. Si l’espace manque, reportez la tâche. Libérer de l’espace après coup ne rétablira pas les fichiers d’origine.

**Deux agents et moi avons modifié le même projet.** Sélectionnez les deux exécutions dans [l’historique des sessions](media/fr/history.png). Laissez `config.json` décoché pour conserver vos modifications. Vérifiez dans l’aperçu que seuls les fichiers générés seront restaurés ou supprimés.

**Une nouvelle compétence demande à joindre un domaine inconnu.** Si Guard demande votre accord, refusez la requête en attente. Vérifiez [la source de la compétence et qui l’a appelée](media/fr/skills.png). Comparez le domaine au service attendu. Une adresse IP partagée ne suffit pas à identifier l’appelant.

**La consommation de jetons a bondi cette nuit.** Sélectionnez le jour dans [Statistiques](media/fr/statistics.png) et comparez les agents et les modèles. Si la hausse concerne les entrées en cache, vérifiez le montant facturé par le fournisseur.

![Fil d’activité](media/fr/suspicious.png)

## Sécurité et transparence

**0.25.1 · 2027-01-02** · Les 457 tests ont réussi. Les 5 tests ignorés lors de la première exécution ont réussi séparément. Le tableau reprend les résultats initiaux des rapports signés.

Le développeur signe un bilan des tests, des essais de charge et des contrôles de sécurité et de confidentialité de cet installateur. Les tests ignorés sont comptés séparément.

Ces vérifications du développeur ne couvrent que les versions et les scénarios indiqués. Elles n’examinent pas le contenu chiffré et ne permettent pas d’exclure des transferts dans d’autres situations. Elles ne constituent pas une certification indépendante.

| Version | Build | Tests · réussis | Ignorés | Sécurité et confidentialité | Rapports |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### Mode hors ligne

Ouvrez **Paramètres → Confidentialité** pour voir ce qui reste sur votre Mac, quand l’application se connecte et comment vérifier la version installée. Activez le **mode hors ligne** pour suspendre les vérifications de mise à jour, les téléchargements, les vérifications d’intégrité distantes et les retours d’expérience. Vous pourrez toutefois toujours vérifier la signature locale. Guard suspend également les mises à jour de la liste des menaces, les recherches d’IP et les nouvelles connexions via son tunnel géré.

Active-le séparément dans chaque application. Il ne désactive pas d'autres agents, navigateurs ou services système. Désactive-le pour reçevoir à nouveau les mises à jour.

![Mode hors ligne](media/fr/privacy.png)

### Vérifiez l'installeur

Téléchargez le DMG et le `guard-privacy-0.25.1.zip` de la même version. Décompressez le ZIP dans un dossier vide et placez-y le DMG. Confirmez l’empreinte de la clé publique par un autre canal de confiance. Exécutez les commandes dans ce dossier avec Terminal. Arrêtez-vous en cas d’échec.

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[Accessibilité](media/fr/appearance.png)

## Gardez la route, annulez le changement de carburant

Dans le démo Moonpost, un agent améliore un itinéraire de livraison, mais réduit également la réserve de carburant et laisse un fichier de débogage. Conservez l'itinéraire mis à jour et annulez les deux modifications indésirables.

[Téléchargez Moonpost](examples/moonpost-guard.zip) et décompressez-le dans un nouveau dossier. Vous pouvez effectuer cet exercice sans compte modèle. La documentation incluse explique la commande cp.

1. Appuyez sur **⌘N**, sélectionnez uniquement `Moonpost/Before`, choisissez **Commande personnalisée** et entrez la ligne suivante.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Sélectionnez **Préparer l'exécution**. Vérifiez le chemin et l'état de snapshot initial, puis cliquez sur **Exécuter**. Ouvrez la [session](media/fr/session.png) et examinez la [différence de fichier](media/fr/files.png). Il y a 48 parcelles et 3 points de livraison, mais seulement 5 % de carburant en réserve.
3. Sélectionnez uniquement `flight.json` et `debug.trace`. Choisissez **Aperçu du retour en arrière… → Sécurisé**. Attendez un remplacement et une suppression. Annulez si vous voyez d'autres chemins.
4. Sélectionnez **Roll Back · 2**. Vérifiez [l'enregistrement de rollback](media/fr/result.png). Le réservoir est revenu à 20 %. La trace est disparue. Le chemin, la carte et le test restent en place.

![Aperçu sécurisé avec un remplacement et une suppression](media/fr/rollback.png)

Vous pouvez également examiner [un batch en cours dans Agent Pulse](media/fr/batch.png). Pour plusieurs exécutions, sélectionnez-les dans **Historique des sessions** et consultez l'aperçu combiné. Le mode sécurisé ignore les conflits, les lacunes et les prétentions d'ownership incertaines. Vérifiez les éditions superposées avant de choisir une autre politique. Créez un point de restauration avant de commencer un travail impliquant plusieurs agents.

[Lancement protégé](media/fr/launch.png)

## Suivez le travail

![Kiro, RTK, un anonymiseur et cinq branches de travail dans Agent Pulse](media/fr/tree.png)

Dans **Agent Pulse**, ouvrez un nœud pour afficher son parent, ses activités observées, la date et les détails sur les fichiers ou réseaux disponibles. Dans la reprise, Kiro déléguée via RTK et un anonymiseur vers Codex, Antigravity, Claude Code et deux workers locaux nommés Qwen3 et Qwen4. L'exercice téléchargeable utilise une seule commande locale.

- Comparez [l’utilisation des ressources](media/fr/resources.png) par processus. Consultez la chronologie pour repérer les tâches qui se chevauchent ou regroupez les connexions par destination. Masquez les vues inutilisées dans les réglages.
- Dans [Statistics](media/fr/statistics.png), filtrez le calendrier par agent et modèle. La couleur identifie le leader, l'intensité affiche l'activité combinée. Comparez les entrées, les tokens en mémoire, les sorties et les quotas rapportés. Les économies RTK sont des estimations lorsque des mesures sont disponibles. Une valeur manquante signifie que Guard n'a pas de lecture.
- Examine l'activité marquée [@](media/fr/suspicious.png) et les compétences [@](media/fr/skills.png). Un téléchargement transmis directement à un interprète mérite une investigation. Vérifiez la source, les fichiers et l'appelant avant de supprimer une compétence. Un avertissement seul ne peut établir l'intention.

Dans l’arborescence en direct, choisis **Tous les groupes** ou **Par app**. Appuie sur ⌥⌘L, déplace la vue d’ensemble sur l’écran voulu et choisis **Observer en plein écran**. Appuie sur Échap pour revenir.

Dans la comparaison de texte, active **Modifications uniquement** et **Afficher les espaces** pour repérer les modifications invisibles. Dans **Apparence → Accessibilité**, choisis un profil de perception des couleurs ou active les formes et les motifs.

Dans **Tous les groupes**, active **Actif uniquement** pour garder les branches actives et leurs parents. Déplace la fenêtre sur le moniteur voulu et ouvre une carte en plein écran. Échap permet de revenir. **Réduire dans la barre** laisse la surveillance active. Clique sur un groupe réduit ou choisis **Tout restaurer**.

Ouvre la carte RTK ou bash pour lire le résumé de la commande et le nom du test si disponible. Les points de suspension signalent les arguments masqués. Vérifie le PID et le protocole de la connexion. Une adresse et un port identiques ou une requête simultanée au modèle donnent seulement un indice sur la cause du transfert. Désactive **Afficher les détails des tâches dans Agent Pulse** avant de partager ton écran.

![Résumé de la commande](media/fr/command.png)

![Connexion réseau](media/fr/destination.png)

### Examiner une modification entre deux événements

**Agent Pulse → Carte → Relecture**

Choisis un agent ou un projet. Fais glisser le curseur jusqu’à une modification de fichier et change de vue pour vérifier l’activité réseau au même moment. Ajoute un signet à l’événement. **Pause sur les risques** suspend la lecture tandis que l’enregistrement continue.

**Comparer → Instantanés**

Maintiens la touche Maj et fais glisser le pointeur pour marquer A et B. Compare les événements ou exporte les totaux en PDF ou TXT avec **Rapport**. Dans la fenêtre principale, sélectionne des sessions complètes et vérifie le plan de restauration. Les instantanés couvrent des sessions entières. Les filtres d’événements ne limitent pas la sélection des fichiers.

Fixe A et B à partir des signets. Dans **Comparer → Fichiers**, clique sur un événement de fichier pour y accéder même sans instantané. Le nombre de risques et le rapport suivent la sélection. Comparer les contenus exige des instantanés. Les filtres ne limitent pas la restauration aux fichiers visibles.

![Relecture](media/fr/review.gif)

[Présentation](media/fr/replay.png) · [Relecture · Comparer](media/fr/interval.png) · [Relecture · Fichiers](media/fr/interval-files.png) · [Raccourcis et préférences](media/fr/views.png)

## Décide les requêtes qui peuvent avancer

![Une requête pour un sous-domaine fictif correspond au domaine parent](media/fr/prompt.png)

Sous **Sécurité → Firewall de l'agent**, sélectionnez **Protection intelligente**. Dans **Sécurité → Liste des risques**, choisissez **Demander**. Ouvrez la [liste de destination](media/fr/threats.png), ajoutez `orbit.example` et configurez la politique de prompt pour les appels de outils pris en charge. Dans cet exemple, `data.orbit.example` correspond à la règle. Bloquez ou autorisez l'appel une fois, pour cette session, ou via une règle enregistrée. Supprimez une exception en cours lorsque celle-ci n'est plus nécessaire.

- Utilisez **Monitoring** pour observer les matches, **Ask First** pour vérifier des destinations inconnus ou **Lockdown** pour restreindre les requêtes couvertes à des autorisations explicites. Définissez la portée d'une règle sur l'hôte, le port, l'agent et la durée souhaitée. Utilisez **Fichier** pour importer ou exporter une liste. Un URL contribue uniquement à son hôte. Vérifiez la liste optionnelle HaGeZi avant de l'appliquer ou de l'activer en mode mise à jour automatique.
- Pour une commande protégée compatible, activez **Gérer HTTPS**. Le client a besoin d'un proxy CONNECT authentifié. [Fermer la connexion](media/fr/connection.png) termine un flux géré. Ajoutez une règle de blocage pour empêcher une nouvelle connexion protégée. L'image utilise un flux simulé.
- Vérifiez séparément les [règles relatives aux fichiers et dossiers](media/fr/access.png). Consultez le [mode de protection actif](media/fr/firewall.png) avant de lancer un agent.

**Cette version ne contient aucun filtre réseau système.** Les règles s’appliquent aux hooks pris en charge par le client et au tunnel géré. Le reste du trafic peut passer. Laissez en place les outils de sécurité de votre entreprise, les VPN et la gestion des appareils.

## Utiliser Guard avec Veil

Veil → **Contrôle de confidentialité → Exclusions du projet → Utiliser les règles .gitignore**

Les règles s’appliquent aux sous-dossiers et même aux fichiers suivis. Décoche cette option pour vérifier aussi ces fichiers.

Créez une copie masquée dans Veil, activez la protection Guard et vérifiez la session dans Agent Pulse. [Inspectez la transmission](media/fr/handoff.png) pour les commandes enregistrées, les tentatives de rejoindre l'origine et les refus. L'exemple de Codex séparé enregistre trois commandes, une tentative de rejoindre la source et un refus signalé. Le nombre d'accès dépend des chemins rapportés par le client. Examinez les noms restaurés dans Veil et enregistrez la proposition séparément. Decidez ce que vous allez intégrer dans votre propre dépôt.

![Utiliser Guard avec Veil](media/fr/handoff.png)

## Terminal et MCP

Utilisez l'executable qui possède le canal en cours. Ces commandes vérifient l'inscription, le stockage et la récupération.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

Ouvrez **Réglages → Diagnostic → Configurer MCP**, choisissez le client et vérifiez la configuration. Redémarrez le client et appelez `guard_status`. Pour utiliser `guard_preflight`, activez **Tâches protégées avec approbation** et redémarrez le client. Le lancement protégé exige un instantané complet et votre accord dans les 90 secondes. L’aperçu du rapport permet un export PDF ou TXT.

![Diagnostic](media/fr/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

Actualise la même carte à chaque étape. Indique son identifiant de 24 caractères ou un type unique dans le groupe. Réutilise l’identifiant renvoyé. Ignore `target` pour le serveur MCP lui-même. Le champ facultatif `subject` accepte au plus 96 caractères et 240 octets UTF-8. Évite les consignes, secrets, chemins et données personnelles. Le libellé disparaît après cinq minutes ou à l’envoi de `clear` sans sujet.

![Objectif signalé par l’agent](media/fr/goal.png)

[Isolation](media/fr/isolation.png)

## Conservez un chemin de récupération

Dans **Points de restauration**, enregistrez l’état du dossier avant une tâche longue. Dans **Réglages → Stockage**, vérifiez la durée de conservation et l’espace libre ou choisissez un disque externe. Guard doit être ouvert pour créer un instantané programmé. Une sauvegarde Time Machine offre une autre possibilité de restauration.

Utilisez **Gérer les données…** pour exporter l'historique chiffré. Enregistrez la clé séparément et vérifiez l'archive avant de supprimer quoi que ce soit. Importez uniquement des archives que vous trustez. Pour un rapport, sélectionnez les sections que vous souhaitez partager au lieu d'exporter l'historique.

![Conservez un chemin de récupération](media/fr/storage.png)

[Historique de Guard](media/fr/archive.png) · [Points de restauration](media/fr/point.png)

## Avant de compter sur un retour en arrière

- Validez **Snapshot prêt** pour le projet exact. Un espace de stockage insuffisant, des permissions manquantes ou un dossier indisponible laisseront uniquement un enregistrement d'activité. Faites une sauvegarde indépendante.
- Un instantané de dossier peut inclure des fichiers cachés et des identifiants. Protégez les archives exportées. Lisez les rapports avant de les partager. Le nettoyage de l'historique peut supprimer les versions nécessaires à la récupération.
- Des modifications apportées par un autre processus dans le même dossier peuvent apparaître dans le même diff. Le rollback ne peut pas récupérer des données envoyées, annuler des appels API distants ou restaurer l'entire Mac.
- Une connexion peut transporter plusieurs demandes. Le trafic chiffré, les processus enfants et les outils en dehors des hooks pris en charge peuvent être partiellement visibles. Utilisez un système d'invité isolé pour les tâches qui ne doivent pas atteindre l'original.

![Avant de compter sur un retour en arrière](media/fr/space.png)
