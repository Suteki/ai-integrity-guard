# AI Integrity Guard

[![Release 0.23.1.1](badges/en/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Swift tests 315 passed](badges/en/swift.svg)](#security-and-transparency) [![Skipped 5](badges/en/skips.svg)](#security-and-transparency) [![Security & privacy 8/8](badges/en/checks.svg)](#security-and-transparency) [![macOS Notarized](badges/en/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Reports Signed](badges/en/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip)

[Developer checks and release history](#security-and-transparency)

**English** · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[User guide](https://suteki.github.io/ai-integrity-guard/0.23.1.1/en/)** · [Download for Mac](https://github.com/Suteki/ai-integrity-guard/releases) · [Release notes · 0.23.1.1](NOTES.md)

**AI Integrity Guard** is a macOS app that tracks what AI coding agents do and lets you undo unwanted file changes.

Guard can take a local snapshot of your project before an agent starts. As the agent works, you can see which files it changes, which tools it runs and where it connects. Review the differences from one or more sessions and restore only the files you select.

Guard works on its own. Pair it with [Veil](https://github.com/Suteki/veil-releases) to monitor work on a masked copy of your code.

![From Kiro and five workers to two selected files and a rollback record](media/en/moonpost.gif)

*Moonpost, flight MP-07. Actual Guard screens with fictional agents and traffic. The demo changes five files on disk and rolls back two. The CPU, quota and token figures are examples.*

## Install and check coverage

To change the language, open **Settings** and use the globe menu in the upper right.

1. Open the signed, notarized DMG for Apple silicon on macOS 14 or later. Drag **AI Integrity Guard** into Applications and launch it there. Keep one active copy. Finish recordings before replacing the app.
2. In **Settings → Protection**, connect your client. Codex Desktop and CLI, Antigravity, Gemini CLI and Claude Code can send hooks. Confirm trust in the client if prompted, then start a fresh session. For another tool, use **Protected Run** and choose its command.
3. Open **Health Check** and run **Recovery Test** on disposable files. Check the project folder, storage reserve and capture status before relying on rollback. A connected hook alone does not prove a snapshot exists.

[Agent connections](media/en/protection.png) · [Session history](media/en/history.png) · [Live activity](media/en/activity.png)

## Offline mode

Open **Settings → Privacy** to see what stays on your Mac, when the app connects and how to check the installed copy. Turn on **Offline mode** to pause update checks, downloads, remote integrity checks and feedback. You can still verify the local signature. Guard also pauses threat list refreshes, IP lookups and new connections through its managed tunnel.

Enable it separately in each app. It does not isolate other agents, browsers or system services. Turn it off to receive updates again.

## Security and transparency

The developer runs the Swift tests and reports skips separately. Eight checks cover Swift analysis, secrets in the source tree and Git history, dependency advisories, changes to sensitive calls, the privacy manifest, isolated CLI and MCP behavior, and Apple signing and notarization.

These developer checks cover the listed builds and scenarios. They cannot rule out data transfers in other workflows or inspect encrypted traffic. No independent certification is implied.

| Release | Build | Swift tests · passed | Skipped | Security & privacy | Reports |
|---|---:|---:|---:|---:|---|
| [0.23.1.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) | 83 | 315 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/Audit-Summary-0.23.1.1.pdf) |
| [0.23.0.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.0.1) | 79 | 309 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/guard-privacy-0.23.0.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/Audit-Summary-0.23.0.1.pdf) |
| [0.22.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.22.1.0) | 77 | · | · | · | No published report |

The PDF summarizes both apps. The ZIP contains signed reports for this app.

For 0.23.0.1 the Swift counts come from the final test logs. The PDF combines both apps. The ZIP contains signed reports on all eight checks.

### Verify the installer

Download the DMG and `guard-privacy-0.23.1.1.zip` from the same release. Extract the ZIP beside the DMG. The folder contains signed PDF and JSON reports, a software inventory and a standalone verifier. Confirm the public key fingerprint through a separate trusted channel. In Terminal, open the folder containing `verify.py` and run this command with Python 3.10 or later.

```sh
python3 -B verify.py ../AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg . --trusted-key-sha256 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5
```

## Keep the route, undo the fuel change

In the Moonpost demo, an agent improves a delivery route but also cuts the fuel reserve and leaves a debug file behind. Keep the new route and undo the two unwanted changes.

[Download Moonpost](examples/moonpost-guard.zip) and extract it in a new folder. You can run this exercise without a model account. The included README explains the copy command.

1. Press **⌘N**, select only `Moonpost/Before`, choose **Custom command** and enter the following line.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Choose **Prepare Run**. Check the path and initial snapshot, then choose **Run**. Open the [session](media/en/session.png) and inspect the [file diff](media/en/files.png). There are 48 parcels and three stops, but only 5% fuel in reserve.
3. Select just `flight.json` and `debug.trace`. Choose **Preview Rollback… → Safe**. Expect one replacement and one deletion. Cancel if you see other paths.
4. Choose **Roll Back · 2**. Check [the rollback record](media/en/result.png). The reserve is back at 20%. The trace is gone. The route, map and test stay in place.

![Safe preview with one replacement and one deletion](media/en/rollback.png)

You can also inspect [a live batch in Agent Pulse](media/en/batch.png). For several runs, select them in **Session History** and review the combined preview. Safe mode skips conflicts, gaps and uncertain ownership. Check overlapping edits before choosing a different policy. Create a restore point before starting work that spans multiple agents.

## Follow the work

![Kiro, RTK, an anonymizer and five worker branches in Agent Pulse](media/en/tree.png)

In **Agent Pulse**, open a node for its parent, observed activity, time and available file or network details. In the replay Kiro delegates through RTK and an anonymizer to Codex, Antigravity, Claude Code and two local workers named Qwen3 and Qwen4. The downloadable exercise uses a single local command.

- Compare [resource use](media/en/resources.png) by process. Use Timeline to see when work overlapped, or Destinations to group connections. Hide unused views in Settings.
- In [Statistics](media/en/statistics.png), filter the calendar by agent and model. Color identifies the leader, intensity shows combined activity. Compare input, cached tokens, output and reported quotas. RTK savings are estimates where measurements exist. A missing value means Guard lacks a reading.
- Review [flagged activity](media/en/suspicious.png) and [skills](media/en/skills.png). A download passed directly to an interpreter merits investigation. Inspect the source, files and caller before removing a skill. A warning alone cannot establish intent.

## Decide which requests can proceed

![A request for a fictional subdomain matches the parent domain](media/en/prompt.png)

Under **Security → Agent Firewall**, choose **Smart Protection**. In **Security → Risk list**, choose **Ask**. Open the [destination list](media/en/threats.png), add `orbit.example` and choose the prompt policy for supported tool calls. In this example `data.orbit.example` matches the rule. Block the call or allow it once, for this session, or through a saved rule. Remove a standing exception when it is no longer needed.

- Use **Monitoring** to observe matches, **Ask First** to review unknown destinations or **Lockdown** to restrict covered requests to explicit permissions. Scope a rule to the intended host, port, agent and duration. Use **File** to import or export a list. A URL contributes only its host. Review the optional HaGeZi list before applying it or turning on automatic refresh.
- For a compatible protected command, enable **Manage HTTPS**. The client needs an authenticated CONNECT proxy. [Close connection](media/en/connection.png) ends a managed flow. Add a block rule to prevent a new covered connection. The picture uses a simulated flow.
- Check [file and folder rules](media/en/access.png) separately. Look at the [active protection mode](media/en/firewall.png) before running an agent.

**This build has no system network filter.** Rules cover supported client hooks and the managed tunnel. Other traffic may pass. Leave corporate security tools, VPNs and device management in place.

## Pair with Veil

Prepare a masked copy in Veil, enable Guard protection and verify the session in Agent Pulse. [Inspect the handoff](media/en/handoff.png) for reported commands, attempts to reach the original and denials. The separate Codex example records three commands, one attempt to reach the source and one reported denial. The access count depends on paths the client reports. Review restored names in Veil and save the proposal separately. Decide what to commit in your own repository.

## Terminal and MCP

Use the executable that owns the running channel. These commands check registration, storage and recovery.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

In **Settings → Health Check → Set up MCP**, choose an MCP client and review the configuration before connecting it. Restart the client and ask for `guard_preflight`. Enable workflow access only when needed. A protected start requires local approval and a complete baseline. Guard gives you 90 seconds to decide. Export a PDF or TXT report from the report preview.

## Keep a recovery path

In **Restore Points**, save the working state of a folder before a long task. In **Settings → Storage**, check retention and free space or select external storage. A scheduled snapshot requires Guard to be running. A Time Machine backup is a separate recovery option.

Use **Manage data…** to export encrypted history. Store the key separately and verify the archive before clearing anything. Import only archives you trust. For a report, choose the sections you want to share instead of exporting the history.

## Before you rely on rollback

- Confirm **Snapshot ready** for the exact project. Low space, missing permissions or an unavailable folder can leave only an activity record. Keep an independent backup.
- A folder snapshot can include hidden files and credentials. Protect exported archives. Read reports before sharing. Clearing history can remove the versions needed for recovery.
- Changes made by another process in the same folder can appear in the same diff. Rollback cannot recall uploaded data, undo remote API calls or restore the whole Mac.
- A connection can carry many requests. Encrypted traffic, child processes and tools outside supported hooks may be only partly visible. Use an isolated guest for work that must not reach the original.
