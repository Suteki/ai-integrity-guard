# AI Integrity Guard 0.23.1.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · **Français** · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Guide d’utilisation](https://suteki.github.io/ai-integrity-guard/0.23.1.1/fr/)** · [README](README.fr.md)

Guard d'intégrité AI enregistre les modifications apportées par les agents de codage sur votre Mac. Prenez une snapshot avant le début du travail, examinez la différence de fichier et annulez uniquement les modifications que vous avez sélectionnées.

## Nouveau dans 0.23.1.1

Choisissez parmi 15 langues dans le menu Globe. Cette mise à jour ajoute le français, le japonais, le portugais brésilien, le chinois simplifié, le coréen, l’italien, la polonaise, le chinois traditionnel, le turc, l’arabe et le néerlandais. L’arabe utilise un alignement de gauche à droite. Les commandes et le code conservent leur direction d’origine.

## Vérifications de sécurité et de confidentialité

**Tests Swift** · 315 réussis · 5 ignorés

**Sécurité et confidentialité** · 8/8 · `guard-privacy-0.23.1.1.zip`

Les rapports signés incluent les résultats Swift. Le guide précise leur portée et la procédure de vérification.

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

Utilisez l'identifiant développeur DMG sur Apple Silicon avec macOS 14 ou une version ultérieure. Enregistrez d'abord les enregistrements. L'application affiche 0.23.1.1. Le téléchargement utilise la version à quatre parties 0.23.1.1 pour les mises à jour automatiques. Vérifiez l'image dans le dossier de téléchargement à l'aide du fichier de contrôle de somme adjoint.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg.sha256
```

Vérifiez l'espace libre et la couverture des snapshots après l'installation. Un journal d'activités ne peut pas restaurer un fichier.
