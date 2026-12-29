# AI Integrity Guard

See what changed on your Mac during a coding agent’s run. Keep the edits you want and roll back the rest, including files Git has never tracked.

[Download for Mac](https://github.com/Suteki/ai-integrity-guard/releases/latest) · Apple silicon · macOS 14 or later · English and Ukrainian

![Guard shows Kiro’s process tree, the file diff, the rollback preview and the restored fuel reserve.](docs/showcase/moonpost-native.gif)

## A delivery before lunar night

Kiro has 48 parcels to deliver to three lunar bases. RTK trims the tool output and an anonymizer masks the recipients’ names. Codex with GPT plans the route, Antigravity with Gemini draws the map, and Claude Code tests the landings. Two local workers, Qwen3 and Qwen4, check labels and simulate fuel use.

The route works, but the fuel reserve has dropped from 20% to 5%. In **Files**, select `flight.json` and `debug.trace`. The preview shows one replacement and one deletion. The route, map and landing test stay on disk.

The GIF and screenshots show the actual Mac app with fictional Moonpost data. The process tree is simulated. The snapshot, file comparison and rollback ran on a test folder. Kiro and the anonymizer are part of the example.

## Try a rollback in an empty folder

1. Open the downloaded disk image. Drag **AI Integrity Guard** to **Applications**, eject the image and open the app there.
2. Create an empty test folder. Press **⌘N** in Guard, choose the folder and select **Custom command**.
3. Enter `printf 'hello' > example.txt`. Click **Prepare Run**, check the snapshot and click **Run**.
4. Open **Session History** with **⌘2**. Select the completed run, open **Files** and check `example.txt`.
5. Click **Preview Rollback**. Confirm that **Safe** lists only the new file for deletion, then click **Roll Back**. The folder should be empty again.

To bring the file back, select the rollback record in **Session History** and choose **Undo Rollback**.

## Protect your next session

Open **Settings → Protection → Agent Auto-Protection**. Enable **Take a snapshot before each request** and click **Connect** next to Codex Desktop and CLI, Antigravity, Gemini CLI or Claude Code. Review any hook prompts in the client. Start a new local request in a project folder.

Open **Overview** with **⌘1** and check that the session has an initial snapshot for the right folder. A running process can appear on the map even when Guard has no file versions to restore.

## Follow a run

Open **Agent Pulse** with **⇧⌘L** and choose **Tree**. Follow a branch to see which process launched a tool. Select a node for details or switch to [Resources](docs/showcase/resources.png) to compare CPU, memory, disk and network activity.

![Tree view showing Kiro, RTK, the anonymizer and five workers.](docs/showcase/tree.png)

In **Files**, click a path to read its diff. The checkboxes control which files go into the [rollback preview](docs/showcase/rollback.png). You can also select several sessions in History and review their changes together.

![The fuel reserve diff in Guard with two of five paths selected.](docs/showcase/files.png)

## What a snapshot covers

Guard saves supported files inside the folders you protect, including accessible hidden files. Other apps can edit those files during a session. Check the diff before restoring anything, especially if two agents shared a folder.

A rollback changes local files. It cannot retract a network request, reverse a remote deployment or restore the entire Mac. Use Time Machine for broader backups. If you need a fixed starting point for a project, press **⇧⌘S** to create a restore point and pin it.

[Release notes and installer](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.0.1.2)
