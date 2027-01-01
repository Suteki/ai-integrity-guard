# AI Integrity Guard 0.23.1.1

**English** · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[User guide](https://suteki.github.io/ai-integrity-guard/0.23.1.1/en/)** · [README](README.md)

AI Integrity Guard records what coding agents change on your Mac. Take a snapshot before work starts, review the file diff and undo only the edits you select.

## New in 0.23.1.1

Choose from 15 languages in the globe menu. This update adds French, Japanese, Brazilian Portuguese, Simplified Chinese, Korean, Italian, Polish, Traditional Chinese, Turkish, Arabic and Dutch. Arabic uses a right-to-left layout. Commands and code keep their original direction.

## Security and privacy checks

**Swift tests** · 315 passed · 5 skipped

**Security & privacy** · 8/8 · `guard-privacy-0.23.1.1.zip`

The signed reports include the Swift totals. See the guide for scope and verification.

## Follow a session

- Connect Codex, Antigravity, Gemini CLI or Claude Code. Use Protected Run for a custom command.
- In Agent Pulse, follow processes, tools and connections. Review flagged skills and suspicious activity. Compare reported token usage and RTK estimates.
- Ask before a supported network call or block a destination. Rules cover supported hooks and the managed HTTPS tunnel. This build has no system network filter.
- Preview a rollback across one or more sessions, export a PDF or TXT report, or pair with Veil to monitor a masked copy.

## Control a running task

- Snapshot and rollback preparation show the current step and elapsed time. Cancel or press Esc before restoration starts. Guard finishes a journal commit or a file restore once it starts.
- A protected CLI or MCP start requires a complete baseline and a local decision within 90 seconds. A disconnected caller loses the pending request.
- Cancelling a Time Machine wait returns control to Guard. The backup can continue in macOS. Other agents keep their recordings.

## Try it

Use [Moonpost](examples/moonpost-guard.zip) to follow five file changes and undo just two. The guide also covers destination rules, flagged skills and the Veil handoff.

## Languages

The interface, warnings, reports, guides and Moonpost demos are available in all 15 languages. Use the links at the top of this page to switch languages.

## Install

Use the Developer ID DMG on Apple silicon with macOS 14 or later. Finish recordings first. The app displays 0.23.1.1. Its download uses the four-part version 0.23.1.1 for automatic updates. Verify the image in its download folder with the adjacent checksum file.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg.sha256
```

Check free space and snapshot coverage after installation. An activity log alone cannot restore a file.
