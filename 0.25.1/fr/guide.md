# AI Integrity Guard · 0.25.1

[Guide d’utilisation](https://suteki.github.io/ai-integrity-guard/0.25.1/fr/) · [Télécharger pour Mac](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)


### Premiers pas

- [Présentation](#overview)
- [Installer Guard et vérifier la protection](#install)
- [Travailler avec des agents](#cases)
- [Avant de compter sur un retour en arrière](#limits)

### Projet d’exemple

- [Gardez la route, annulez le changement de carburant](#moonpost)

### Fiches pratiques

- [Protection automatique des agents](#g-connect)
- [Lancement protégé](#g-run)
- [Fil d’activité](#g-activity)
- [Suivez le travail](#pulse)
- [Objectif signalé par l’agent](#g-goal)
- [Résumé de la commande · Connexion réseau](#g-command)
- [Relecture](#replay)
- [Historique des sessions](#g-history)
- [Points de restauration](#g-points)
- [Historique de Guard](#g-storage)
- [Pare-feu des agents](#g-rules)
- [Décide les requêtes qui peuvent avancer](#firewall)
- [Compétences](#g-skills)
- [Statistiques](#g-reports)
- [Isolation](#g-isolation)
- [Diagnostic](#g-recovery)
- [Utiliser Guard avec Veil](#connected)
- [Conservez un chemin de récupération](#recovery)

### Référence

- [Raccourcis et préférences](#shortcuts)
- [Accessibilité](#accessibility)
- [Terminal et MCP](#terminal)
- [Référence de la CLI](#cli-reference)
- [Outils MCP](#mcp-tools)
- [Mode hors ligne](#offline)
- [Contrôler une tâche en cours](#cancel)
- [Notes de version](#release)

<a id="overview"></a>

## Présentation

**AI Integrity Guard** pour macOS suit les actions des agents de programmation IA et permet d’annuler les modifications indésirables apportées aux fichiers.

Guard peut enregistrer une snapshot locale de votre projet avant que l'agent ne soit lancé. Pendant que l'agent fonctionne, vous pouvez observer les fichiers qu'il modifie, les outils qu'il exécute et les lieux vers lesquels il se connecte. Comparez les différences entre une ou plusieurs sessions et restaurez uniquement les fichiers que vous avez sélectionnés.

Guard fonctionne seul. Associez-le à [Veil](https://suteki.github.io/veil/0.25.1/fr/) pour surveiller les travaux sur une copie masquée de votre code.

[GateCheck](https://github.com/Suteki/gatecheck) vérifie les réglages de sécurité de macOS, le DNS et les dépôts Git sans rien modifier.

![De Kiro et cinq ouvriers à deux fichiers sélectionnés et un enregistrement de rollback](../media/fr/moonpost.gif)

*Moonpost, vol MP-07. Écrans réels de Guard avec des agents fictifs et du trafic. Le démo modifie cinq fichiers sur disque et effectue un retour en arrière de deux. Les valeurs de CPU, de quota et de token sont des exemples.* Les données de Moonpost sont fictives, y compris les identifiants de session et de carte.

<a id="install"></a>

## Installer Guard et vérifier la protection

[Télécharger pour Mac · 0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

Un nouveau lancement ramène à la fenêtre active du même compte macOS. CLI et MCP peuvent fonctionner en parallèle.

Pour changer la langue, ouvrez **Paramètres** et utilisez le menu globe situé en haut à droite.

1. Ouvrez le DMG signé et notarié pour Apple silicon sur macOS 14 ou ultérieur. Glissez **AI Integrity Guard** dans Applications et lancez-le depuis là-bas. Gardez une copie active en cours. Terminez les enregistrements avant de remplacer l’application.
2. Dans **Paramètres → Protection**, connectez votre client. Codex Desktop et CLI, Antigravity, Gemini CLI et Claude Code peuvent envoyer des hooks. Confirmez la confiance dans le client si demandé, puis démarrez une session fraîche. Pour un autre outil, utilisez **Exécution protégée** et sélectionnez sa commande.
3. Ouvrez **Health Check** et exécutez **Recovery Test** sur les fichiers jetables. Vérifiez le dossier du projet, la réserve de stockage et l'état de capture avant de dépendre d'un retour en arrière. Un hook connecté seul ne prouve pas l'existence d'un snapshot.

[Connexions des agents](../media/fr/protection.png) · [Historique des sessions](../media/fr/history.png) · [Activité en direct](../media/fr/activity.png)

![Installer Guard et vérifier la protection](../media/fr/protection.png)

<a id="cases"></a>

## Travailler avec des agents

**Codex apparaît sur la carte. Pourrai-je annuler sa prochaine modification ?** Vérifiez la [connexion de l’agent](../media/fr/protection.png) et ouvrez une nouvelle conversation dans le dossier du projet. Attendez que l’instantané de ce dossier soit prêt. Si l’espace manque, reportez la tâche. Libérer de l’espace après coup ne rétablira pas les fichiers d’origine.

**Deux agents et moi avons modifié le même projet.** Sélectionnez les deux exécutions dans [l’historique des sessions](../media/fr/history.png). Laissez `config.json` décoché pour conserver vos modifications. Vérifiez dans l’aperçu que seuls les fichiers générés seront restaurés ou supprimés.

**Une nouvelle compétence demande à joindre un domaine inconnu.** Si Guard demande votre accord, refusez la requête en attente. Vérifiez [la source de la compétence et qui l’a appelée](../media/fr/skills.png). Comparez le domaine au service attendu. Une adresse IP partagée ne suffit pas à identifier l’appelant.

**La consommation de jetons a bondi cette nuit.** Sélectionnez le jour dans [Statistiques](../media/fr/statistics.png) et comparez les agents et les modèles. Si la hausse concerne les entrées en cache, vérifiez le montant facturé par le fournisseur.

![Fil d’activité](../media/fr/suspicious.png)

<a id="limits"></a>

## Avant de compter sur un retour en arrière

- Validez **Snapshot prêt** pour le projet exact. Un espace de stockage insuffisant, des permissions manquantes ou un dossier indisponible laisseront uniquement un enregistrement d'activité. Faites une sauvegarde indépendante.
- Un instantané de dossier peut inclure des fichiers cachés et des identifiants. Protégez les archives exportées. Lisez les rapports avant de les partager. Le nettoyage de l'historique peut supprimer les versions nécessaires à la récupération.
- Des modifications apportées par un autre processus dans le même dossier peuvent apparaître dans le même diff. Le rollback ne peut pas récupérer des données envoyées, annuler des appels API distants ou restaurer l'entire Mac.
- Une connexion peut transporter plusieurs demandes. Le trafic chiffré, les processus enfants et les outils en dehors des hooks pris en charge peuvent être partiellement visibles. Utilisez un système d'invité isolé pour les tâches qui ne doivent pas atteindre l'original.

![Avant de compter sur un retour en arrière](../media/fr/space.png)

<a id="moonpost"></a>

## Gardez la route, annulez le changement de carburant

Dans le démo Moonpost, un agent améliore un itinéraire de livraison, mais réduit également la réserve de carburant et laisse un fichier de débogage. Conservez l'itinéraire mis à jour et annulez les deux modifications indésirables.

[Téléchargez Moonpost](../examples/moonpost-guard.zip) et décompressez-le dans un nouveau dossier. Vous pouvez effectuer cet exercice sans compte modèle. La documentation incluse explique la commande cp.

1. Appuyez sur **⌘N**, sélectionnez uniquement `Moonpost/Before`, choisissez **Commande personnalisée** et entrez la ligne suivante.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Sélectionnez **Préparer l'exécution**. Vérifiez le chemin et l'état de snapshot initial, puis cliquez sur **Exécuter**. Ouvrez la [session](../media/fr/session.png) et examinez la [différence de fichier](../media/fr/files.png). Il y a 48 parcelles et 3 points de livraison, mais seulement 5 % de carburant en réserve.
3. Sélectionnez uniquement `flight.json` et `debug.trace`. Choisissez **Aperçu du retour en arrière… → Sécurisé**. Attendez un remplacement et une suppression. Annulez si vous voyez d'autres chemins.
4. Sélectionnez **Roll Back · 2**. Vérifiez [l'enregistrement de rollback](../media/fr/result.png). Le réservoir est revenu à 20 %. La trace est disparue. Le chemin, la carte et le test restent en place.

![Aperçu sécurisé avec un remplacement et une suppression](../media/fr/rollback.png)

Vous pouvez également examiner [un batch en cours dans Agent Pulse](../media/fr/batch.png). Pour plusieurs exécutions, sélectionnez-les dans **Historique des sessions** et consultez l'aperçu combiné. Le mode sécurisé ignore les conflits, les lacunes et les prétentions d'ownership incertaines. Vérifiez les éditions superposées avant de choisir une autre politique. Créez un point de restauration avant de commencer un travail impliquant plusieurs agents.

<a id="g-connect"></a>

## Protection automatique des agents

**Configurer les agents** · Guard sauvegardera les fichiers de configuration existants avant toute modification. Après la mise à jour, redémarrez le client ou reconnectez MCP.

**Suspendre la surveillance** → **Reprendre la surveillance**

Terminez les tâches protégées avant de suspendre. Les agents continuent de s’exécuter sans surveillance, nouveaux instantanés ni vérifications. La surveillance reste suspendue après redémarrage.

**Réglages → Protection → Protection automatique des agents** · Activé par défaut pour les agents connectés. Décochez la case pour suspendre l’enregistrement automatique et la vérification des adresses. Ce choix persiste après reconnexion.

Teste d’abord la connexion sur un projet jetable. Demande à l’agent de créer uniquement `check.txt` et ouvre l’enregistrement correspondant dans Guard.

1. **Réglages → Protection → Protection automatique des agents → Connecter** (⌘,). Connecte chaque client utilisé et démarre une nouvelle session.
2. **Vérifier le canal**. Le test confirme uniquement la communication. Aucun instantané n’est créé.
3. Avant de lui confier le vrai projet, vérifie la présence du statut **Instantané prêt**.

### Client

- **Codex Desktop / CLI** · Approuve les commandes de Guard dans Hooks. L’enregistrement va de la demande au signal de fin.
- **Antigravity** · Plusieurs appels au modèle peuvent appartenir au même enregistrement. Attends la fin de la demande principale.
- **Gemini CLI** · Vérifie le début et la fin du tour de l’agent ou la clôture de la session.
- **Claude Code** · Vérifie la demande puis l’événement d’arrêt, d’échec ou de fin de session.

**Journalisation uniquement · Aucun instantané**. Vérifie la réserve d’espace libre ou choisis un dossier plus petit. Le journal seul ne suffit pas à restaurer des fichiers.

**Déconnecter**. Attends la fin de la tâche avant de déconnecter le client.

![Protection automatique des agents](../media/fr/protection.png)

![Protection automatique des agents](../media/fr/integrations.png)

<a id="g-run"></a>

## Lancement protégé

Choisis un dossier vide hors du dépôt. Exécute `touch check.txt` une seule fois. Un seul nouveau fichier doit apparaître.

1. **⌘N → Choisir un dossier → Commande personnalisée**. Choisis une commande non interactive sans clés ni mots de passe.
2. **Protéger un autre dossier**. Vérifie les fichiers cachés et les dossiers supplémentaires.
3. **Préparer l'exécution → Exécuter** → Fichiers → Diff

**Réglages → Intégrations → Ajouter un agent personnalisé**. Choisis l’exécutable de l’agent. Un interpréteur partagé tel que Node.js risque d’inclure des processus sans rapport.

**Cursor / GitHub Copilot** · **Intégrations → Copier les paramètres de l'événement**. Examine l’extrait et intègre les entrées utiles aux réglages du client. La copie seule ne change rien. Les événements seuls ne créent pas d’instantané.

**Réglages → Surveillance → Détecter les processus d'agent en arrière-plan**. Les événements de dossier ne peuvent pas identifier qui a modifié un fichier. Créez un point de restauration avant de faire des modifications.

![Lancement protégé](../media/fr/launch.png)

![Historique des sessions](../media/fr/batch.png)

<a id="g-activity"></a>

## Fil d’activité

Si un processus lit un fichier pendant qu’un autre envoie des données, identifie d’abord qui les a lancés.

1. **⇧⌘L → Agent Pulse → Arbre**. Recherche le PID et ouvre le nœud enfant. Vérifie le processus parent et la durée écoulée.
2. **Ressources**. Les totaux des agents incluent les processus enfants. Les barres sont par rapport à la valeur maximale dans chaque colonne.
3. **Destinations**. Les flèches indiquent le sens du trafic. Une adresse partagée ne crée pas de communication entre les agents.
4. **⇧⌘A → Fil d’activité → 15 min → Suspendre**. Seul l’affichage est suspendu. L’enregistrement continue.
5. **Afficher uniquement les entrées marquées** · Chemin, agent ou adresse

**Réseau → Diagnostics de cette exécution** · Reçu / Envoyé / Connexions / Demandes d'intégration

![Fil d’activité](../media/fr/activity.png)

![Lancement protégé](../media/fr/session.png)

<a id="pulse"></a>

## Suivez le travail

Dans **Tous les groupes**, active **Actif uniquement** pour garder les branches actives et leurs parents. Déplace la fenêtre sur le moniteur voulu et ouvre une carte en plein écran. Échap permet de revenir. **Réduire dans la barre** laisse la surveillance active. Clique sur un groupe réduit ou choisis **Tout restaurer**.

![Kiro, RTK, un anonymiseur et cinq branches de travail dans Agent Pulse](../media/fr/tree.png)

Dans **Agent Pulse**, ouvrez un nœud pour afficher son parent, ses activités observées, la date et les détails sur les fichiers ou réseaux disponibles. Dans la reprise, Kiro déléguée via RTK et un anonymiseur vers Codex, Antigravity, Claude Code et deux workers locaux nommés Qwen3 et Qwen4. L'exercice téléchargeable utilise une seule commande locale.

- Comparez [l’utilisation des ressources](../media/fr/resources.png) par processus. Consultez la chronologie pour repérer les tâches qui se chevauchent ou regroupez les connexions par destination. Masquez les vues inutilisées dans les réglages.
- Dans [Statistics](../media/fr/statistics.png), filtrez le calendrier par agent et modèle. La couleur identifie le leader, l'intensité affiche l'activité combinée. Comparez les entrées, les tokens en mémoire, les sorties et les quotas rapportés. Les économies RTK sont des estimations lorsque des mesures sont disponibles. Une valeur manquante signifie que Guard n'a pas de lecture.
- Examine l'activité marquée [@](../media/fr/suspicious.png) et les compétences [@](../media/fr/skills.png). Un téléchargement transmis directement à un interprète mérite une investigation. Vérifiez la source, les fichiers et l'appelant avant de supprimer une compétence. Un avertissement seul ne peut établir l'intention.

[Objectif signalé par l’agent](#g-goal) · [Résumé de la commande · Connexion réseau](#g-command) · [Relecture](#replay)

<a id="g-goal"></a>

## Objectif signalé par l’agent

[`guard_set_goal`](#mcp-tools) · `--workflow`

Actualise la même carte à chaque étape. Indique son identifiant de 24 caractères ou un type unique dans le groupe. Réutilise l’identifiant renvoyé. Ignore `target` pour le serveur MCP lui-même. Le champ facultatif `subject` accepte au plus 96 caractères et 240 octets UTF-8. Évite les consignes, secrets, chemins et données personnelles. Le libellé disparaît après cinq minutes ou à l’envoi de `clear` sans sujet.

**Objectif signalé par l’agent** · `landingReserve`

**Événement** · `RouteTests.testReserve`

![Objectif signalé par l’agent · landingReserve](../media/fr/goal.png)

**Surveillance → Afficher les détails des tâches dans Agent Pulse**

![Afficher les détails des tâches dans Agent Pulse](../media/fr/monitoring.png)

Les données de Moonpost sont fictives, y compris les identifiants de session et de carte.

<a id="g-command"></a>

## Résumé de la commande · Connexion réseau

Le port 443 sert souvent à HTTPS. L’adresse et le port seuls ne révèlent pas le but exact.

Ouvre la carte RTK ou bash pour lire le résumé de la commande et le nom du test si disponible. Les points de suspension signalent les arguments masqués. Vérifie le PID et le protocole de la connexion. Une adresse et un port identiques ou une requête simultanée au modèle donnent seulement un indice sur la cause du transfert. Désactive **Afficher les détails des tâches dans Agent Pulse** avant de partager ton écran.

![Résumé de la commande · RouteTests.testReserve](../media/fr/command.png)

![Connexion réseau · 192.0.2.5:443](../media/fr/destination.png)

ID de carte MCP · [`guard_set_goal`](#mcp-tools)

Les données de Moonpost sont fictives, y compris les identifiants de session et de carte.

<a id="replay"></a>

## Relecture

[Voir la démo](../media/fr/review.gif)

**Tous les groupes → Par app** · Comparez tous les groupes ou regroupez les processus par app. Deux PID peuvent appartenir à une même discussion.

**⌥⌘L** · **Observer en plein écran** · Déplacez d’abord la fenêtre sur l’écran voulu. Appuyez sur Échap pour revenir.

### Agent Pulse → Carte → Relecture

Choisissez l’agent, le projet et les canaux. Cliquez sur la chronologie ou utilisez ← et → lorsqu’elle a le focus. La barre d’espace lance ou suspend la lecture. La position reste inchangée quand vous changez de vue.

**Pause sur les risques** · Suspend la lecture à chaque événement signalé. L’enregistrement continue.

**Ajouter un signet → Signets** · Enregistrez l’événement actuel et retrouvez-le dans le menu adjacent. Effacer l’historique supprime les signets.

### Intervalle sélectionné

**Comparer → Événements** · Fixez A et B ou faites glisser en maintenant Maj. Les filtres d’événements réduisent la liste. Comparez les premier et dernier instantanés disponibles sur la période. La différence ne prouve ni l’heure ni l’auteur de la modification.

**Comparer → Instantanés → Aperçu de l’annulation** · Dans la fenêtre principale, choisissez des sessions complètes avec les deux instantanés. Les filtres d’événements ne limitent pas les fichiers. Vérifiez les chemins et décochez les modifications à conserver avant de confirmer. Guard ignore les conflits.

**Rapport** · Exportez la période sélectionnée ou visible en PDF ou TXT.

Fixe A et B à partir des signets. Dans **Comparer → Fichiers**, clique sur un événement de fichier pour y accéder même sans instantané. Le nombre de risques et le rapport suivent la sélection. Comparer les contenus exige des instantanés. Les filtres ne limitent pas la restauration aux fichiers visibles.

![Relecture](../media/fr/replay.png)

![Relecture · Comparer](../media/fr/interval.png)

![Relecture · Fichiers](../media/fr/interval-files.png)

<a id="g-history"></a>

## Historique des sessions

Si deux agents ont modifié `route.json`, suspends les deux et sauvegarde tes propres modifications à part.

1. **⌘2 → ⌘F** · Projet, fichier, agent ou PID. Les sessions sans instantanés sont enregistrées dans le journal. Elles ne peuvent pas confirmer que les fichiers n'ont pas été modifiés.
2. **Changer la carte** → `route.json`
3. **Fichiers → Avant / Après / Diff**. Vérifie si la version ultérieure contient une modification à conserver.
4. **Sélectionner des séances → Voir les modifications → Aperçu de l’annulation** (⇧⌘R). Sélectionne les deux exécutions. Efface les filtres et vérifie tous les chemins sélectionnés, suppressions comprises, avant de confirmer.

### Aperçu de l’annulation

- **Sécurisé**. Ignore les conflits, les lacunes et les changements sans auteur certain.
- **Fusionner les éditions**. Conserve les modifications de texte compatibles. Ignore les fichiers en conflit.
- **Restauration complète**. Restaure les chemins de chaque projet au début de la première session choisie. Les modifications plus récentes risquent d’être écrasées.

**Rétablir les modifications**. Pour annuler la restauration, ouvre sa nouvelle entrée, vérifie le plan inverse et confirme. Pour plusieurs projets, vérifie chaque entrée séparément.

![Historique des sessions](../media/fr/files.png)

![Historique des sessions](../media/fr/history.png)

<a id="g-points"></a>

## Points de restauration

Enregistre l’état de départ avant une migration. Indique la date dans le nom.

1. **⇧⌘S → Nom du point de restauration → Enregistrer un point de restauration**. Attends la fin des écritures. Vérifie le dossier et les éléments ignorés.
2. **Points de restauration → Comparer avec Mac**. Après la migration, compare les versions et ne sélectionne que les chemins à restaurer.
3. **Réglages → Stockage → Planifier pendant que Guard est en cours → Choisissez un dossier pour le plan**. Choisis un intervalle et laisse Guard ouvert.
4. **Sélectionner une sauvegarde externe**. Utilise un disque compatible au moins aussi grand que le disque interne. Laisse-le branché pour lire les versions.

**Démarrer la sauvegarde Time Machine**. Configure un disque Time Machine dans Paramètres du système en premier. Les points de restauration Guard fonctionnent de manière indépendante.

![Points de restauration](../media/fr/point.png)

![Gardez la route, annulez le changement de carburant](../media/fr/result.png)

<a id="g-storage"></a>

## Historique de Guard

Avant de changer de Mac, termine les enregistrements et branche les disques contenant des versions sauvegardées.

1. **Réglages → Stockage → Gérer les données** · Historique de Guard
2. **Exporter → Clé enregistrée → Sélectionnez le dossier et exportez**. Enregistre l’archive hors du projet.
3. **Importer → Sélectionner un archive → Clé d'archive → Vérifier l'archive**. Conserve la clé à part. Vérifie l’archive avant d’effacer l’historique.
4. **Importer**. Importe seulement tes propres archives. Les projets restent intacts.

**Tout effacer**. L’effacement supprime aussi les points épinglés et les versions associées sur les disques connectés.

![Historique de Guard](../media/fr/archive.png)

![Conservez un chemin de récupération](../media/fr/storage.png)

<a id="g-rules"></a>

## Pare-feu des agents

Fais un essai sur un domaine fictif avant de décider de la durée d’une autorisation réelle.

1. **Sécurité → Pare-feu des agents → Protection intelligente**. Seuls les appels d’outils compatibles et le tunnel géré sont couverts.
2. **Liste des risques → Demander**. Ajoute `orbit.example`. La règle s’applique aussi à `data.orbit.example`.
3. **Autoriser une fois / Session en cours**. Une seule opération ou connexion, ou jusqu’à la fin du tour ou de l’exécution protégée.
4. **Exceptions → Révocation**. Les blocages explicites sont prioritaires.

**Ajouter une règle → Destinataire → Port → Durée** · Pendant 1 heure / Pendant 24 heures

**Liste des risques → Fichier** · Importer / Exporter la liste personnelle / Exporter la liste complète

**HaGeZi TIF Mini** · Téléchargement → Appliquer → Mise à jour tous les 8 heures

**Gérer HTTPS → Fermer la connexion**. Pour une commande protégée, utilise un client compatible avec un proxy CONNECT authentifié. Cela peut interrompre une transfert. L'agent peut se reconnecter.

**Liste de blocage des agents → Bloquer le dossier**. Le dossier et son contenu seront bloqués dès la prochaine exécution protégée. Les règles s’appliquent à tous les agents dans les lancements protégés. Les autorisations pour d’autres applications restent les mêmes.

![Pare-feu des agents](../media/fr/access.png)

![Connexion réseau](../media/fr/connection.png)

<a id="firewall"></a>

## Décide les requêtes qui peuvent avancer

![Une requête pour un sous-domaine fictif correspond au domaine parent](../media/fr/prompt.png)

Sous **Sécurité → Firewall de l'agent**, sélectionnez **Protection intelligente**. Dans **Sécurité → Liste des risques**, choisissez **Demander**. Ouvrez la [liste de destination](../media/fr/threats.png), ajoutez `orbit.example` et configurez la politique de prompt pour les appels de outils pris en charge. Dans cet exemple, `data.orbit.example` correspond à la règle. Bloquez ou autorisez l'appel une fois, pour cette session, ou via une règle enregistrée. Supprimez une exception en cours lorsque celle-ci n'est plus nécessaire.

- Utilisez **Monitoring** pour observer les matches, **Ask First** pour vérifier des destinations inconnus ou **Lockdown** pour restreindre les requêtes couvertes à des autorisations explicites. Définissez la portée d'une règle sur l'hôte, le port, l'agent et la durée souhaitée. Utilisez **Fichier** pour importer ou exporter une liste. Un URL contribue uniquement à son hôte. Vérifiez la liste optionnelle HaGeZi avant de l'appliquer ou de l'activer en mode mise à jour automatique.
- Pour une commande protégée compatible, activez **Gérer HTTPS**. Le client a besoin d'un proxy CONNECT authentifié. [Fermer la connexion](../media/fr/connection.png) termine un flux géré. Ajoutez une règle de blocage pour empêcher une nouvelle connexion protégée. L'image utilise un flux simulé.
- Vérifiez séparément les [règles relatives aux fichiers et dossiers](../media/fr/access.png). Consultez le [mode de protection actif](../media/fr/firewall.png) avant de lancer un agent.

**Cette version ne contient aucun filtre réseau système.** Les règles s’appliquent aux hooks pris en charge par le client et au tunnel géré. Le reste du trafic peut passer. Laissez en place les outils de sécurité de votre entreprise, les VPN et la gestion des appareils.

<a id="g-skills"></a>

## Compétences

Si un script inconnu s’exécute, compare le chemin de la compétence dans l’événement avec les copies installées.

1. **⇧⌘K → Compétences → Bibliothèque** · Rechercher des compétences
2. **Sécurité → Compétences → Vérifier maintenant**. Guard analyse les instructions et les scripts localement sans les exécuter. Consultez les indicateurs dans le contexte. Un scan sans correspondance ne peut pas garantir la sécurité.
3. **Scan au lancement**. Déplie une alerte. Lis la ligne dans son contexte et vérifie les fichiers ignorés.
4. **Bibliothèque → Déplacer dans la poubelle**. Attends la fin de l’utilisation. Retirer la copie touche le dossier entier et tous les agents qui le partagent. Récupère-le dans la Corbeille si nécessaire.

**Sécurité → Activité** · Téléchargement envoyé à un interprète / Modifications au démarrage ou au hook / Adresse à risque

![Compétences](../media/fr/skills.png)

<a id="g-reports"></a>

## Statistiques

En cas de pic, compare la même journée avec et sans les entrées en cache.

1. **⇧⌘U → Agents et modèles → Exclusion du cache**. Choisissez les Sessions dans le calendrier pour les sources sans comptage de jetons.
2. **Calendrier d'activités → Journalier / Hebdomadaire / Cumulé** · Afficher le classement
3. **Sources de données et quotas**. La période choisie ne change pas les quotas.
4. **Rapport → Signaler le contenu → Afficher les graphiques → PDF / TXT**

**Vue d’ensemble → Rapport → Rapport complet**. Choisis les rubriques utiles ou le rapport complet. Vérifie l’aperçu avant de le partager.

![Statistiques](../media/fr/statistics.png)

<a id="g-isolation"></a>

## Isolation

Prévois la place pour un disque virtuel de 64 Gio et sa copie de travail. Utilise un projet de test sans secrets.

1. **Isolation → Créer à partir d'IPSW → Dossier vide → Configuration du système de base**. Installe tes outils et éteins le système invité.
2. **Sélectionner un projet → Exécuter une copie séparée**. Vérifie les fichiers cachés dans `Input`. Lance l’agent dans le système invité. Enregistre les résultats dans `Export/Project` ou `Export/Other` et éteins le système invité.
3. **Vérifier la sélection → Fichiers du projet uniquement**. Vérifie les chemins relatifs et le plan d’importation avant de confirmer.
4. **Tous les changements → Choisissez un emplacement pour les autres résultats**. Choisis un dossier distinct pour les autres résultats.

![Isolation](../media/fr/isolation.png)

![Lancement protégé](../media/fr/launch.png)

<a id="g-recovery"></a>

## Diagnostic

Si un agent apparaît sans instantané utilisable, vérifie la protection avant la prochaine demande.

1. **Réglages → Diagnostic → Score de protection · 24 heures**. Proportion des enregistrements automatiques terminés avec un instantané complet.
2. **Test de récupération**. Le test utilise un projet temporaire. Un test réussi ne vérifie pas les instantanés antérieurs.
3. **Historique et clé de sécurité**. Vérifiez l'accès à la clé et au journal
4. **Exportation des diagnostics**. Vérifiez uniquement les résultats et les compteurs. Aucun chemin, contenu de fichier ou clés.

**Réglages → Diagnostic → Exporter l'apparence / Importer l'apparence**

![Diagnostic](../media/fr/health.png)

![Points de restauration](../media/fr/point.png)

<a id="connected"></a>

## Utiliser Guard avec Veil

Veil → **Contrôle de confidentialité → Exclusions du projet → Utiliser les règles .gitignore**

Les règles s’appliquent aux sous-dossiers et même aux fichiers suivis. Décoche cette option pour vérifier aussi ces fichiers.

Créez une copie masquée dans Veil, activez la protection Guard et vérifiez la session dans Agent Pulse. [Inspectez la transmission](../media/fr/handoff.png) pour les commandes enregistrées, les tentatives de rejoindre l'origine et les refus. L'exemple de Codex séparé enregistre trois commandes, une tentative de rejoindre la source et un refus signalé. Le nombre d'accès dépend des chemins rapportés par le client. Examinez les noms restaurés dans Veil et enregistrez la proposition séparément. Decidez ce que vous allez intégrer dans votre propre dépôt.

![Utiliser Guard avec Veil](../media/fr/handoff.png)

<a id="recovery"></a>

## Conservez un chemin de récupération

Dans **Points de restauration**, enregistrez l’état du dossier avant une tâche longue. Dans **Réglages → Stockage**, vérifiez la durée de conservation et l’espace libre ou choisissez un disque externe. Guard doit être ouvert pour créer un instantané programmé. Une sauvegarde Time Machine offre une autre possibilité de restauration.

Utilisez **Gérer les données…** pour exporter l'historique chiffré. Enregistrez la clé séparément et vérifiez l'archive avant de supprimer quoi que ce soit. Importez uniquement des archives que vous trustez. Pour un rapport, sélectionnez les sections que vous souhaitez partager au lieu d'exporter l'historique.

![Conservez un chemin de récupération](../media/fr/storage.png)

<a id="shortcuts"></a>

## Raccourcis et préférences

Ces raccourcis fonctionnent dans l’application. Fermez d’abord les boîtes de dialogue. La recherche porte sur la liste actuelle.

- `⌘,` · Réglages
- `⌘1` · Vue d’ensemble
- `⌘2` · Historique des sessions
- `⌘N` · Lancement protégé
- `⇧⌘S` · Créer un point de restauration
- `⌥⌘G` · Centre de protection
- `⌥⌘L` · Ouvrir l'aperçu de l'agent dans une fenêtre séparée
- `⇧⌘L` · Carte agent
- `⇧⌘A` · Fil d’activité
- `⇧⌘U` · Statistiques
- `⇧⌘K` · Compétences

### Réglages → Apparence

Système · Clair · Sombre · MIL

### AI Integrity Guard → Vérifier les mises à jour…

Terminez les tâches en cours et enregistrez votre travail avant la mise à jour. Rouvrez l’app depuis Applications et vérifiez la version.

### AI Integrity Guard → Envoyer un retour d’expérience…

Précisez la version, les étapes et le résultat attendu. Supprimez les chemins privés, les clés et le texte du projet avant l’envoi.

![Raccourcis et préférences](../media/fr/views.png)

<a id="accessibility"></a>

## Accessibilité

**Réglages → Apparence → Accessibilité** · Choisissez un profil de vision des couleurs ou le mode monochrome. Activez les formes et augmentez le contraste. Chaque app a ses propres réglages.

**Palette de couleurs**

- Protanopie · rouge

- Deutéranopie · vert

- Tritanopie · bleu

- Monochrome

- Utiliser des formes et des motifs

- Augmenter le contraste

![Accessibilité](../media/fr/appearance.png)

<a id="terminal"></a>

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

![Diagnostic](../media/fr/health.png)

<a id="cli-reference"></a>

## Référence de la CLI

Exécutez les exemples dans Terminal. Remplacez les paramètres en majuscules par vos valeurs. Placez les chemins contenant des espaces entre guillemets.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

| Commande | Résultat |
| --- | --- |
| `--version` · `--help` | Vérifier la version installée et les arguments acceptés. |
| `--status` | Canal, hooks et espace disque. En cas de `mismatch`, utilisez la copie en cours d’exécution. |
| `--health-json` | Enregistrements actifs et couverture des instantanés. Le journal peut nécessiter un accès au trousseau. |
| `--activity [AGENT]` | Enregistrements automatiques terminés qui ont débuté ces dernières 24 heures. L’absence de valeurs en octets signale un manque de mesures. |
| `--usage` | Tokens du jour, sessions actives et quotas en cache. |
| `--recovery-test` | Tester la restauration avec des fichiers temporaires. |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | Enregistrer un résumé dans un nouveau fichier. |
| `--mcp-config [--with-journal] [--workflow]` | Afficher la configuration du client. Redémarrez le client après modification. |
| `--mcp [--with-journal] [--workflow]` | Serveur local sur l’entrée et la sortie standard. Contrôle-D termine un test manuel. |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

Un fichier modifié dans deux sessions compte deux fois. Sans instantané initial, des changements peuvent manquer. Vérifiez la couverture avant d’interpréter un zéro.

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

Pour suivre un serveur local de confiance, conservez l’ancienne configuration. Modifiez uniquement la commande et les arguments, redémarrez le client et consultez Agent Pulse. Pour déconnecter le serveur, rétablissez l’entrée initiale.

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

Le client peut transmettre les résultats. Évitez les secrets dans les arguments.

![GuardApp --help](../media/cli.png)

<a id="mcp-tools"></a>

## Outils MCP

Afficher la configuration du client. Redémarrez le client après modification.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

### Codex · TOML

```toml
[mcp_servers.guard]
command = "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
args = ["--mcp"]
```

| Accès | Résultat |
| --- | --- |
| `guard_status` | Canal, hooks et espace disque. En cas de `mismatch`, utilisez la copie en cours d’exécution. |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | Résultat |
| --- | --- |
| `guard_coverage` | Enregistrements actifs et couverture des instantanés. Le journal peut nécessiter un accès au trousseau. |
| `guard_activity {"agent":"Codex"}` | Enregistrements automatiques terminés qui ont débuté ces dernières 24 heures. L’absence de valeurs en octets signale un manque de mesures. |
| `guard_usage` | Tokens du jour, sessions actives et quotas en cache. |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | Texte ou PDF en base64. |

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Résultat |
| --- | --- |
| `guard_preflight` | Vérifier la disponibilité avant toute modification. |
| `guard_start` | Choisir et confirmer le dossier. Attendez `"snapshot": "complete"`. |
| `guard_finish` | Terminer sur le même serveur et vérifier le résultat dans Guard. Aucun changement n’est annulé. |
| `guard_set_goal` | ID de carte MCP · [`subject`](#g-goal) |

### guard_set_goal

[Objectif signalé par l’agent](#g-goal) · `target` · `subject`

ID de carte MCP · `0123456789abcdef01234567` · Moonpost

```jsonl
{"goal":"search","subject":"landingReserve","target":"session"}
{"goal":"test","subject":"landingReserve","target":"0123456789abcdef01234567"}
{"goal":"clear","target":"0123456789abcdef01234567"}
```

En cas de `"ready": false`, vérifiez l’app Guard signée, le stockage et les enregistrements actifs avant de réessayer. Après une déconnexion, vérifiez l’instantané initial dans Guard. Pour Veil, `veil_start` suffit.

Le client peut transmettre les résultats. Évitez les secrets dans les arguments.

Ces réglages concernent uniquement ce serveur. Vérifiez séparément les autres droits du client sur les fichiers et le shell.

### Si un outil manque

Remplacez les arguments de l’entrée existante sans ajouter de deuxième serveur. Redémarrez le client et listez les outils. Vérifiez le chemin de l’exécutable après une mise à jour. Pour vous déconnecter, retirez l’entrée et redémarrez le client.

![Résumé de la commande](../media/fr/command.png)

<a id="offline"></a>

## Mode hors ligne

Ouvrez **Paramètres → Confidentialité** pour voir ce qui reste sur votre Mac, quand l’application se connecte et comment vérifier la version installée. Activez le **mode hors ligne** pour suspendre les vérifications de mise à jour, les téléchargements, les vérifications d’intégrité distantes et les retours d’expérience. Vous pourrez toutefois toujours vérifier la signature locale. Guard suspend également les mises à jour de la liste des menaces, les recherches d’IP et les nouvelles connexions via son tunnel géré.

Active-le séparément dans chaque application. Il ne désactive pas d'autres agents, navigateurs ou services système. Désactive-le pour reçevoir à nouveau les mises à jour.

![Mode hors ligne](../media/fr/privacy.png)

<a id="cancel"></a>

## Contrôler une tâche en cours

- Préparation du snapshot et du rollback : affichage de l'étape actuelle et du temps écoulé. Appuyez sur Cancel ou sur Esc avant le début de la restauration. Guard termine un commit du journal ou une restauration de fichier dès qu'elle commence.
- Un lancement protégé du CLI ou du MCP nécessite une base de données complète et une décision locale dans un délai de 90 secondes. Un appel distant perdu perd la demande en attente.
- L'annulation d'un délai Time Machine retourne le contrôle vers Guard. La sauvegarde peut poursuivre sous macOS. Les autres agents conservent leurs enregistrements.

Examinez les tâches actives avant de quitter. Ouvrez Guard manuellement pour reprendre la protection. Autorisez l’accès au trousseau dans la fenêtre principale avant de demander des résumés du journal.

![Historique de Guard](../media/fr/archive.png)

<a id="release"></a>

## Notes de version

[Notes de version · v0.25.1.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

[Suivez le travail](#pulse) · Dans **Tous les groupes**, active **Actif uniquement** pour garder les branches actives et leurs parents. Déplace la fenêtre sur le moniteur voulu et ouvre une carte en plein écran. Échap permet de revenir. **Réduire dans la barre** laisse la surveillance active. Clique sur un groupe réduit ou choisis **Tout restaurer**.

[Résumé de la commande · Connexion réseau](#g-command) · Ouvre la carte RTK ou bash pour lire le résumé de la commande et le nom du test si disponible. Les points de suspension signalent les arguments masqués. Vérifie le PID et le protocole de la connexion. Une adresse et un port identiques ou une requête simultanée au modèle donnent seulement un indice sur la cause du transfert. Désactive **Afficher les détails des tâches dans Agent Pulse** avant de partager ton écran.

[Relecture](#replay) · Fixe A et B à partir des signets. Dans **Comparer → Fichiers**, clique sur un événement de fichier pour y accéder même sans instantané. Le nombre de risques et le rapport suivent la sélection. Comparer les contenus exige des instantanés. Les filtres ne limitent pas la restauration aux fichiers visibles.

[Outils MCP](#mcp-tools) · `guard_set_goal` · `subject` · `target`

### Installer


Utilisez l'identifiant développeur DMG sur Apple Silicon avec macOS 14 ou une version ultérieure. Enregistrez d'abord les enregistrements. L'application affiche 0.25.1. Le téléchargement utilise la version à quatre parties 0.25.1.0 pour les mises à jour automatiques. Vérifiez l'image dans le dossier de téléchargement à l'aide du fichier de contrôle de somme adjoint.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.1.0-arm64-DeveloperID.dmg.sha256
```

Vérifiez l'espace libre et la couverture des snapshots après l'installation. Un journal d'activités ne peut pas restaurer un fichier.

![Relecture · Comparer](../media/fr/interval.png)
