# AI Integrity Guard 0.23.0.1

**English** · [Українська](NOTES.uk.md) · [Español](NOTES.es.md) · [Deutsch](NOTES.de.md) · [Guide and demo](README.md)

AI Integrity Guard records what coding agents change on your Mac. Take a snapshot before work starts, review the file diff and undo only the edits you select.

## New in 0.23.0.1

Open **Settings → Privacy** to review local storage and network activity. Offline mode pauses the app’s network checks and downloads. It does not block other agents. Turn it off to check for updates.

## Security and privacy checks

All eight developer checks passed for this installer. In a disposable macOS 26.6.2 VM, the tested local CLI and MCP tasks and offline startup sent no observed outbound packets. At default startup, the app checked for updates and the only observed destination matched `api.github.com`. The tests did not decrypt TLS or cover every workflow. This is a developer self-test, not an independent certification.

Read `Audit-Summary-0.23.0.1.pdf` for the paired results. The signed reports and verifier are in `guard-privacy-0.23.0.1.zip`. The guide includes the verification command.

**Recovery note.** An interrupted two-agent dictionary recovery test and a feedback lock test each failed once in Guard. Both passed on repeat. The causes remain unknown. Keep independent backups.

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

The interface, warnings, reports and Moonpost demos are available in English, Ukrainian, Spanish and German.

## Install

Use the Developer ID DMG on Apple silicon with macOS 14 or later. Finish recordings first. The app displays 0.23.0.1. Its download uses the four-part version 0.23.0.1 for automatic updates. Verify the image in its download folder with the adjacent checksum file.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.23.0.1-arm64-DeveloperID.dmg.sha256
```

Check free space and snapshot coverage after installation. An activity log alone cannot restore a file.
