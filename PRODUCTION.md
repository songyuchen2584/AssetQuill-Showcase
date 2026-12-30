# Track assets from the first export

[Showcase](README.md) · [Install the Windows beta](INSTALL.md) · [Worked release example](DEMO.md)

This walkthrough follows a studio making 100 character portraits, a game, a trailer and a launch post. Start with two portraits. You will check that AssetQuill records their source, archive the evidence once and learn when you can review files together.

**The time saver is bulk review.** You can use it without an AI assistant. Connecting a generator through the Model Context Protocol (MCP) is optional and saves repeated source entry.

## 1. Create a monitored project

1. Launch **AssetQuill Beta**. Choose **+ Add project** and select the smallest folder that contains your production files and their dependencies. For a Godot game, choose the folder containing `project.godot`. Keep unrelated research, contracts and backups outside it.
2. Select the destinations you actually plan to use. For this example choose **Steam**, **YouTube** and **Instagram**. Enable **Commercial distribution** if that matches the project.
3. Leave **Monitor future changes automatically** checked and select **Start checking**. Turning it off creates a one-time audit in **Audit history**.
4. When the project shows **Watching**, click **Open project**. Check the project path and destinations. Keep the desktop app running in the tray while working. After quitting, reopen it and use **Scan now** to catch up.

Create a dedicated folder for each source and use. A simple layout looks like this.

```text
LanternVale/
  art/portraits/studio-ai/
  art/portraits/commissioned/
  audio/licensed/
  exports/trailers/
  exports/social/
```

Keep different providers, account plans, media types and third-party inputs separate. Folder defaults can include subfolders. A reference image from a contractor belongs outside the generator's output folder.

## 2. Archive the evidence once

Open **Settings → Evidence · documents and history → Private evidence archive** in the project dashboard. Select the applicable license or agreement. Copy the displayed `sha256:…` reference. Archive any dated plan receipt, commission agreement or release separately. You can also drop supported documents into the **Evidence Inbox** shown there. Keep the originals.

Record the terms that applied when the assets were made. Check the intended uses separately. Permission to include an image in a game may leave paid advertising unresolved.

## 3. Set up the source folder

### Manual setup for the offline beta

This is the most direct route to a first bulk review. Open **Settings → Automation · folder profiles and permissions → New profile**.

- Enter the relative folder `art/portraits/studio-ai`, origin, provider, model and plan.
- Enter the actual terms version or effective date, summarize the applicable terms and paste the archived evidence reference. Include any known restriction and expiry.
- Save the profile. Put two different matching files in the folder and run **Scan now**. Open **Assets** and check both source records.

Use a manual profile only for a consistent folder. It supplies defaults. It does not establish commercial permission.

### Optional setup with Codex or another MCP client

Use this route to let the generator supply source details. Choose a fresh folder if you already created a manual profile. Manual profiles take priority.

