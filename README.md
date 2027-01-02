# AI Integrity Guard

[![Release 0.25.1](badges/en/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Tests 457/457](badges/en/total.svg)](#security-and-transparency) [![Tested separately 5/5](badges/en/separate.svg)](#security-and-transparency) [![Security & privacy 8/8](badges/en/checks.svg)](#security-and-transparency) [![macOS Notarized](badges/en/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Reports Signed](badges/en/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[Developer checks and release history](#security-and-transparency)

**English** · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[User guide](https://suteki.github.io/ai-integrity-guard/0.25.1/en/)** · [Download for Mac](https://github.com/Suteki/ai-integrity-guard/releases) · [Release notes · 0.25.1](NOTES.md)

**AI Integrity Guard** is a macOS app that tracks what AI coding agents do and lets you undo unwanted file changes.

Guard can take a local snapshot of your project before an agent starts. As the agent works, you can see which files it changes, which tools it runs and where it connects. Review the differences from one or more sessions and restore only the files you select.

Guard works on its own. Pair it with [Veil](https://github.com/Suteki/veil) to monitor work on a masked copy of your code.

[GateCheck](https://github.com/Suteki/gatecheck) checks macOS security settings, DNS and Git repositories without changing them.

[First run](#install-and-check-coverage) · [Everyday tasks](#working-with-coding-agents) · [Try Moonpost](#keep-the-route-undo-the-fuel-change) · [Veil + Guard](#pair-with-veil) · [CLI / MCP](#terminal-and-mcp)

![From Kiro and five workers to two selected files and a rollback record](media/en/moonpost.gif)

*Moonpost, flight MP-07. Actual Guard screens with fictional agents and traffic. The demo changes five files on disk and rolls back two. The CPU, quota and token figures are examples.*

Moonpost uses fictional data, including the session and card identifiers.

## Install and check coverage

To change the language, open **Settings** and use the globe menu in the upper right.

1. Open the signed, notarized DMG for Apple silicon on macOS 14 or later. Drag **AI Integrity Guard** into Applications and launch it there. Keep one active copy. Finish recordings before replacing the app.
2. In **Settings → Protection**, connect your client. Codex Desktop and CLI, Antigravity, Gemini CLI and Claude Code can send hooks. Confirm trust in the client if prompted, then start a fresh session. For another tool, use **Protected Run** and choose its command.
3. Open **Health Check** and run **Recovery Test** on disposable files. Check the project folder, storage reserve and capture status before relying on rollback. A connected hook alone does not prove a snapshot exists.

[Agent connections](media/en/protection.png) · [Session history](media/en/history.png) · [Live activity](media/en/activity.png)

**Settings → Protection → Agent Auto-Protection**

On a new installation the box is checked. Connect each client separately. Uncheck it to pause automatic snapshots and address checks from these clients. Guard asks before ending active recordings. To leave protection running, choose **Keep in Background** when closing the window. After you quit Guard, open it manually to resume automatic startup.

![Install and check coverage](media/en/protection.png)

[Agent Auto-Protection](media/en/integrations.png) · [Monitoring](media/en/monitoring.png)

## Working with coding agents

**Codex is visible. Can I undo its next edit?** Check the [agent connection](media/en/protection.png) and start a new chat in the project folder. Wait for **Snapshot ready** for that folder. If disk space blocks the snapshot, pause the task. Freeing space later cannot recreate the starting files.

**Two agents and I edited the same project.** Select both runs in [Session History](media/en/history.png). Keep your edits to `config.json` by leaving it unchecked. Preview the rollback of the generated files and confirm that only those paths appear.

**A new skill asks to contact an unfamiliar host.** Deny the pending request if Guard prompts you. Check the [skill’s source and caller](media/en/skills.png) and compare the host with the service you expected. A shared IP alone cannot identify the caller.

**Token use jumped overnight.** In [Statistics](media/en/statistics.png), select the day and compare agents and models. If cached input accounts for most of the increase, check the provider’s billing details before treating the spike as higher spending.

![Activity Feed](media/en/suspicious.png)

## Security and transparency

**0.25.1 · 2027-01-02** · All 457 tests passed. The 5 tests skipped in the signed run passed separately. The table below shows the original signed results.

The developer signs a summary of test counts, stress tests, security and privacy checks for this installer. Skipped tests are counted separately.

These developer checks cover the listed builds and scenarios. They cannot rule out data transfers in other workflows or inspect encrypted traffic. No independent certification is implied.

| Release | Build | Tests · passed | Skipped | Security & privacy | Reports |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### Offline mode

Open **Settings → Privacy** to see what stays on your Mac, when the app connects and how to check the installed copy. Turn on **Offline mode** to pause update checks, downloads, remote integrity checks and feedback. You can still verify the local signature. Guard also pauses threat list refreshes, IP lookups and new connections through its managed tunnel.

Enable it separately in each app. It does not isolate other agents, browsers or system services. Turn it off to receive updates again.

![Offline mode](media/en/privacy.png)

### Verify the installer

Download the DMG and `guard-privacy-0.25.1.zip` for the same release. Extract the ZIP into an empty folder and put the DMG in that folder. Confirm the public key fingerprint through a separate trusted channel. Run the commands there in Terminal. If any check fails, stop.

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[Accessibility](media/en/appearance.png)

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

[Protected Run](media/en/launch.png)

## Follow the work

![Kiro, RTK, an anonymizer and five worker branches in Agent Pulse](media/en/tree.png)

In **Agent Pulse**, open a node for its parent, observed activity, time and available file or network details. In the replay Kiro delegates through RTK and an anonymizer to Codex, Antigravity, Claude Code and two local workers named Qwen3 and Qwen4. The downloadable exercise uses a single local command.

- Compare [resource use](media/en/resources.png) by process. Use Timeline to see when work overlapped, or Destinations to group connections. Hide unused views in Settings.
- In [Statistics](media/en/statistics.png), filter the calendar by agent and model. Color identifies the leader, intensity shows combined activity. Compare input, cached tokens, output and reported quotas. RTK savings are estimates where measurements exist. A missing value means Guard lacks a reading.
- Review [flagged activity](media/en/suspicious.png) and [skills](media/en/skills.png). A download passed directly to an interpreter merits investigation. Inspect the source, files and caller before removing a skill. A warning alone cannot establish intent.

In the live tree, select **All groups** or **Group by app**. Press ⌥⌘L, move the overview to the desired display and choose **Observe in Full Screen**. Press Esc to return.

Open a text diff and use **Changes only** and **Show whitespace** to find invisible edits. Choose a color vision profile or enable shapes and patterns under **Appearance → Accessibility**.

In **All groups**, turn on **Only active** to keep active branches and their parents in view. Move the window to the display you want and open a card full screen. Esc brings you back. **Minimize to strip** keeps monitoring on. Click a minimized group or choose **Restore all**.

Open the RTK or bash card to see the command summary and, when available, the test name. An ellipsis hides arguments. For a connection, check the PID and protocol. A matching address and port or a simultaneous model request is a clue, not proof of why data moved. Before sharing your screen, turn off **Show task details in Agent Pulse**.

![Command summary](media/en/command.png)

![Network connection](media/en/destination.png)

### Investigate a change between two events

**Agent Pulse → Map → Replay**

Select an agent or project. Drag the cursor to a file change and switch views to compare network activity at the same time. Save the event as a bookmark. **Pause on risks** stops playback while recording continues.

**Compare → Snapshots**

Hold Shift and drag to mark A and B. Compare the events or use **Report** to export PDF or TXT totals. In the main window, select complete sessions and preview the rollback. Snapshots cover whole sessions. Event filters do not narrow the file selection.

Set A and B from bookmarks. In **Compare → Files**, click a file event to jump to it, even without a snapshot. The risk count and report follow the interval. Comparing contents requires snapshots. Filters do not limit rollback to the visible files.

![Replay](media/en/review.gif)

[Overview](media/en/replay.png) · [Replay · Compare](media/en/interval.png) · [Replay · Files](media/en/interval-files.png) · [Shortcuts and preferences](media/en/views.png)

## Decide which requests can proceed

![A request for a fictional subdomain matches the parent domain](media/en/prompt.png)

Under **Security → Agent Firewall**, choose **Smart Protection**. In **Security → Risk list**, choose **Ask**. Open the [destination list](media/en/threats.png), add `orbit.example` and choose the prompt policy for supported tool calls. In this example `data.orbit.example` matches the rule. Block the call or allow it once, for this session, or through a saved rule. Remove a standing exception when it is no longer needed.

- Use **Monitoring** to observe matches, **Ask First** to review unknown destinations or **Lockdown** to restrict covered requests to explicit permissions. Scope a rule to the intended host, port, agent and duration. Use **File** to import or export a list. A URL contributes only its host. Review the optional HaGeZi list before applying it or turning on automatic refresh.
- For a compatible protected command, enable **Manage HTTPS**. The client needs an authenticated CONNECT proxy. [Close connection](media/en/connection.png) ends a managed flow. Add a block rule to prevent a new covered connection. The picture uses a simulated flow.
- Check [file and folder rules](media/en/access.png) separately. Look at the [active protection mode](media/en/firewall.png) before running an agent.

**This build has no system network filter.** Rules cover supported client hooks and the managed tunnel. Other traffic may pass. Leave corporate security tools, VPNs and device management in place.

## Pair with Veil

Veil → **Privacy Check → Project exclusions → Use .gitignore rules**

Rules apply in subfolders, even to tracked files. Clear this option to scan those files too.

Prepare a masked copy in Veil, enable Guard protection and verify the session in Agent Pulse. [Inspect the handoff](media/en/handoff.png) for reported commands, attempts to reach the original and denials. The separate Codex example records three commands, one attempt to reach the source and one reported denial. The access count depends on paths the client reports. Review restored names in Veil and save the proposal separately. Decide what to commit in your own repository.

![Pair with Veil](media/en/handoff.png)

## Terminal and MCP

Use the executable that owns the running channel. These commands check registration, storage and recovery.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

Open **Settings → Health Check → Set up MCP**, select the client and review the configuration. Restart the client and call `guard_status`. For `guard_preflight`, enable **Protected tasks with approval** and restart the client. A protected start requires a complete snapshot and your approval within 90 seconds. The report preview lets you export PDF or TXT.

![Health Check](media/en/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

Update the same card at each step. Use its 24-character ID or a unique type in the group. Reuse the returned ID. Omit `target` for the MCP server itself. The optional `subject` allows 96 characters and 240 UTF-8 bytes at most. Leave out prompts, secrets, paths and personal data. The label expires after five minutes. Send `clear` without a subject to remove it sooner.

![Agent-reported goal](media/en/goal.png)

[Isolation](media/en/isolation.png)

## Keep a recovery path

In **Restore Points**, save the working state of a folder before a long task. In **Settings → Storage**, check retention and free space or select external storage. A scheduled snapshot requires Guard to be running. A Time Machine backup is a separate recovery option.

Use **Manage data…** to export encrypted history. Store the key separately and verify the archive before clearing anything. Import only archives you trust. For a report, choose the sections you want to share instead of exporting the history.

![Keep a recovery path](media/en/storage.png)

[Guard history](media/en/archive.png) · [Restore Points](media/en/point.png)

## Before you rely on rollback

- Confirm **Snapshot ready** for the exact project. Low space, missing permissions or an unavailable folder can leave only an activity record. Keep an independent backup.
- A folder snapshot can include hidden files and credentials. Protect exported archives. Read reports before sharing. Clearing history can remove the versions needed for recovery.
- Changes made by another process in the same folder can appear in the same diff. Rollback cannot recall uploaded data, undo remote API calls or restore the whole Mac.
- A connection can carry many requests. Encrypted traffic, child processes and tools outside supported hooks may be only partly visible. Use an isolated guest for work that must not reach the original.

![Before you rely on rollback](media/en/space.png)
