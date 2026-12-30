# AI Integrity Guard

**English** · [Українська](README.uk.md)　|　[Download for Mac](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.0.7.2/AI-Integrity-Guard-0.0.7.2-arm64-DeveloperID.dmg) · [Release notes and SHA-256](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.0.7.2)

See what a coding agent touched on your Mac. Follow a run, inspect the files it changed and undo just the edits you want to discard. Guard can keep versions of files Git has never tracked.

**0.0.7.2** · Apple silicon · macOS 14 or later · Signed with Developer ID and notarized by Apple

[Install](#install-and-update) · [First rollback](#try-a-rollback) · [Connect agents](#connect-agents) · [Live views](#follow-a-run) · [History](#history-and-rollback) · [Storage](#restore-points-and-storage) · [Firewall](#agent-firewall) · [Skills](#skills) · [Usage](#statistics) · [Isolation](#isolated-macos) · [Warnings](#warnings-and-limits)

![Guard follows the Moonpost workers, compares five files and rolls back two.](docs/showcase/moonpost-native.gif)

### The Moonpost delivery

Kiro routes 48 parcels to three lunar bases. RTK shortens tool output, an anonymizer masks the names, and five workers handle the route, map, landing tests, labels and fuel simulation. The simulation changes the reserve from 20% to 5%. In Guard, the operator restores `flight.json` and removes `debug.trace`. The route, map and tests stay intact.

These are the Mac app’s own views. All projects, agents, usage and network activity shown here are fictional examples. The replay took a real snapshot, changed five files in a temporary folder, ran the rollback and checked the result byte for byte. The Kiro, RTK, anonymizer, Codex/GPT, Antigravity/Gemini, Claude Code and local Qwen3/Qwen4 connections illustrate one possible setup. Guard observes connections and does not supply these tools or models.

[Process tree](docs/showcase/tree.png) · [Resource use](docs/showcase/resources.png) · [File comparison](docs/showcase/files.png) · [Rollback plan](docs/showcase/rollback.png)

> [!IMPORTANT]
> Check **Overview** for **Snapshot ready** before relying on recovery. A process on the map or a connected hook alone cannot restore a file. Guard covers supported files in selected folders. Keep a separate backup for the rest of the Mac.

## Install and update

1. Download the **AI-Integrity-Guard-0.0.7.2-arm64-DeveloperID.dmg** from the release. The GitHub ZIP and TAR archives contain documentation and media. Use the DMG to install.
2. To verify the download, save the adjacent `.dmg.sha256` file in the same directory. In Terminal, open that directory and run `shasum -a 256 -c AI-Integrity-Guard-0.0.7.2-arm64-DeveloperID.dmg.sha256`. Expect `OK`. Stop on a mismatch.
3. Open the DMG, drag **AI Integrity Guard** into **Applications**, eject the image and launch Guard from Applications. Keep this location stable. On first launch Guard creates a local journal and stores its key in macOS Keychain. Allow access only to folders you intend to protect.
4. Press **⌘,**. Use the globe menu for English or Ukrainian. Under **Appearance**, choose System, Light, Dark or MIL. MIL has its own accent and dimming controls. [Appearance settings](docs/showcase/appearance.png)
5. Open **Overview** with **⌘1**. Check the free space, reserve, connected clients and any coverage gaps. Use the shield in the menu bar for quick access to the running app.

![Overview with snapshot status, recent activity and a running session.](docs/showcase/home.png)

**Upgrading from 0.0.1.2?** Install this DMG manually once. Finish active recordings, quit Guard with **⌘Q** and replace the old copy in the same location. If moving it, disconnect agent hooks and the optional Claude Code status line first. Reconnect them afterward and update any commands you copied by hand.

Starting with 0.0.2.0, Guard can check GitHub for stable releases at startup and roughly once a day while running. Change this in **Settings → Updates** or choose **AI Integrity Guard → Check for Updates**. Choose **Update and Restart**, or **Update when idle** during recording. Keep Guard open and avoid starting work during the restart. If the app folder is read-only, install the DMG manually.

## Try a rollback

Use a **new, empty folder** for this exercise. The example creates one file without calling a model.

1. Press **⌘N** for **Protected Run**. Choose your folder and select **Custom command**. Enter `printf 'hello' > example.txt`.
2. Click **Prepare Run**. Review the folder, command, snapshot and any skipped items before clicking **Run**.
3. Open **Session History** with **⌘2** and choose the completed run. Under **Files**, click `example.txt`, inspect **After** and check its box.
4. Press **⇧⌘R** or click **Preview Rollback**. The **Safe** plan should contain one deletion. Check the path and click **Roll Back**. The test file should disappear.
5. Open the new rollback entry and choose **Undo Rollback** to review the reverse operation. Confirm it to bring the file back.

<details>
<summary>Protected Run and an example rollback plan</summary>

![Protected Run with a sample project and command.](docs/showcase/launch.png)

![The Moonpost plan removes the trace and replaces only the flight configuration.](docs/showcase/rollback.png)

</details>

## Connect agents

Choose the level of coverage you need.

| Workflow | How to start | What you can review |
| --- | --- | --- |
| Automatic protection | Connect a supported client below, then work in its usual window | A project snapshot per supported request, tool events and a final comparison when the client reports completion |
| Protected Run | Press **⌘N**, pick a folder and a noninteractive command | Before and after versions, optional extra folders, file restrictions and managed HTTPS connections |
| Background monitoring | Enable process recognition or **Monitor** a folder in **Settings → Monitoring** | Observed processes, resource samples and folder activity. A standalone observation has no earlier file version |
| Restore point | Press **⇧⌘S** or set a schedule | A reusable baseline for one folder, independent of who made later changes |
| Isolated macOS | Open **Isolation** in the toolbar | A separate guest with an explicit export and import review |

### Automatic snapshots

1. In **Settings → Protection**, enable **Take a snapshot before each request**. Click **Connect** beside each client you use. Guard adds local event commands to that client's configuration.
2. Review the commands in the client. In Codex, confirm the Guard commands in **Hooks**. Keep Guard running, close the old conversation and start a fresh one in a local project.
3. Click **Check channel** to test local communication. Send a small request to the client and check its last event and the project's snapshot status. The channel test creates no snapshot.
4. Click the agent count in **Overview** to compare configured clients and completed recordings with full, partial or missing snapshots over the last 24 hours. To remove an integration, finish the request and click **Disconnect**.

| Client | Default user configuration | Recording boundary |
| --- | --- | --- |
| Codex Desktop and CLI | `~/.codex/hooks.json` | User prompt to reported completion |
| Antigravity | `~/.gemini/config/hooks.json` | First invocation to the end of the main request, including intermediate model calls |
| Gemini CLI | `~/.gemini/settings.json` | Before and after the agent turn, or session end |
| Claude Code | `~/.claude/settings.json` | User prompt to stop, failure or session end |

![Protection settings with the four clients and channel check.](docs/showcase/protection.png)

For an agent without compatible hooks, choose **Settings → Integrations** to add its executable or profile. Use **Protected Run** for snapshots. Add up to five extra folders with **Protect Another Folder**. Keep roots separate. For interactive clients, use supported hooks instead of a command waiting for Terminal input.

**Other event sources.** For Cursor or GitHub Copilot, open **Settings → Integrations**, select the client and click **Copy Event Settings**. Check the snippet against the installed client version and merge the relevant entries into its configuration. Copying alone makes no changes. These adapters can report events without providing automatic snapshots. When adding your own executable, avoid a shared interpreter such as Node or Python that could match unrelated work.

## Follow a run

Open **Agent Pulse** with **⇧⌘L**. Pick a group, choose live or recent data, and search by agent, process or PID. Hover over a block for a summary or click it to inspect the initiator, project, observed task, duration, evidence and connected processes. The legend explains symbols, arrows and timers. The timer measures elapsed time. Completion time depends on the task.

| View | Useful question |
| --- | --- |
| Mind Map | What is connected to the selected agent? Focus a branch, expand groups or fit the map. |
| Table | Which routes share a caller or an intermediate tool? |
| [Tree](docs/showcase/tree.png) | Which process launched each child, and where does a layer such as RTK appear? |
| [Board](docs/showcase/board.png) | Which tasks are active across several agents? |
| [Timeline](docs/showcase/timeline.png) | When did model calls, tools and resource activity overlap? |
| [Resources](docs/showcase/resources.png) | Who is using CPU, memory, disk or bandwidth? |
| [Destinations](docs/showcase/destinations.png) | Which agents contact the same address? |

Keep only your preferred views in **Settings → Views**. In **Processes**, inspect the available task and parent information. **Interactions** shows observed handoffs. **Files** shows live differences for protected sessions. A monitor icon marks this Mac. The external IP check through ipify is optional. A router or VPN can share that address across devices.

![Activity Feed with resource channels, a time histogram and review flags.](docs/showcase/activity.png)

**Activity Feed** (**⇧⌘A**) combines agents, files, network and coverage events. Pick 15 minutes, 1 hour or 24 hours. Pause the feed, choose a time bar and filter by channel, agent or review flag. Open an entry for the underlying session. The pause holds the display while collection continues.

**Network details.** Open **Network** for an active protected run to see measured bytes, observed connections and requests reported by integrations. **Diagnostics for this run** is off by default. It adds available outcome labels for that run. Short connections can escape sampling and a retry can count as a separate attempt.

**Live rollback.** Click an active block and choose **Review**, or open the change summary for the whole session. Compare the [file batch](docs/showcase/batch.png) and select paths. A block can show attributed writes, while the session includes other differences in the same folder. Review hidden selections too. Only eligible changes can use Safe rollback during recording. Pause the writer first to avoid an immediate rewrite.

## History and rollback

1. Open **Session History**. Group by time, project or agent. Filter to changes, active sessions, missing snapshots or background processes. **⌘F** finds a project, file, agent or PID. The clear button keeps focus. **Esc** clears the search and leaves the field.
2. Use the [Change Map](docs/showcase/changes.png) to find a file by day. A cell counts sessions touching that file. Click it to inspect the matching runs.
3. Open a session. [All](docs/showcase/session.png) puts files, network and events together in panes or on a timeline. Use **Disk** to distinguish added and removed bytes from observed reads and writes. Under **Files**, compare **Before**, **After** and **Diff**. Check the file's earlier versions when available.
4. For a group, click **Select Sessions**, mark the recordings and click **View changes**. Select individual paths or all visible rows. Clear filters and review the entire selection before continuing.
5. Open **Preview Rollback**. Check replacements, deletions, restores and skips by path. Pick a policy below and confirm the plan. For multiple roots, review each resulting rollback entry when undoing the operation.

![History grouped by time with project filters and snapshot coverage.](docs/showcase/history.png)

| Policy | What happens to later edits |
| --- | --- |
| **Safe** | Skips conflicts, uncertain attribution or missing history. Start here. |
| **Merge Edits** | Tries to keep independent text edits. Inspect unresolved paths separately. |
| **Full Restore** | Returns selected paths to the earliest selected baseline for each root. Can overwrite newer work and requires confirmation. |

> [!WARNING]
> Suppose A, B and C edited the same file. Selecting A and C does not guarantee B will survive. Inspect the diff and try Safe or Merge Edits. To return to the state before A, select the relevant sessions and paths, then review Full Restore. Save a separate copy of any later work you need.

## Restore points and storage

- **Create a baseline.** Press **⇧⌘S**, choose a folder, name the point and save it. Open **Restore Points**, pin the version you want to keep, and later choose **Compare with Mac**. Review selected paths before restoring. The menu also compares two points for one folder.
- **Schedule snapshots.** In **Settings → Storage**, choose a folder and interval. Keep Guard running. Quitting Guard stops scheduled snapshots and monitoring. A folder snapshot reads files in sequence. Avoid other writers during capture.
- **Set limits.** Local defaults are 10 GB for version blocks, a 30 GB free-space reserve and seven days of automatic history. Manual, pinned and unfinished records are protected from automatic cleanup. The journal, metadata and virtual machines take additional space.
- **Use an external archive.** Choose a supported external volume at least as large as the internal disk. Keep it connected when reading those versions. Keep the local journal and its Keychain key too.
- **Back up the Mac.** Use **Start Time Machine Backup** with a configured destination on a separate volume. Check its completion separately. A Guard point remains a folder-level comparison.

[Storage settings and free-space indicator](docs/showcase/storage.png)

## Agent Firewall

The downloadable build checks explicit destinations in supported client tool calls and connections made through Guard’s managed HTTPS tunnel. It includes **no system network filter**. An agent may use other routes. The compatibility check leaves existing VPN, MDM and security policies in place.

1. Open **Security → Agent Firewall**. Choose **Monitoring** to log risk-list matches, **Smart Protection** to ask or block on matches, **Ask First** to prompt for unknown destinations, or **Lockdown** to allow only matching firewall permissions. Explicit blocks take priority.
2. Choose **Add rule** or open a destination and choose the firewall rule action. Set the host, wildcard subdomain or network, optional port, scope and lifetime. Narrow the rule to an agent, project or process when those details are available. A rule requiring missing evidence may not match.
3. For a protected command, enable **Manage HTTPS**. Active restrictions can require it automatically. The client must support an authenticated HTTP CONNECT proxy. Select a managed flow and use **Close connection** to end it. The client can reconnect unless a rule prevents it.
4. **Stop access** rejects new covered requests, pending decisions and managed connections until you resume or restart Guard. It leaves unrelated applications and unmanaged sockets alone.

![Agent Firewall modes, channel status and the rule editor entry point.](docs/showcase/firewall.png)

### Lists, prompts and exceptions

- Under **Security → Risk list**, choose **Ask** or **Block**. Enter a domain or IP, or use **File** to import or export a UTF-8 list. Supported inputs include hosts entries and HTTP(S) URLs. Only the host is retained. A domain entry covers its subdomains and all ports. A specific IP may serve several sites.
- To use **HaGeZi TIF Mini**, download the list, review the counts and click **Apply**. Optionally enable refresh every eight hours. A failed update keeps the previous list, with a retry after 30 minutes. Under **All**, disable individual provider entries. Check parent rules if a match persists.
- At a prompt, check the caller, address, port and reason. **Block** denies the current attempt. **Allow once** covers one checked call or connection. **This session** covers the current run or agent request. **Rule** can remember a decision for an hour, a day or indefinitely. A timed-out prompt blocks the attempt. Review saved rules in Agent Firewall and revoke applicable grants in **Exceptions**.
- For a direct restriction, open **Settings → Blocklist** or the hand icon on a file or destination. Choose a file, a directory including children, or a host and port. File rules apply to the next Protected Run and its child commands. A host block here matches the exact host. Add subdomains separately.

<details>
<summary>See the list, permission prompt and blocklist</summary>

![Provider refresh schedule and personal risk entries.](docs/showcase/risk.png)

![Guard pauses a fictional connection and offers a time-limited choice.](docs/showcase/prompt.png)

![Agent blocklist for project paths and network destinations.](docs/showcase/access.png)

</details>

**Managed Macs.** Click **Check again** under the system filter. MDM, other network extensions such as GlobalProtect or SentinelOne, VPN or proxy settings, and incomplete checks can block activation. Leave corporate controls enabled. Ask your administrator before changing network policy.

## Skills

Open **Skills** with **⇧⌘K**. The live strip links active work to a session. Compare usage by skill or agent, inspect events and open the popularity ranking for a period. Reading `SKILL.md` is counted separately from an observed activation or script run.

**Library** shows local copies, source links when available, duplicates and skills with no recorded calls. Separate your own creations and downloads from those attributed to agents. Label unknown origins manually when you have evidence. A registry entry alone cannot identify the installer.

To remove a copy, check the full path and confirm **Move to Trash**. This moves the entire folder, including scripts and resources shared with other clients. Guard blocks removal during observed use. Undo the last move while the library is open, or use Finder’s Trash.

**Security → Skills** offers **Scan on launch** and **Check now**. Expand a flagged copy to see the file, line and reason. Guard inspects supported local instructions and scripts without executing them. Check skipped files, false positives in examples and unscanned locations such as plugin caches. **Security → Activity** links recent signals to their sessions.

[Skill usage and origins](docs/showcase/skills.png) · [Local scan results](docs/showcase/scan.png)

## Statistics

Choose **Statistics** (**⇧⌘U**), a period, agents and models. Select a day in the 53-week calendar or switch between daily, weekly and cumulative totals. Hue identifies the leading agent or model among those selected. Intensity shows the combined activity. Compare tokens, tokens excluding known cache reads, sessions or processes.

![Usage calendar, agent breakdown and remaining quota for fictional accounts.](docs/showcase/statistics.png)

- Expand a row for session totals. Input already includes reported cached input. A dash means the source or measurement is missing. RTK and delegation savings are estimates. Delegated tokens still count toward usage.
- Codex quota comes from local client events. Guard can query Antigravity’s Gemini usage at most once an hour. Connect the optional Claude Code **statusLine** under statistics settings to receive available quota after a response. Guard preserves an existing custom command. Quota is independent of the selected period. Checking it sends no model prompt.
- Open **Agents and models** or **Settings → Integrations** to add a model or executable. OpenCode, Kiro and Ollama can provide local data. A chat record alone does not give token counts. A custom JSONL source can supply one call per line. Use a stable call ID and an ISO 8601 time. The file limit is 32 MiB, with up to 1 MiB per line. [Profile editor](docs/showcase/profiles.png)

```json
{"timestamp":"2026-01-01T10:00:00Z","id":"call-1","session_id":"demo","model":"qwen3:8b","usage":{"input_tokens":240,"output_tokens":60,"cached_tokens":50}}
```

## Isolated macOS

1. Choose **Isolation**. Create a base from a compatible local IPSW and an empty folder or open a prepared guest. Allow room for a 64 GiB virtual disk and its working copy. The guest uses 6 GiB of memory.
2. Install your tools in the base guest and shut it down. Choose a project and start a separate copy. In the guest, copy the shared **Input** contents into your workspace. Hidden project files can travel with it.
3. Put wanted results under **Export/Project** using relative paths. Use **Export/Other** for additional output. Shut down the guest.
4. Open **Review Selection**. Guard defaults to project files. Choose all changes and a separate destination to include other exports. Inspect the import plan and confirm. Guard records the import for rollback.

> [!WARNING]
> The guest has NAT network access. Its working folder can contain unencrypted project copies, guest disks and exports. Store it on a protected volume. Only explicitly exported files return to the host. Deletions and system changes inside the guest stay there.

[Guest setup and project selection](docs/showcase/isolation.png)

## Warnings and limits

> [!CAUTION]
> **Before running a command**, review its contents and working folder. Protected Run uses your account permissions through `zsh -f -c`. The selected folder defines snapshot coverage. The command can write elsewhere. Stopping the main process can leave background children running.

- **Missing snapshot.** If you see **Log only**, check the free-space reserve, folder access, archive volume, hook trust and last event. Start a new request after fixing the issue. A late hook may give only partial coverage. A missing initial version cannot be created retroactively.
- **File recovery.** Concurrent edits can come from another app. Very short changes may disappear between samples. Links, special files, unsupported permissions, unreadable files and expired versions can prevent recovery. Original timestamps and inode identity are not guaranteed.
- **Private data.** Guard does not retain prompt or reply text from hooks. Snapshots can contain hidden files and secrets. Keep the encrypted journal and saved versions in `~/Library/Application Support/AI Integrity Guard` together with their Keychain key. Losing either can prevent recovery. An account with write access can delete the archive. Pending integration metadata, including a possible project path, can sit in a local JSON inbox until processed.
- **Network visibility.** Sampled traffic shows connections and byte counts. One connection may carry many requests. Guard does not decrypt TLS. DNS resolution can precede a decision. A permission in Guard cannot override a client or organization restriction.
- **External services.** Update checks contact GitHub. Optional list downloads use jsDelivr. The optional external IP lookup contacts ipify. Local risk matching does not send your observed destinations to the list provider.
- **Irreversible effects.** Rolling back files cannot recall sent data, reverse cloud or Keychain operations, cancel purchases or uninstall system software. Keep independent backups and inspect every destructive plan.

**Before uninstalling**, wait for recordings to finish. Disconnect each client in Protection, remove any manually added commands and disable the Guard status line if used. Quit Guard before moving it to Trash. Keep the archive and key if you may need saved versions again.

[Back to top](#ai-integrity-guard) · [Українська](README.uk.md)
