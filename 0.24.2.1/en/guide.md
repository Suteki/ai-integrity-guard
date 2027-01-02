# AI Integrity Guard · 0.24.2.1

[User guide](https://suteki.github.io/ai-integrity-guard/0.24.2.1/en/) · [Download for Mac](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)


### Getting started

- [Overview](#overview)
- [Install and check coverage](#install)
- [Working with coding agents](#cases)
- [Before you rely on rollback](#limits)

### Example project

- [Keep the route, undo the fuel change](#moonpost)

### How-to guides

- [Agent Auto-Protection](#g-connect)
- [Protected Run](#g-run)
- [Activity Feed](#g-activity)
- [Follow the work](#pulse)
- [Replay](#replay)
- [Session History](#g-history)
- [Restore Points](#g-points)
- [Guard history](#g-storage)
- [Agent Firewall](#g-rules)
- [Decide which requests can proceed](#firewall)
- [Skills](#g-skills)
- [Statistics](#g-reports)
- [Isolation](#g-isolation)
- [Health Check](#g-recovery)
- [Pair with Veil](#connected)
- [Keep a recovery path](#recovery)

### Reference

- [Shortcuts and preferences](#shortcuts)
- [Accessibility](#accessibility)
- [Terminal and MCP](#terminal)
- [CLI reference](#cli-reference)
- [MCP tools](#mcp-tools)
- [Offline mode](#offline)
- [Control a running task](#cancel)
- [Release notes](#release)

<a id="overview"></a>

## Overview

**AI Integrity Guard** is a macOS app that tracks what AI coding agents do and lets you undo unwanted file changes.

Guard can take a local snapshot of your project before an agent starts. As the agent works, you can see which files it changes, which tools it runs and where it connects. Review the differences from one or more sessions and restore only the files you select.

Guard works on its own. Pair it with [Veil](https://suteki.github.io/veil/0.24.2.1/en/) to monitor work on a masked copy of your code.

[GateCheck](https://github.com/Suteki/gatecheck) checks macOS security settings, DNS and Git repositories without changing them.

![From Kiro and five workers to two selected files and a rollback record](../media/en/moonpost.gif)

*Moonpost, flight MP-07. Actual Guard screens with fictional agents and traffic. The demo changes five files on disk and rolls back two. The CPU, quota and token figures are examples.*

<a id="install"></a>

## Install and check coverage

[Download for Mac · 0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

Opening the app again returns to the active window under the same macOS account. CLI and MCP can still run in parallel.

To change the language, open **Settings** and use the globe menu in the upper right.

![Settings](../media/en/appearance.png)

1. Open the signed, notarized DMG for Apple silicon on macOS 14 or later. Drag **AI Integrity Guard** into Applications and launch it there. Keep one active copy. Finish recordings before replacing the app.

   ![1 · AI Integrity Guard](../media/en/welcome.png)

2. In **Settings → Protection**, connect your client. Codex Desktop and CLI, Antigravity, Gemini CLI and Claude Code can send hooks. Confirm trust in the client if prompted, then start a fresh session. For another tool, use **Protected Run** and choose its command.

   ![2 · Agent Auto-Protection](../media/en/protection.png)

3. Open **Health Check** and run **Recovery Test** on disposable files. Check the project folder, storage reserve and capture status before relying on rollback. A connected hook alone does not prove a snapshot exists.

   ![3 · Health Check](../media/en/health.png)

[Agent connections](../media/en/protection.png) · [Session history](../media/en/history.png) · [Live activity](../media/en/activity.png)

<a id="cases"></a>

## Working with coding agents

**Codex is visible. Can I undo its next edit?** Check the [agent connection](../media/en/protection.png) and start a new chat in the project folder. Wait for **Snapshot ready** for that folder. If disk space blocks the snapshot, pause the task. Freeing space later cannot recreate the starting files.

![Agent Auto-Protection](../media/en/protection.png)

**Two agents and I edited the same project.** Select both runs in [Session History](../media/en/history.png). Keep your edits to `config.json` by leaving it unchecked. Preview the rollback of the generated files and confirm that only those paths appear.

![Session History](../media/en/history.png)

**A new skill asks to contact an unfamiliar host.** Deny the pending request if Guard prompts you. Check the [skill’s source and caller](../media/en/skills.png) and compare the host with the service you expected. A shared IP alone cannot identify the caller.

![Skills](../media/en/skills.png)

**Token use jumped overnight.** In [Statistics](../media/en/statistics.png), select the day and compare agents and models. If cached input accounts for most of the increase, check the provider’s billing details before treating the spike as higher spending.

![Statistics](../media/en/statistics.png)

<a id="limits"></a>

## Before you rely on rollback

- Confirm **Snapshot ready** for the exact project. Low space, missing permissions or an unavailable folder can leave only an activity record. Keep an independent backup.
- A folder snapshot can include hidden files and credentials. Protect exported archives. Read reports before sharing. Clearing history can remove the versions needed for recovery.
- Changes made by another process in the same folder can appear in the same diff. Rollback cannot recall uploaded data, undo remote API calls or restore the whole Mac.
- A connection can carry many requests. Encrypted traffic, child processes and tools outside supported hooks may be only partly visible. Use an isolated guest for work that must not reach the original.

![Log only · No snapshot](../media/en/space.png)

<a id="moonpost"></a>

## Keep the route, undo the fuel change

In the Moonpost demo, an agent improves a delivery route but also cuts the fuel reserve and leaves a debug file behind. Keep the new route and undo the two unwanted changes.

[Download Moonpost](../examples/moonpost-guard.zip) and extract it in a new folder. You can run this exercise without a model account. The included README explains the copy command.

1. Press **⌘N**, select only `Moonpost/Before`, choose **Custom command** and enter the following line.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

![1 · Protected Run](../media/en/launch.png)

2. Choose **Prepare Run**. Check the path and initial snapshot, then choose **Run**. Open the [session](../media/en/session.png) and inspect the [file diff](../media/en/files.png). There are 48 parcels and three stops, but only 5% fuel in reserve.

   ![2 · Session History · Moonpost](../media/en/session.png) ![2 · Files → Before / After / Diff](../media/en/files.png)

3. Select just `flight.json` and `debug.trace`. Choose **Preview Rollback… → Safe**. Expect one replacement and one deletion. Cancel if you see other paths.

   ![3 · Safe preview with one replacement and one deletion](../media/en/rollback.png)

4. Choose **Roll Back · 2**. Check [the rollback record](../media/en/result.png). The reserve is back at 20%. The trace is gone. The route, map and test stay in place.

   ![4 · Session History · Moonpost](../media/en/result.png)

You can also inspect [a live batch in Agent Pulse](../media/en/batch.png). For several runs, select them in **Session History** and review the combined preview. Safe mode skips conflicts, gaps and uncertain ownership. Check overlapping edits before choosing a different policy. Create a restore point before starting work that spans multiple agents.

![Select Sessions → View changes → Preview Rollback](../media/en/batch.png)

<a id="g-connect"></a>

## Agent Auto-Protection

**Settings → Protection → Agent Auto-Protection** · Enabled by default for connected agents. Clearing this box pauses automatic recording and address checks. Reconnecting preserves your choice.

![Settings → Protection → Agent Auto-Protection](../media/en/paused.png)

Try the integration in a disposable project first. Ask the agent to create a single file called `check.txt` and open the corresponding entry in Guard.

1. **Settings → Protection → Agent Auto-Protection → Connect** (⌘,). Connect each client you use, then start a fresh session.

2. **Check channel**. A successful check only confirms communication. It creates no snapshot.

   ![1–2 · Agent Auto-Protection](../media/en/protection.png)

3. Before giving the agent your real project, look for **Snapshot ready**.

   ![3 · Snapshot ready](../media/en/session.png)

### Client

- **Codex Desktop / CLI** · Accept the Guard commands in Hooks. The recording covers the prompt through reported completion.
- **Antigravity** · Intermediate model calls can belong to the same recording. Wait for the main request to finish.
- **Gemini CLI** · Check the beginning and end of the agent turn, or the end of the session.
- **Claude Code** · Check the prompt and the stop, failure or session end event.

**Log only · No snapshot**. Check the free space reserve or try a smaller folder. A log alone cannot restore files.

![Log only · No snapshot](../media/en/space.png)

**Disconnect**. Wait for the current task to finish before disconnecting the client.

<a id="g-run"></a>

## Protected Run

For a repeatable test, choose an empty folder outside the repository. Run `touch check.txt` once. Expect exactly one new file.

1. **⌘N → Choose Folder → Custom command**. Choose a noninteractive command without passwords or keys.

   ![1 · Protected Run](../media/en/launch.png)

2. **Protect Another Folder**. Check hidden files and any additional folders.

   ![2 · Protect Another Folder](../media/en/folders.png)

3. **Prepare Run → Run** → Files → Diff

   ![3 · Files → Before / After / Diff](../media/en/files.png)

**Settings → Integrations → Add Custom Agent**. Choose the agent executable. A shared interpreter such as Node.js can also match unrelated work.

**Cursor / GitHub Copilot** · **Integrations → Copy Event Settings**. Review the snippet and merge the relevant entries into your client settings. Copying alone does nothing. Events alone provide no snapshot.

![Settings → Integrations → Add Custom Agent](../media/en/integrations.png)

**Settings → Monitoring → Detect agent processes in the background**. Folder events can’t identify who changed a file. Create a restore point before making changes.

![Settings → Monitoring → Detect agent processes in the background](../media/en/monitoring.png)

<a id="g-activity"></a>

## Activity Feed

Suppose a process reads a file while another sends data. Establish who started each process before interpreting the overlap.

1. **⇧⌘L → Agent Pulse → Tree**. Search by PID and open the child node. Check its parent and elapsed time.

   ![1 · Agent Pulse](../media/en/tree.png)

2. **Resources**. Agent totals include child processes. Bars are relative to the largest value in each column.

   ![2 · Resources](../media/en/resources.png)

3. **Destinations**. Arrows show traffic direction. A shared address does not establish communication between agents.

   ![3 · Destinations](../media/en/destinations.png)

4. **⇧⌘A → Activity Feed → 15 min → Pause**. Pause affects only the display. Recording continues.

5. **Show only flagged entries** · Path, agent or address

   ![4–5 · Activity Feed](../media/en/activity.png)

**Network → Diagnostics for this run** · Received / Sent / Connections / Integration requests

![Network → Diagnostics for this run](../media/en/session.png)

<a id="pulse"></a>

## Follow the work

![Agent Pulse](../media/en/tree.png)

In **Agent Pulse**, open a node for its parent, observed activity, time and available file or network details. In the replay Kiro delegates through RTK and an anonymizer to Codex, Antigravity, Claude Code and two local workers named Qwen3 and Qwen4. The downloadable exercise uses a single local command.

![Agent Pulse · PID](../media/en/processes.png) ![Agent Pulse · Follow the work](../media/en/board.png)


- Compare [resource use](../media/en/resources.png) by process. Use Timeline to see when work overlapped, or Destinations to group connections. Hide unused views in Settings.

![Resources](../media/en/resources.png) ![Agent Pulse · Activity Feed](../media/en/timeline.png) ![Destinations](../media/en/destinations.png) ![Shortcuts and preferences](../media/en/views.png)

- In [Statistics](../media/en/statistics.png), filter the calendar by agent and model. Color identifies the leader, intensity shows combined activity. Compare input, cached tokens, output and reported quotas. RTK savings are estimates where measurements exist. A missing value means Guard lacks a reading.

![Statistics](../media/en/statistics.png)

- Review [flagged activity](../media/en/suspicious.png) and [skills](../media/en/skills.png). A download passed directly to an interpreter merits investigation. Inspect the source, files and caller before removing a skill. A warning alone cannot establish intent.

![Security → Activity](../media/en/suspicious.png) ![Skills](../media/en/skills.png)

<a id="replay"></a>

## Replay

**All groups → Group by app** · Compare all groups or combine processes by app. Two PIDs can belong to one chat.

![Agent Pulse · Follow the work](../media/en/board.png)

**⌥⌘L** · **Observe in Full Screen** · Move the window to your display first. Press Esc to return.

### Agent Pulse → Map → Replay

Choose an agent, project and channels. Click the timeline or press ← and → with the timeline focused. Space starts or pauses playback. Switching views keeps your place.

![Replay](../media/en/replay.png)

**Pause on risks** · Pauses playback at a flagged event. Recording continues.

**Add bookmark → Bookmarks** · Save the current event and revisit it from the adjacent menu. Clearing history removes bookmarks.

![Replay](../media/en/clock.png)

### Selected interval

**Compare → Events** · Set A and B or hold Shift while dragging. Event filters narrow the list. Compare the first and last available snapshots in the interval. Their difference cannot establish who edited a file or when.

**Compare → Snapshots → Preview Rollback** · In the main window select complete sessions with both snapshots. Event filters do not limit the files. Check each path and deselect unwanted changes before confirming. Guard skips conflicts.

![Compare → Events](../media/en/interval.png)

**Report** · Export the selection or visible time range to PDF or TXT.

![Statistics · PDF](../media/en/summary.png)

<a id="g-history"></a>

## Session History

If two agents changed `route.json`, pause both writers and save your own edits elsewhere.

1. **⌘2 → ⌘F** · Project, file, agent or PID. Sessions without snapshots are in the log. They cannot confirm that files stayed unchanged.

   ![1 · Session History](../media/en/history.png)

2. **Change Map** → `route.json`

   ![2 · Change Map](../media/en/session.png)

3. **Files → Before / After / Diff**. Check whether the later edit includes a change you want to keep.

   ![3 · Files → Before / After / Diff](../media/en/files.png)

4. **Select Sessions → View changes → Preview Rollback** (⇧⌘R). Select both runs. Clear the filters and check every selected path, including deletions, before confirming.

   ![4 · Select Sessions → View changes → Preview Rollback](../media/en/batch.png)

### Preview Rollback

- **Safe**. Skips conflicts, gaps and uncertain authorship.
- **Merge Edits**. Keeps compatible text edits. Skips unresolved files.
- **Full Restore**. Restores each project to the start of the earliest selected session. This can overwrite newer work.

![Session History](../media/en/rollback.png)

**Undo Rollback**. To reverse a rollback, open its new entry, preview the reverse plan and confirm. For multiple projects, review each entry separately.

![Session History · Moonpost](../media/en/result.png)

<a id="g-points"></a>

## Restore Points

Save a baseline before a migration. Include a date in the name.

1. **⇧⌘S → Restore point name → Save Restore Point**. Wait for other writers to stop. Check the folder and skipped items.

   ![1 · Restore Points](../media/en/point.png)

2. **Restore Points → Compare with Mac**. After the migration, inspect the differences and select only the paths you intend to restore.

   ![2 · Files → Before / After / Diff](../media/en/files.png)

3. **Settings → Storage → Schedule while Guard is running → Choose Folder for Schedule**. Choose an interval and keep Guard running.

   ![3 · Settings → Storage → Manage data](../media/en/storage.png)

4. **Choose External Storage**. Use a supported drive at least as large as the internal disk. Keep it connected to read its versions.

   ![4 · Choose External Storage](../media/en/drives.png)

**Start Time Machine Backup**. Set up a Time Machine disk in System Settings first. Guard restore points work independently.

<a id="g-storage"></a>

## Guard history

Before changing Macs, finish active recordings and connect any drives that hold saved versions.

1. **Settings → Storage → Manage data** · Guard history

   ![1 · Settings → Storage → Manage data](../media/en/storage.png) ![1 · Guard history](../media/en/archive.png)

2. **Export → I saved the key → Choose folder and export**. Save the archive outside the project.

   ![2 · Export → I saved the key → Choose folder and export](../media/en/export.png)

3. **Import → Choose archive → Archive key → Verify archive**. Keep the key and archive apart. Verify the archive before clearing history.

4. **Import**. Import only your own archive. Projects stay untouched.

   ![3–4 · Import → Choose archive → Archive key → Verify archive](../media/en/import.png)

**Clear all**. Clearing includes pinned points and linked versions on connected disks.

![Clear all](../media/en/clear.png)

<a id="g-rules"></a>

## Agent Firewall

Test with a fictional domain before deciding how long to allow a real service.

1. **Security → Agent Firewall → Smart Protection**. Only supported tool calls and the managed tunnel are covered.

   ![1 · Agent Firewall](../media/en/firewall.png)

2. **Risk list → Ask**. Add `orbit.example`. The rule also covers `data.orbit.example`.

   ![2 · Risk list → Ask](../media/en/threats.png)

3. **Allow once / Current session**. One call or connection, or until this turn or protected run ends.

   ![3 · Allow once / Current session](../media/en/prompt.png)

4. **Exceptions → Revoke**. Explicit blocks take priority.

   ![4 · Exceptions → Revoke](../media/en/access.png)

**Add rule → Destination → Port → Duration** · For 1 hour / For 24 hours

![Add rule → Destination → Port → Duration](../media/en/firewall.png)

**Risk list → File** · Import / Export personal list / Export full list

**HaGeZi TIF Mini** · Download → Apply → Update every 8 hours

![HaGeZi TIF Mini](../media/en/threats.png)

**Manage HTTPS → Close connection**. For a protected command, use a client that supports an authenticated CONNECT proxy. This may interrupt a transfer. The agent can reconnect.

![Manage HTTPS → Close connection](../media/en/connection.png)

**Agent blocklist → Block folder**. The folder and its contents are blocked from the next protected launch. Rules apply to all agents in protected launches. Permissions for other apps stay the same.

![Agent blocklist → Block folder](../media/en/blocks.png)

<a id="firewall"></a>

## Decide which requests can proceed

![A request for a fictional subdomain matches the parent domain](../media/en/prompt.png)

Under **Security → Agent Firewall**, choose **Smart Protection**. In **Security → Risk list**, choose **Ask**. Open the [destination list](../media/en/threats.png), add `orbit.example` and choose the prompt policy for supported tool calls. In this example `data.orbit.example` matches the rule. Block the call or allow it once, for this session, or through a saved rule. Remove a standing exception when it is no longer needed.

![Agent Firewall](../media/en/firewall.png) ![Risk list → Ask](../media/en/threats.png)

- Use **Monitoring** to observe matches, **Ask First** to review unknown destinations or **Lockdown** to restrict covered requests to explicit permissions. Scope a rule to the intended host, port, agent and duration. Use **File** to import or export a list. A URL contributes only its host. Review the optional HaGeZi list before applying it or turning on automatic refresh.
- For a compatible protected command, enable **Manage HTTPS**. The client needs an authenticated CONNECT proxy. [Close connection](../media/en/connection.png) ends a managed flow. Add a block rule to prevent a new covered connection. The picture uses a simulated flow.
- Check [file and folder rules](../media/en/access.png) separately. Look at the [active protection mode](../media/en/firewall.png) before running an agent.

![Manage HTTPS → Close connection](../media/en/connection.png) ![Exceptions → Revoke](../media/en/access.png)

**This build has no system network filter.** Rules cover supported client hooks and the managed tunnel. Other traffic may pass. Leave corporate security tools, VPNs and device management in place.

<a id="g-skills"></a>

## Skills

When an unfamiliar script runs, compare the skill path in the event with its installed copies.

![Skills](../media/en/groups.png)

1. **⇧⌘K → Skills → Library** · Search skills

   ![1 · ⇧⌘K → Skills → Library](../media/en/library.png)

2. **Security → Skills → Check now**. Guard checks instructions and scripts locally without running them. Review flags in context. A scan with no matches cannot guarantee safety.

3. **Scan on launch**. Expand a warning. Read the file and line in context and review any skipped files.

   ![2–3 · Skills](../media/en/skills.png)

4. **Library → Move to Trash**. Wait until the skill is idle. Removing a copy affects its entire folder and all agents sharing it. Restore it from the Trash if necessary.

   ![4 · ⇧⌘K → Skills → Library](../media/en/library.png)

**Security → Activity** · Download piped to an interpreter / Startup or hook changes / Address on risk list

![Security → Activity](../media/en/suspicious.png)

<a id="g-reports"></a>

## Statistics

For a usage spike, compare the same day with and without cached input.

1. **⇧⌘U → Agents and models → Excluding cache**. Choose Sessions in the calendar for sources without token counts.

2. **Activity calendar → Daily / Weekly / Cumulative** · Show ranking

3. **Data sources and quotas**. Quotas are independent of the selected period.

   ![1–3 · Statistics](../media/en/statistics.png)

4. **Report → Report contents → Show charts → PDF / TXT**

   ![4 · Statistics · PDF](../media/en/summary.png)

**Overview → Report → Full report**. Select just the sections you need or the full report. Review the preview before sharing.

![Statistics · TXT](../media/en/text.png)

<a id="g-isolation"></a>

## Isolation

Allow room for a 64 GiB guest disk and its working copy. Use a test project without secrets.

1. **Isolation → Create from IPSW → Empty Folder → Set Up Base System**. Install your tools and shut down the guest.

2. **Choose Project → Run a Separate Copy**. Check hidden files in `Input`. Run the agent inside the guest. Save results under `Export/Project` or `Export/Other` and shut down the guest.

   ![1–2 · Isolation → Create from IPSW → Empty Folder → Set Up Base System](../media/en/isolation.png)

3. **Review Selection → Project files only**. Check relative paths and the import plan before confirming.

4. **All changes → Choose Destination for Other Results**. Choose a separate folder for additional results.

   ![3–4 · Review Selection → Project files only](../media/en/guest-import.png)

<a id="g-recovery"></a>

## Health Check

If an agent appears without a usable snapshot, check protection before the next request.

1. **Settings → Health Check → Protection Score · 24 hours**. Share of completed automatic recordings with full snapshots.

2. **Recovery Test**. The test uses a temporary project. A successful test does not verify earlier snapshots.

3. **History and Keychain**. Check access to the key and journal.

   ![1–3 · Health Check](../media/en/health.png)

4. **Export diagnostics**. Only check results and counts. No paths, file contents or keys.

   ![4 · JSON · Health Check](../media/en/diagnostics.png)

**Settings → Health Check → Export appearance / Import appearance**

<a id="connected"></a>

## Pair with Veil

Prepare a masked copy in Veil, enable Guard protection and verify the session in Agent Pulse. [Inspect the handoff](../media/en/handoff.png) for reported commands, attempts to reach the original and denials. The separate Codex example records three commands, one attempt to reach the source and one reported denial. The access count depends on paths the client reports. Review restored names in Veil and save the proposal separately. Decide what to commit in your own repository.

![AI Integrity Guard · Agent Pulse](../media/en/handoff.png)

<a id="recovery"></a>

## Keep a recovery path

In **Restore Points**, save the working state of a folder before a long task. In **Settings → Storage**, check retention and free space or select external storage. A scheduled snapshot requires Guard to be running. A Time Machine backup is a separate recovery option.

![Restore Points](../media/en/point.png) ![Settings → Storage → Manage data](../media/en/storage.png)

Use **Manage data…** to export encrypted history. Store the key separately and verify the archive before clearing anything. Import only archives you trust. For a report, choose the sections you want to share instead of exporting the history.

![Guard history](../media/en/archive.png) ![Manage data…](../media/en/export.png)

<a id="shortcuts"></a>

## Shortcuts and preferences

Use these shortcuts in the app. Close any open dialog first. Search works within the current list.

- `⌘,` · Settings
- `⌘1` · Overview
- `⌘2` · Session History
- `⌘N` · Protected Run
- `⇧⌘S` · Create Restore Point
- `⌥⌘G` · Protection Center
- `⌥⌘L` · Open Agent Overview in a Separate Window
- `⇧⌘L` · Agent Map
- `⇧⌘A` · Activity Feed
- `⇧⌘U` · Statistics
- `⇧⌘K` · Skills

![Shortcuts and preferences](../media/en/views.png)

### Settings → Appearance

System · Light · Dark · MIL

![Settings → Appearance](../media/en/appearance.png)

### AI Integrity Guard → Check for Updates…

Finish running tasks and save your work before installing an update. Reopen the app from Applications and check the version.

![AI Integrity Guard → Check for Updates…](../media/en/updates.png)

### AI Integrity Guard → Send Feedback…

Include the version, steps and expected result. Remove private paths, keys and project text before sending.

![AI Integrity Guard → Send Feedback…](../media/en/feedback.png)

<a id="accessibility"></a>

## Accessibility

**Settings → Appearance → Accessibility** · Choose a color vision profile or monochrome. Turn on shapes and increase contrast. Each app has its own settings.

![Accessibility](../media/en/appearance.png)

**Color palette**

- Protanopia · Red

- Deuteranopia · Green

- Tritanopia · Blue

- Monochrome

- Use shapes and patterns

- Increase contrast

<a id="terminal"></a>

## Terminal and MCP

Use the executable that owns the running channel. These commands check registration, storage and recovery.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

![CLI · --help](../media/cli.png)

Open **Settings → Health Check → Set up MCP**, select the client and review the configuration. Restart the client and call `guard_status`. For `guard_preflight`, enable **Protected tasks with approval** and restart the client. A protected start requires a complete snapshot and your approval within 90 seconds. The report preview lets you export PDF or TXT.

![Health Check](../media/en/health.png) ![AI Integrity Guard · MCP](../media/en/mcp.png)

<a id="cli-reference"></a>

## CLI reference

Run each example in Terminal. Replace uppercase placeholders with your values. Quote paths with spaces.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

![CLI · --help](../media/cli.png)

| Command | Result |
| --- | --- |
| `--version` · `--help` | Check the installed version and accepted arguments. |
| `--status` | Channel, hooks and disk space. If `mismatch` appears, use the running copy. |
| `--health-json` | Active recordings and snapshot coverage. The journal may require Keychain access. |
| `--activity [AGENT]` | Completed automatic runs started in the last 24 hours. Missing bytes mean no measurement. |
| `--usage` | Today's tokens, active sessions and cached quotas. |
| `--recovery-test` | Test recovery with temporary files. |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | Save a summary to a new file. |
| `--mcp-config [--with-journal] [--workflow]` | Print the client configuration. Restart the client after changing it. |
| `--mcp [--with-journal] [--workflow]` | Local server over standard input and output. Control-D ends a manual test. |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

A single file changed in two runs counts twice. With no starting snapshot, a run can undercount changes. Check coverage before interpreting a zero.

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

Relay a trusted local server. Save the old configuration, replace only the command and arguments, restart and check Agent Pulse. Restore the original entry to disconnect.

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

Clients can forward results. Keep secrets out of arguments.

<a id="mcp-tools"></a>

## MCP tools

Print the client configuration. Restart the client after changing it.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

![AI Integrity Guard · MCP](../media/en/mcp.png)

### Codex · TOML

```toml
[mcp_servers.guard]
command = "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
args = ["--mcp"]
```

| Access | Result |
| --- | --- |
| `guard_status` | Channel, hooks and disk space. If `mismatch` appears, use the running copy. |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | Result |
| --- | --- |
| `guard_coverage` | Active recordings and snapshot coverage. The journal may require Keychain access. |
| `guard_activity {"agent":"Codex"}` | Completed automatic runs started in the last 24 hours. Missing bytes mean no measurement. |
| `guard_usage` | Today's tokens, active sessions and cached quotas. |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | Text or base64 PDF. |

![Statistics · TXT](../media/en/text.png)

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Result |
| --- | --- |
| `guard_preflight` | Check readiness before edits. |
| `guard_start` | Choose and approve the folder. Wait for `"snapshot": "complete"`. |
| `guard_finish` | Finish on the same server and review in Guard. No rollback occurs. |

![Session History](../media/en/session.png)

If `"ready": false`, check the signed Guard app, storage and active recordings before retrying. After a disconnect, inspect the initial snapshot in Guard. For a Veil task use `veil_start` alone.

Clients can forward results. Keep secrets out of arguments.

These settings govern this server only. Review the client’s other file and shell permissions separately.

### If a tool is missing

In the existing entry, replace the arguments instead of adding a second server. Restart the client and list the tools. Check the executable path after an update. Remove that entry and restart to disconnect.

<a id="offline"></a>

## Offline mode

Open **Settings → Privacy** to see what stays on your Mac, when the app connects and how to check the installed copy. Turn on **Offline mode** to pause update checks, downloads, remote integrity checks and feedback. You can still verify the local signature. Guard also pauses threat list refreshes, IP lookups and new connections through its managed tunnel.

![Offline mode](../media/en/privacy.png)

Enable it separately in each app. It does not isolate other agents, browsers or system services. Turn it off to receive updates again.

<a id="cancel"></a>

## Control a running task

- Snapshot and rollback preparation show the current step and elapsed time. Cancel or press Esc before restoration starts. Guard finishes a journal commit or a file restore once it starts.
- A protected CLI or MCP start requires a complete baseline and a local decision within 90 seconds. A disconnected caller loses the pending request.
- Cancelling a Time Machine wait returns control to Guard. The backup can continue in macOS. Other agents keep their recordings.

![Control a running task](../media/en/cancel.png)

Review active tasks before quitting. Open Guard manually to resume protection. Authorize Keychain access in the main window before requesting journal summaries.

<a id="release"></a>

## Release notes

[Release notes · v0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

[Agent Auto-Protection](#g-connect) · Enabled by default for connected agents. Clearing this box pauses automatic recording and address checks. Reconnecting preserves your choice.

![Agent Auto-Protection](../media/en/protection.png)

[Replay](#replay) · Compare all groups or combine processes by app. Two PIDs can belong to one chat.

![Replay](../media/en/replay.png)

[Accessibility](#accessibility) · Choose a color vision profile or monochrome. Turn on shapes and increase contrast. Each app has its own settings.

![Accessibility](../media/en/appearance.png)

### Install


Use the Developer ID DMG on Apple silicon with macOS 14 or later. Finish recordings first. The app displays 0.24.2.1. Its download uses the four-part version 0.24.2.1 for automatic updates. Verify the image in its download folder with the adjacent checksum file.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Check free space and snapshot coverage after installation. An activity log alone cannot restore a file.

![AI Integrity Guard → Check for Updates…](../media/en/updates.png)
