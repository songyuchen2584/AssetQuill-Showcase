# AssetQuill 1.13.2 · Free Windows beta

For Windows x64. No invitation, account, payment, separate Node.js installation or administrator access is needed. Review the [evaluation terms and privacy information](TERMS.txt) before installing.

**Unsigned installer.** Windows may show an unknown publisher or a SmartScreen warning. Do not disable Windows protections. If you cannot verify the download or your device blocks it, stop and wait for a trusted signed release.

## First installation

1. Choose **Releases** on [the official showcase](https://github.com/songyuchen2584/AssetQuill-Showcase/releases). Under Assets choose `AssetQuill-1.13.2-Free.exe`. GitHub's automatic source archives contain only the showcase.
2. In PowerShell, from the download directory, run the command below. Compare all 64 characters with the release notes. A match checks file integrity. It does not authenticate the publisher.

   ```powershell
   (Get-FileHash -Algorithm SHA256 -LiteralPath .\AssetQuill-1.13.2-Free.exe).Hash
   ```

   Expected SHA-256 for this build

   ```text
   6A08CA359F99FBF56844A72277F409A0F5B73AFE2F5980F331FDE91FF4382B86
   ```

3. Exit AssetQuill or RightsFlow from the tray. Stop connected MCP clients. Back up any existing project data under `%LOCALAPPDATA%\RightsFlow`. The app may reopen those projects. To test separately use another Windows account.
4. Open the installer, review the agreement and continue only if you agree. Start **AssetQuill Beta** from the Start menu. Choose **Settings → Try demo** for the optional sample, or **Add project** to start tracking your own work.

## Start tracking production

[Follow the step-by-step setup tutorial](PRODUCTION.md) to create a monitored project, archive evidence, connect a generator and review matching files in bulk. MCP is optional. The installer includes the local server and runtime.

Use **Settings** in the desktop window to open the demo. Use **Open project** and then **Settings** in the browser dashboard for evidence, folder profiles and MCP. The public 1.13.2 installer includes a basic lantern example. The [Lantern Vale case study](DEMO.md) uses a separate set of fictional records.

## Updates and removal

Earlier beta users can place the matching `.aqupdate` and `.exe` files together with their original filenames. Select **Settings → Beta & updates → Install update** and choose the update file. AssetQuill checks its signature, the version and the installer hash locally. This is separate from Windows code signing. Back up before upgrading. Both editions share the same installation directory.

To remove the app, quit it from the tray, disconnect MCP clients and uninstall **AssetQuill Beta** in Windows Installed apps. Your project files, evidence and backups remain. Local records have no separate application-level encryption.

## Beta limitations

The beta disables provider account connections, automatic website checks, model assistance and cross-project document transfers. Review official terms directly. A passing result reflects the records supplied. It cannot establish ownership or guarantee publication.

The installer logic was exercised in an isolated directory on a development PC. Testing on a clean Windows machine, including registration, upgrades and removal, is still pending.

[Report a problem using fictional data](FEEDBACK.md). Never post private evidence, credentials or personal information.