1. In the **project dashboard**, open **Settings → MCP & Codex**. Choose **Copy Codex configuration**. The generated block contains the runtime, MCP server, project folder and private register paths. Keep it private. The server name `rightsflow` is intentional.
2. For Codex, merge the block into `%USERPROFILE%\.codex\config.toml` on Windows, or use `.codex/config.toml` in a trusted project. Preserve unrelated settings. Replace an existing `[mcp_servers.rightsflow]` block instead of adding a duplicate. For a compatible JSON client, choose **Download MCP configuration** and follow its local stdio setup. See [Codex MCP configuration](https://developers.openai.com/codex/mcp/).
3. Restart the client. Open the intended workspace and try the following prompt, replacing the example path with your absolute project path.

> Use the rightsflow MCP tool check_project with workspaceRoot set to D:\Studio\LanternVale. Report the destinations and asset counts. Do not create profiles or edit reviews.

Compare the results with **Overview**. If the path or counts are wrong, stop and recopy the configuration from the correct project. Repeat setup when switching the configured project or moving the app.

4. Ask the generator to set up its folder once. Replace the example provider and path with the actual ones.

> Call create_folder_profile once for workspaceRoot D:\Studio\LanternVale, folder art/portraits/studio-ai, provider OpenAI, media Image and origin Pre-generated AI. Supply only known model, plan and terms details. Leave unknowns blank. Save subsequent matching portraits directly in that folder without per-file MCP calls. Keep other sources separate. Do not approve rights.

5. Save two matching outputs. Scan and inspect them in **Assets**. If the source is missing, check the relative path and media type. Supply missing evidence before review. If the group needs a manual profile, verify its scope and archived reference before replacing defaults at that path.

**One setup call can cover 100 later saves.** The scanner reads the folder. It does not need 100 registration calls. A new chat still needs to know where to save files, so keep that folder instruction in your project notes. Record external inputs separately when a particular output uses them.

### Link your agreement before review

After scanning the first files, open **Provider terms → Import or link agreement**. Select the exact source and the same archived copy used for the folder profile. Selecting a new local document archives it immediately, even if you later cancel. Compare the highlighted passages with the original before saving. The beta does not download terms or check your account.

Changing or removing the link reopens affected reviews and retires earlier folder rules. Check the terms again when your use or plan changes and at the 90-day reminder.

### Agreement checks in 1.13.7

Link the applicable terms under **Provider terms** before reviewing AI or licensed assets. When one source has different contracts, use distinct source labels for each scope. Check the preview against the full document. Automated text checks may miss restrictions or flag exceptions too broadly.

| Finding | Effect |
| --- | --- |
| Commercial prohibition or conflicting prohibition | Blocks commercial uses, including linked exports. Obtain an applicable amendment or replace the asset. |
| Missing, altered, stale or unclear commercial evidence | Requires review. Ownership language alone cannot establish commercial use. |
| Plan requirement | Review individually with a separate archived receipt, plan, coverage dates and generation date. The reviewer must verify authenticity and applicability. |
| Provider ownership or conditions | Document the applicable license and verify the file and destinations individually. |
| Required credit | Enter the credit and confirm inclusion. The obligation stays open until both are recorded. |

## 4. Review a batch during production

Go to **Overview → Review together** after a successful scan. The available controls depend on the records.

| Control | Scope | When to use it |
| --- | --- | --- |
| **Review N files** | Only the listed file fingerprints | A delivery already covered by the same evidence and commercial terms |
| **Review folder once** | Eligible current and future files under a verified rule | Repeated production within a supported, stable scope |
| **Assets → Edit details** | One record | Different inputs, unclear permission, exceptions or a changed file |

### Review the current delivery

1. Select **Review N files**. Compare the listed paths and fingerprints with your delivery. Inspect the source, license and evidence. Every listed file must qualify. If one differs, close the dialog, review the exception separately and rescan.
2. Select only destinations covered for commercial use. Enter any shared credit and confirm notices only if you have actually included and checked them.
3. Enter the reviewer's name, verify the statement for every file and choose **Save changes**. This records a commercial decision for the group. Leave uncertain uses open.
4. Check **Overview** for remaining obligations. Add a third matching file and scan again. The profile can fill its source, but the earlier batch decision does not cover the new fingerprint. In an otherwise empty project with two passing files and no future rule, expect **2 / 3 assets passed**.

### Cover future files when eligible

If **Review folder once** is available, inspect the current files, agreement, product, plan, dates, destinations, input rights and outstanding obligations. Read the declaration and provide the requested proof. Choose **Verify and apply to future assets** only when every condition holds. Check coverage after the next save. Use **View folder rule** to inspect or retire it when circumstances change.

A future rule requires matching evidence, a clear commercial permission without outstanding conditions and explicit reviewer approval. Use current-file batches when eligible or review exceptions individually.

### Why is there no batch button?

AssetQuill groups at least two eligible, unreviewed files with matching media, source, tool, terms and evidence. A common folder or provider name alone is insufficient. Check for an incomplete scan, missing source fields, different licenses, linked inputs, embedded metadata, generator claims, evidence holds or existing decisions. Some records need individual review even when they look similar.

## 5. Follow the same asset into later releases

When the game uses a sound, record its source and evidence in **Assets**. If the same sound is mixed into a trailer or social clip, open **Social publishing → New publishing profile** for each export. Select the final file, choose its destination and attach the sound under **Assets used in this content**. Include other inputs such as narration and artwork.

If the sound is limited to personal use, inspect the affected records before publishing. Obtain and document broader permission or replace the sound, rebuild each affected export and check its links again. AssetQuill follows recorded relationships. A finished video alone may not reveal its inputs.

Before shipping, run **Scan now**, compare the inventory with the actual release, resolve **Evidence on hold** and check **Release** for separate platform tasks. A pass describes the recorded checks. It cannot prove ownership or guarantee acceptance.
