# AI Integrity Guard 0.25.0

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · **Français** · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Guide d’utilisation](https://suteki.github.io/ai-integrity-guard/0.25.0/fr/)** · [README](README.fr.md)

AI Integrity Guard pour macOS suit les actions des agents de programmation IA et permet d’annuler les modifications indésirables apportées aux fichiers.

## Nouveautés de la version 0.25.0

- **Configurer les agents** · Guard sauvegardera les fichiers de configuration existants avant toute modification. Après la mise à jour, redémarrez le client ou reconnectez MCP.
- **Suspendre la surveillance** → **Reprendre la surveillance** · Terminez les tâches protégées avant de suspendre. Les agents continuent de s’exécuter sans surveillance, nouveaux instantanés ni vérifications. La surveillance reste suspendue après redémarrage.
- Le port 443 sert souvent à HTTPS. L’adresse et le port seuls ne révèlent pas le but exact.
- Dans **Tous les groupes**, active **Actif uniquement** pour garder les branches actives et leurs parents. Déplace la fenêtre sur le moniteur voulu et ouvre une carte en plein écran. Échap permet de revenir. **Réduire dans la barre** laisse la surveillance active. Clique sur un groupe réduit ou choisis **Tout restaurer**.
- Ouvre la carte RTK ou bash pour lire le résumé de la commande et le nom du test si disponible. Les points de suspension signalent les arguments masqués. Vérifie le PID et le protocole de la connexion. Une adresse et un port identiques ou une requête simultanée au modèle donnent seulement un indice sur la cause du transfert. Désactive **Afficher les détails des tâches dans Agent Pulse** avant de partager ton écran.
- Fixe A et B à partir des signets. Dans **Comparer → Fichiers**, clique sur un événement de fichier pour y accéder même sans instantané. Le nombre de risques et le rapport suivent la sélection. Comparer les contenus exige des instantanés. Les filtres ne limitent pas la restauration aux fichiers visibles.
- `guard_set_goal` · Actualise la même carte à chaque étape. Indique son identifiant de 24 caractères ou un type unique dans le groupe. Réutilise l’identifiant renvoyé. Ignore `target` pour le serveur MCP lui-même. Le champ facultatif `subject` accepte au plus 96 caractères et 240 octets UTF-8. Évite les consignes, secrets, chemins et données personnelles. Le libellé disparaît après cinq minutes ou à l’envoi de `clear` sans sujet.

## Vérifications de sécurité et de confidentialité

**Tests** · 451 réussis · 5 ignorés

**Sécurité et confidentialité** · 8/8 · `guard-privacy-0.25.0.zip`

## Suivre une session

- Connectez Codex, Antigravity, Gemini CLI ou Claude Code. Utilisez Protected Run pour une commande personnalisée.
- Dans Agent Pulse, suivez les processus, les outils et les connexions. Examinez les compétences marquées et les activités suspectes. Comparez l'utilisation des jetons rapportés et les estimations RTK.
- Demandez avant une appel réseau pris en charge ou bloquez une destination. Les règles concernent les hooks pris en charge et le tunnel HTTPS géré. Cette version ne comporte pas de filtre réseau système.
- Aperçu d'un retour en arrière sur une ou plusieurs sessions, exportation d'un rapport au format PDF ou TXT, ou association avec Veil pour surveiller une copie masquée.

## Contrôler une tâche en cours

- Préparation du snapshot et du rollback : affichage de l'étape actuelle et du temps écoulé. Appuyez sur Cancel ou sur Esc avant le début de la restauration. Guard termine un commit du journal ou une restauration de fichier dès qu'elle commence.
- Un lancement protégé du CLI ou du MCP nécessite une base de données complète et une décision locale dans un délai de 90 secondes. Un appel distant perdu perd la demande en attente.
- L'annulation d'un délai Time Machine retourne le contrôle vers Guard. La sauvegarde peut poursuivre sous macOS. Les autres agents conservent leurs enregistrements.

## Essaye-le

Avec [Moonpost](examples/moonpost-guard.zip), suivez cinq modifications de fichiers et annulez-en deux. Le guide explique aussi les règles de destination, les compétences signalées et le transfert vers Veil.

## Langues

L'interface, les avertissements, les rapports, les guides et les démos de Moonpost sont disponibles dans les 15 langues. Utilisez les liens en haut de cette page pour changer de langue.

## Installer

Utilisez l'identifiant développeur DMG sur Apple Silicon avec macOS 14 ou une version ultérieure. Enregistrez d'abord les enregistrements. L'application affiche 0.25.0. Le téléchargement utilise la version à quatre parties 0.25.0.0 pour les mises à jour automatiques. Vérifiez l'image dans le dossier de téléchargement à l'aide du fichier de contrôle de somme adjoint.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.0.0-arm64-DeveloperID.dmg.sha256
```

Vérifiez l'espace libre et la couverture des snapshots après l'installation. Un journal d'activités ne peut pas restaurer un fichier.
