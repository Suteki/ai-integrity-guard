# AI Integrity Guard · 0.25.1

[User guide](https://suteki.github.io/ai-integrity-guard/0.25.1/en/) · [Download for Mac](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)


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
- [Agent-reported goal](#g-goal)
- [Command summary · Network connection](#g-command)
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

Guard works on its own. Pair it with [Veil](https://suteki.github.io/veil/0.25.1/en/) to monitor work on a masked copy of your code.

[GateCheck](https://github.com/Suteki/gatecheck) checks macOS security settings, DNS and Git repositories without changing them.

![From Kiro and five workers to two selected files and a rollback record](../media/en/moonpost.gif)

*Moonpost, flight MP-07. Actual Guard screens with fictional agents and traffic. The demo changes five files on disk and rolls back two. The CPU, quota and token figures are examples.* Moonpost uses fictional data, including the session and card identifiers.

<a id="install"></a>

## Install and check coverage

[Download for Mac · 0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

Opening the app again returns to the active window under the same macOS account. CLI and MCP can still run in parallel.

To change the language, open **Settings** and use the globe menu in the upper right.

1. Open the signed, notarized DMG for Apple silicon on macOS 14 or later. Drag **AI Integrity Guard** into Applications and launch it there. Keep one active copy. Finish recordings before replacing the app.
2. In **Settings → Protection**, connect your client. Codex Desktop and CLI, Antigravity, Gemini CLI and Claude Code can send hooks. Confirm trust in the client if prompted, then start a fresh session. For another tool, use **Protected Run** and choose its command.
3. Open **Health Check** and run **Recovery Test** on disposable files. Check the project folder, storage reserve and capture status before relying on rollback. A connected hook alone does not prove a snapshot exists.

[Agent connections](../media/en/protection.png) · [Session history](../media/en/history.png) · [Live activity](../media/en/activity.png)

![Install and check coverage](../media/en/protection.png)

<a id="cases"></a>

## Working with coding agents

**Codex is visible. Can I undo its next edit?** Check the [agent connection](../media/en/protection.png) and start a new chat in the project folder. Wait for **Snapshot ready** for that folder. If disk space blocks the snapshot, pause the task. Freeing space later cannot recreate the starting files.

**Two agents and I edited the same project.** Select both runs in [Session History](../media/en/history.png). Keep your edits to `config.json` by leaving it unchecked. Preview the rollback of the generated files and confirm that only those paths appear.

**A new skill asks to contact an unfamiliar host.** Deny the pending request if Guard prompts you. Check the [skill’s source and caller](../media/en/skills.png) and compare the host with the service you expected. A shared IP alone cannot identify the caller.

**Token use jumped overnight.** In [Statistics](../media/en/statistics.png), select the day and compare agents and models. If cached input accounts for most of the increase, check the provider’s billing details before treating the spike as higher spending.

![Activity Feed](../media/en/suspicious.png)

<a id="limits"></a>

## Before you rely on rollback

- Confirm **Snapshot ready** for the exact project. Low space, missing permissions or an unavailable folder can leave only an activity record. Keep an independent backup.
- A folder snapshot can include hidden files and credentials. Protect exported archives. Read reports before sharing. Clearing history can remove the versions needed for recovery.
- Changes made by another process in the same folder can appear in the same diff. Rollback cannot recall uploaded data, undo remote API calls or restore the whole Mac.
- A connection can carry many requests. Encrypted traffic, child processes and tools outside supported hooks may be only partly visible. Use an isolated guest for work that must not reach the original.

![Before you rely on rollback](../media/en/space.png)

<a id="moonpost"></a>

## Keep the route, undo the fuel change

In the Moonpost demo, an agent improves a delivery route but also cuts the fuel reserve and leaves a debug file behind. Keep the new route and undo the two unwanted changes.

[Download Moonpost](../examples/moonpost-guard.zip) and extract it in a new folder. You can run this exercise without a model account. The included README explains the copy command.

1. Press **⌘N**, select only `Moonpost/Before`, choose **Custom command** and enter the following line.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Choose **Prepare Run**. Check the path and initial snapshot, then choose **Run**. Open the [session](../media/en/session.png) and inspect the [file diff](../media/en/files.png). There are 48 parcels and three stops, but only 5% fuel in reserve.
3. Select just `flight.json` and `debug.trace`. Choose **Preview Rollback… → Safe**. Expect one replacement and one deletion. Cancel if you see other paths.
4. Choose **Roll Back · 2**. Check [the rollback record](../media/en/result.png). The reserve is back at 20%. The trace is gone. The route, map and test stay in place.

![Safe preview with one replacement and one deletion](../media/en/rollback.png)

You can also inspect [a live batch in Agent Pulse](../media/en/batch.png). For several runs, select them in **Session History** and review the combined preview. Safe mode skips conflicts, gaps and uncertain ownership. Check overlapping edits before choosing a different policy. Create a restore point before starting work that spans multiple agents.

<a id="g-connect"></a>

## Agent Auto-Protection

**Set up agents** · Guard will back up existing configuration files before making changes. After updating, restart the client or reconnect MCP.

**Pause monitoring** → **Resume monitoring**

Finish protected tasks before pausing. Agents will keep running without monitoring, new snapshots or Guard checks. Monitoring stays paused after restart.

**Settings → Protection → Agent Auto-Protection** · Enabled by default for connected agents. Clearing this box pauses automatic recording and address checks. Reconnecting preserves your choice.

Try the integration in a disposable project first. Ask the agent to create a single file called `check.txt` and open the corresponding entry in Guard.

1. **Settings → Protection → Agent Auto-Protection → Connect** (⌘,). Connect each client you use, then start a fresh session.
2. **Check channel**. A successful check only confirms communication. It creates no snapshot.
3. Before giving the agent your real project, look for **Snapshot ready**.

### Client

- **Codex Desktop / CLI** · Accept the Guard commands in Hooks. The recording covers the prompt through reported completion.
- **Antigravity** · Intermediate model calls can belong to the same recording. Wait for the main request to finish.
- **Gemini CLI** · Check the beginning and end of the agent turn, or the end of the session.
- **Claude Code** · Check the prompt and the stop, failure or session end event.

**Log only · No snapshot**. Check the free space reserve or try a smaller folder. A log alone cannot restore files.

**Disconnect**. Wait for the current task to finish before disconnecting the client.

![Agent Auto-Protection](../media/en/protection.png)

![Agent Auto-Protection](../media/en/integrations.png)

<a id="g-run"></a>

## Protected Run

For a repeatable test, choose an empty folder outside the repository. Run `touch check.txt` once. Expect exactly one new file.

1. **⌘N → Choose Folder → Custom command**. Choose a noninteractive command without passwords or keys.
2. **Protect Another Folder**. Check hidden files and any additional folders.
3. **Prepare Run → Run** → Files → Diff

**Settings → Integrations → Add Custom Agent**. Choose the agent executable. A shared interpreter such as Node.js can also match unrelated work.

**Cursor / GitHub Copilot** · **Integrations → Copy Event Settings**. Review the snippet and merge the relevant entries into your client settings. Copying alone does nothing. Events alone provide no snapshot.

**Settings → Monitoring → Detect agent processes in the background**. Folder events can’t identify who changed a file. Create a restore point before making changes.

![Protected Run](../media/en/launch.png)

![Session History](../media/en/batch.png)

<a id="g-activity"></a>

## Activity Feed

Suppose a process reads a file while another sends data. Establish who started each process before interpreting the overlap.

1. **⇧⌘L → Agent Pulse → Tree**. Search by PID and open the child node. Check its parent and elapsed time.
2. **Resources**. Agent totals include child processes. Bars are relative to the largest value in each column.
3. **Destinations**. Arrows show traffic direction. A shared address does not establish communication between agents.
4. **⇧⌘A → Activity Feed → 15 min → Pause**. Pause affects only the display. Recording continues.
5. **Show only flagged entries** · Path, agent or address

**Network → Diagnostics for this run** · Received / Sent / Connections / Integration requests

![Activity Feed](../media/en/activity.png)

![Protected Run](../media/en/session.png)

<a id="pulse"></a>

## Follow the work

In **All groups**, turn on **Only active** to keep active branches and their parents in view. Move the window to the display you want and open a card full screen. Esc brings you back. **Minimize to strip** keeps monitoring on. Click a minimized group or choose **Restore all**.

![Kiro, RTK, an anonymizer and five worker branches in Agent Pulse](../media/en/tree.png)

In **Agent Pulse**, open a node for its parent, observed activity, time and available file or network details. In the replay Kiro delegates through RTK and an anonymizer to Codex, Antigravity, Claude Code and two local workers named Qwen3 and Qwen4. The downloadable exercise uses a single local command.

- Compare [resource use](../media/en/resources.png) by process. Use Timeline to see when work overlapped, or Destinations to group connections. Hide unused views in Settings.
- In [Statistics](../media/en/statistics.png), filter the calendar by agent and model. Color identifies the leader, intensity shows combined activity. Compare input, cached tokens, output and reported quotas. RTK savings are estimates where measurements exist. A missing value means Guard lacks a reading.
- Review [flagged activity](../media/en/suspicious.png) and [skills](../media/en/skills.png). A download passed directly to an interpreter merits investigation. Inspect the source, files and caller before removing a skill. A warning alone cannot establish intent.

[Agent-reported goal](#g-goal) · [Command summary · Network connection](#g-command) · [Replay](#replay)

<a id="g-goal"></a>

## Agent-reported goal

[`guard_set_goal`](#mcp-tools) · `--workflow`

Update the same card at each step. Use its 24-character ID or a unique type in the group. Reuse the returned ID. Omit `target` for the MCP server itself. The optional `subject` allows 96 characters and 240 UTF-8 bytes at most. Leave out prompts, secrets, paths and personal data. The label expires after five minutes. Send `clear` without a subject to remove it sooner.

**Agent-reported goal** · `landingReserve`

**Event** · `RouteTests.testReserve`

![Agent-reported goal · landingReserve](../media/en/goal.png)

**Monitoring → Show task details in Agent Pulse**

![Show task details in Agent Pulse](../media/en/monitoring.png)

Moonpost uses fictional data, including the session and card identifiers.

<a id="g-command"></a>

## Command summary · Network connection

Port 443 is often used for HTTPS. The address and port alone do not reveal the exact purpose.

Open the RTK or bash card to see the command summary and, when available, the test name. An ellipsis hides arguments. For a connection, check the PID and protocol. A matching address and port or a simultaneous model request is a clue, not proof of why data moved. Before sharing your screen, turn off **Show task details in Agent Pulse**.

![Command summary · RouteTests.testReserve](../media/en/command.png)

![Network connection · 192.0.2.5:443](../media/en/destination.png)

MCP card ID · [`guard_set_goal`](#mcp-tools)

Moonpost uses fictional data, including the session and card identifiers.

<a id="replay"></a>

## Replay

[Watch demo](../media/en/review.gif)

**All groups → Group by app** · Compare all groups or combine processes by app. Two PIDs can belong to one chat.

**⌥⌘L** · **Observe in Full Screen** · Move the window to your display first. Press Esc to return.

### Agent Pulse → Map → Replay

Choose an agent, project and channels. Click the timeline or press ← and → with the timeline focused. Space starts or pauses playback. Switching views keeps your place.

**Pause on risks** · Pauses playback at a flagged event. Recording continues.

**Add bookmark → Bookmarks** · Save the current event and revisit it from the adjacent menu. Clearing history removes bookmarks.

### Selected interval

**Compare → Events** · Set A and B or hold Shift while dragging. Event filters narrow the list. Compare the first and last available snapshots in the interval. Their difference cannot establish who edited a file or when.

**Compare → Snapshots → Preview Rollback** · In the main window select complete sessions with both snapshots. Event filters do not limit the files. Check each path and deselect unwanted changes before confirming. Guard skips conflicts.

**Report** · Export the selection or visible time range to PDF or TXT.

Set A and B from bookmarks. In **Compare → Files**, click a file event to jump to it, even without a snapshot. The risk count and report follow the interval. Comparing contents requires snapshots. Filters do not limit rollback to the visible files.

![Replay](../media/en/replay.png)

![Replay · Compare](../media/en/interval.png)

![Replay · Files](../media/en/interval-files.png)

<a id="g-history"></a>

## Session History

If two agents changed `route.json`, pause both writers and save your own edits elsewhere.

1. **⌘2 → ⌘F** · Project, file, agent or PID. Sessions without snapshots are in the log. They cannot confirm that files stayed unchanged.
2. **Change Map** → `route.json`
3. **Files → Before / After / Diff**. Check whether the later edit includes a change you want to keep.
4. **Select Sessions → View changes → Preview Rollback** (⇧⌘R). Select both runs. Clear the filters and check every selected path, including deletions, before confirming.

### Preview Rollback

- **Safe**. Skips conflicts, gaps and uncertain authorship.
- **Merge Edits**. Keeps compatible text edits. Skips unresolved files.
- **Full Restore**. Restores each project to the start of the earliest selected session. This can overwrite newer work.

**Undo Rollback**. To reverse a rollback, open its new entry, preview the reverse plan and confirm. For multiple projects, review each entry separately.

![Session History](../media/en/files.png)

![Session History](../media/en/history.png)

<a id="g-points"></a>

## Restore Points

Save a baseline before a migration. Include a date in the name.

1. **⇧⌘S → Restore point name → Save Restore Point**. Wait for other writers to stop. Check the folder and skipped items.
2. **Restore Points → Compare with Mac**. After the migration, inspect the differences and select only the paths you intend to restore.
3. **Settings → Storage → Schedule while Guard is running → Choose Folder for Schedule**. Choose an interval and keep Guard running.
4. **Choose External Storage**. Use a supported drive at least as large as the internal disk. Keep it connected to read its versions.

**Start Time Machine Backup**. Set up a Time Machine disk in System Settings first. Guard restore points work independently.

![Restore Points](../media/en/point.png)

![Keep the route, undo the fuel change](../media/en/result.png)

<a id="g-storage"></a>

## Guard history

Before changing Macs, finish active recordings and connect any drives that hold saved versions.

1. **Settings → Storage → Manage data** · Guard history
2. **Export → I saved the key → Choose folder and export**. Save the archive outside the project.
3. **Import → Choose archive → Archive key → Verify archive**. Keep the key and archive apart. Verify the archive before clearing history.
4. **Import**. Import only your own archive. Projects stay untouched.

**Clear all**. Clearing includes pinned points and linked versions on connected disks.

![Guard history](../media/en/archive.png)

![Keep a recovery path](../media/en/storage.png)

<a id="g-rules"></a>

## Agent Firewall

Test with a fictional domain before deciding how long to allow a real service.

1. **Security → Agent Firewall → Smart Protection**. Only supported tool calls and the managed tunnel are covered.
2. **Risk list → Ask**. Add `orbit.example`. The rule also covers `data.orbit.example`.
3. **Allow once / Current session**. One call or connection, or until this turn or protected run ends.
4. **Exceptions → Revoke**. Explicit blocks take priority.

**Add rule → Destination → Port → Duration** · For 1 hour / For 24 hours

**Risk list → File** · Import / Export personal list / Export full list

**HaGeZi TIF Mini** · Download → Apply → Update every 8 hours

**Manage HTTPS → Close connection**. For a protected command, use a client that supports an authenticated CONNECT proxy. This may interrupt a transfer. The agent can reconnect.

**Agent blocklist → Block folder**. The folder and its contents are blocked from the next protected launch. Rules apply to all agents in protected launches. Permissions for other apps stay the same.

![Agent Firewall](../media/en/access.png)

![Network connection](../media/en/connection.png)

<a id="firewall"></a>

## Decide which requests can proceed

![A request for a fictional subdomain matches the parent domain](../media/en/prompt.png)

Under **Security → Agent Firewall**, choose **Smart Protection**. In **Security → Risk list**, choose **Ask**. Open the [destination list](../media/en/threats.png), add `orbit.example` and choose the prompt policy for supported tool calls. In this example `data.orbit.example` matches the rule. Block the call or allow it once, for this session, or through a saved rule. Remove a standing exception when it is no longer needed.

- Use **Monitoring** to observe matches, **Ask First** to review unknown destinations or **Lockdown** to restrict covered requests to explicit permissions. Scope a rule to the intended host, port, agent and duration. Use **File** to import or export a list. A URL contributes only its host. Review the optional HaGeZi list before applying it or turning on automatic refresh.
- For a compatible protected command, enable **Manage HTTPS**. The client needs an authenticated CONNECT proxy. [Close connection](../media/en/connection.png) ends a managed flow. Add a block rule to prevent a new covered connection. The picture uses a simulated flow.
- Check [file and folder rules](../media/en/access.png) separately. Look at the [active protection mode](../media/en/firewall.png) before running an agent.

**This build has no system network filter.** Rules cover supported client hooks and the managed tunnel. Other traffic may pass. Leave corporate security tools, VPNs and device management in place.

<a id="g-skills"></a>

## Skills

When an unfamiliar script runs, compare the skill path in the event with its installed copies.

1. **⇧⌘K → Skills → Library** · Search skills
2. **Security → Skills → Check now**. Guard checks instructions and scripts locally without running them. Review flags in context. A scan with no matches cannot guarantee safety.
3. **Scan on launch**. Expand a warning. Read the file and line in context and review any skipped files.
4. **Library → Move to Trash**. Wait until the skill is idle. Removing a copy affects its entire folder and all agents sharing it. Restore it from the Trash if necessary.

**Security → Activity** · Download piped to an interpreter / Startup or hook changes / Address on risk list

![Skills](../media/en/skills.png)

<a id="g-reports"></a>

## Statistics

For a usage spike, compare the same day with and without cached input.

1. **⇧⌘U → Agents and models → Excluding cache**. Choose Sessions in the calendar for sources without token counts.
2. **Activity calendar → Daily / Weekly / Cumulative** · Show ranking
3. **Data sources and quotas**. Quotas are independent of the selected period.
4. **Report → Report contents → Show charts → PDF / TXT**

**Overview → Report → Full report**. Select just the sections you need or the full report. Review the preview before sharing.

![Statistics](../media/en/statistics.png)

<a id="g-isolation"></a>

## Isolation

Allow room for a 64 GiB guest disk and its working copy. Use a test project without secrets.

1. **Isolation → Create from IPSW → Empty Folder → Set Up Base System**. Install your tools and shut down the guest.
2. **Choose Project → Run a Separate Copy**. Check hidden files in `Input`. Run the agent inside the guest. Save results under `Export/Project` or `Export/Other` and shut down the guest.
3. **Review Selection → Project files only**. Check relative paths and the import plan before confirming.
4. **All changes → Choose Destination for Other Results**. Choose a separate folder for additional results.

![Isolation](../media/en/isolation.png)

![Protected Run](../media/en/launch.png)

<a id="g-recovery"></a>

## Health Check

If an agent appears without a usable snapshot, check protection before the next request.

1. **Settings → Health Check → Protection Score · 24 hours**. Share of completed automatic recordings with full snapshots.
2. **Recovery Test**. The test uses a temporary project. A successful test does not verify earlier snapshots.
3. **History and Keychain**. Check access to the key and journal.
4. **Export diagnostics**. Only check results and counts. No paths, file contents or keys.

**Settings → Health Check → Export appearance / Import appearance**

![Health Check](../media/en/health.png)

![Restore Points](../media/en/point.png)

<a id="connected"></a>

## Pair with Veil

Veil → **Privacy Check → Project exclusions → Use .gitignore rules**

Rules apply in subfolders, even to tracked files. Clear this option to scan those files too.

Prepare a masked copy in Veil, enable Guard protection and verify the session in Agent Pulse. [Inspect the handoff](../media/en/handoff.png) for reported commands, attempts to reach the original and denials. The separate Codex example records three commands, one attempt to reach the source and one reported denial. The access count depends on paths the client reports. Review restored names in Veil and save the proposal separately. Decide what to commit in your own repository.

![Pair with Veil](../media/en/handoff.png)

<a id="recovery"></a>

## Keep a recovery path

In **Restore Points**, save the working state of a folder before a long task. In **Settings → Storage**, check retention and free space or select external storage. A scheduled snapshot requires Guard to be running. A Time Machine backup is a separate recovery option.

Use **Manage data…** to export encrypted history. Store the key separately and verify the archive before clearing anything. Import only archives you trust. For a report, choose the sections you want to share instead of exporting the history.

![Keep a recovery path](../media/en/storage.png)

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

### Settings → Appearance

System · Light · Dark · MIL

### AI Integrity Guard → Check for Updates…

Finish running tasks and save your work before installing an update. Reopen the app from Applications and check the version.

### AI Integrity Guard → Send Feedback…

Include the version, steps and expected result. Remove private paths, keys and project text before sending.

![Shortcuts and preferences](../media/en/views.png)

<a id="accessibility"></a>

## Accessibility

**Settings → Appearance → Accessibility** · Choose a color vision profile or monochrome. Turn on shapes and increase contrast. Each app has its own settings.

**Color palette**

- Protanopia · Red

- Deuteranopia · Green

- Tritanopia · Blue

- Monochrome

- Use shapes and patterns

- Increase contrast

![Accessibility](../media/en/appearance.png)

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

Open **Settings → Health Check → Set up MCP**, select the client and review the configuration. Restart the client and call `guard_status`. For `guard_preflight`, enable **Protected tasks with approval** and restart the client. A protected start requires a complete snapshot and your approval within 90 seconds. The report preview lets you export PDF or TXT.

![Health Check](../media/en/health.png)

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

![GuardApp --help](../media/cli.png)

<a id="mcp-tools"></a>

## MCP tools

Print the client configuration. Restart the client after changing it.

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

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Result |
| --- | --- |
| `guard_preflight` | Check readiness before edits. |
| `guard_start` | Choose and approve the folder. Wait for `"snapshot": "complete"`. |
| `guard_finish` | Finish on the same server and review in Guard. No rollback occurs. |
| `guard_set_goal` | MCP card ID · [`subject`](#g-goal) |

### guard_set_goal

[Agent-reported goal](#g-goal) · `target` · `subject`

MCP card ID · `0123456789abcdef01234567` · Moonpost

```jsonl
{"goal":"search","subject":"landingReserve","target":"session"}
{"goal":"test","subject":"landingReserve","target":"0123456789abcdef01234567"}
{"goal":"clear","target":"0123456789abcdef01234567"}
```

If `"ready": false`, check the signed Guard app, storage and active recordings before retrying. After a disconnect, inspect the initial snapshot in Guard. For a Veil task use `veil_start` alone.

Clients can forward results. Keep secrets out of arguments.

These settings govern this server only. Review the client’s other file and shell permissions separately.

### If a tool is missing

In the existing entry, replace the arguments instead of adding a second server. Restart the client and list the tools. Check the executable path after an update. Remove that entry and restart to disconnect.

![Command summary](../media/en/command.png)

<a id="offline"></a>

## Offline mode

Open **Settings → Privacy** to see what stays on your Mac, when the app connects and how to check the installed copy. Turn on **Offline mode** to pause update checks, downloads, remote integrity checks and feedback. You can still verify the local signature. Guard also pauses threat list refreshes, IP lookups and new connections through its managed tunnel.

Enable it separately in each app. It does not isolate other agents, browsers or system services. Turn it off to receive updates again.

![Offline mode](../media/en/privacy.png)

<a id="cancel"></a>

## Control a running task

- Snapshot and rollback preparation show the current step and elapsed time. Cancel or press Esc before restoration starts. Guard finishes a journal commit or a file restore once it starts.
- A protected CLI or MCP start requires a complete baseline and a local decision within 90 seconds. A disconnected caller loses the pending request.
- Cancelling a Time Machine wait returns control to Guard. The backup can continue in macOS. Other agents keep their recordings.

Review active tasks before quitting. Open Guard manually to resume protection. Authorize Keychain access in the main window before requesting journal summaries.

![Guard history](../media/en/archive.png)

<a id="release"></a>

## Release notes

[Release notes · v0.25.1.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

[Follow the work](#pulse) · In **All groups**, turn on **Only active** to keep active branches and their parents in view. Move the window to the display you want and open a card full screen. Esc brings you back. **Minimize to strip** keeps monitoring on. Click a minimized group or choose **Restore all**.

[Command summary · Network connection](#g-command) · Open the RTK or bash card to see the command summary and, when available, the test name. An ellipsis hides arguments. For a connection, check the PID and protocol. A matching address and port or a simultaneous model request is a clue, not proof of why data moved. Before sharing your screen, turn off **Show task details in Agent Pulse**.

[Replay](#replay) · Set A and B from bookmarks. In **Compare → Files**, click a file event to jump to it, even without a snapshot. The risk count and report follow the interval. Comparing contents requires snapshots. Filters do not limit rollback to the visible files.

[MCP tools](#mcp-tools) · `guard_set_goal` · `subject` · `target`

### Install


Use the Developer ID DMG on Apple silicon with macOS 14 or later. Finish recordings first. The app displays 0.25.1. Its download uses the four-part version 0.25.1.0 for automatic updates. Verify the image in its download folder with the adjacent checksum file.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.1.0-arm64-DeveloperID.dmg.sha256
```

Check free space and snapshot coverage after installation. An activity log alone cannot restore a file.

![Replay · Compare](../media/en/interval.png)
