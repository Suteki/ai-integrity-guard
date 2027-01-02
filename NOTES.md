# AI Integrity Guard 0.25.0

**English** · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[User guide](https://suteki.github.io/ai-integrity-guard/0.25.0/en/)** · [README](README.md)

AI Integrity Guard records what coding agents change on your Mac. Take a snapshot before work starts, review the file diff and undo only the edits you select.

## New in 0.25.0

- **Set up agents** · Guard will back up existing configuration files before making changes. After updating, restart the client or reconnect MCP.
- **Pause monitoring** → **Resume monitoring** · Finish protected tasks before pausing. Agents will keep running without monitoring, new snapshots or Guard checks. Monitoring stays paused after restart.
- Port 443 is often used for HTTPS. The address and port alone do not reveal the exact purpose.
- In **All groups**, turn on **Only active** to keep active branches and their parents in view. Move the window to the display you want and open a card full screen. Esc brings you back. **Minimize to strip** keeps monitoring on. Click a minimized group or choose **Restore all**.
- Open the RTK or bash card to see the command summary and, when available, the test name. An ellipsis hides arguments. For a connection, check the PID and protocol. A matching address and port or a simultaneous model request is a clue, not proof of why data moved. Before sharing your screen, turn off **Show task details in Agent Pulse**.
- Set A and B from bookmarks. In **Compare → Files**, click a file event to jump to it, even without a snapshot. The risk count and report follow the interval. Comparing contents requires snapshots. Filters do not limit rollback to the visible files.
- `guard_set_goal` · Update the same card at each step. Use its 24-character ID or a unique type in the group. Reuse the returned ID. Omit `target` for the MCP server itself. The optional `subject` allows 96 characters and 240 UTF-8 bytes at most. Leave out prompts, secrets, paths and personal data. The label expires after five minutes. Send `clear` without a subject to remove it sooner.

## Security and privacy checks

**Tests** · 451 passed · 5 skipped

**Security & privacy** · 8/8 · `guard-privacy-0.25.0.zip`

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

Use the Developer ID DMG on Apple silicon with macOS 14 or later. Finish recordings first. The app displays 0.25.0. Its download uses the four-part version 0.25.0.0 for automatic updates. Verify the image in its download folder with the adjacent checksum file.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.0.0-arm64-DeveloperID.dmg.sha256
```

Check free space and snapshot coverage after installation. An activity log alone cannot restore a file.
