# AssetQuill

**Which file is holding up your release?**

AssetQuill is a Windows app for tracing creative assets back to the evidence behind their use. It started with a problem in indie game development. When a game, its trailer and a social post all use the same music, a restriction on one track can affect all three.

**Free Windows beta 1.13.2** · Windows x64 · English and 简体中文 · Public portfolio

[Download the Windows x64 installer](https://github.com/songyuchen2584/AssetQuill-Showcase/releases/download/v1.13.2-beta/AssetQuill-1.13.2-Free.exe) · [Release notes and checksum](https://github.com/songyuchen2584/AssetQuill-Showcase/releases/tag/v1.13.2-beta) · [Installation guide](INSTALL.md)

**Unsigned prerelease.** Windows may show “Unknown publisher” or a SmartScreen warning. Verify the SHA-256 checksum before installing. No invitation is required.

[Watch the 16-second demo](media/walkthrough.gif) · [Follow the case study](DEMO.md) · [Explore the architecture](ENGINEERING.md) · [Share feedback](https://github.com/songyuchen2584/AssetQuill-Showcase/issues/new/choose)

![AssetQuill identifies a noncommercial audio file affecting a trailer on Steam and YouTube. Eight of twelve asset records pass.](media/overview.png)

*Lantern Vale is a fictional project. The screenshots use the offline dashboard with synthetic records.*

## One track, two blocked files

The reviewer has a personal-use agreement for `river-at-dusk.wav`. The project is commercial. AssetQuill follows the recorded link from the trailer to the track and identifies the same source in both the Steam and YouTube checks.

| Recorded result | Original agreement | After a fictional amendment |
| --- | ---: | ---: |
| Passed | 8 | 10 |
| Blocked | 2 | 0 |
| Still need attention | 2 | 2 |

The amendment covers the track and its use in the trailer. The missing artwork evidence and font credit stay open. [See the updated dashboard](media/resolved.png).

## What the app does

- **Inventory a project.** Run a one-time audit or watch a folder. Fingerprints help identify changed files and exact copies.
- **Record origin and evidence.** Keep receipts, agreements, generator details and review decisions alongside asset records in a local database.
- **Review a folder once.** A generator can propose a folder profile through the Model Context Protocol (MCP). After a human reviews the scope, qualifying additions can inherit that decision without another generator call.
- **Trace dependencies.** See which recorded input affects an export. Unlinked inputs can still be missed.
- **Prepare for release.** Separate asset issues from platform tasks. Social workflows cover YouTube, TikTok, Instagram and Snapchat Spotlight.

## Project status

This repository contains public documentation and demonstrations. Windows installers are distributed separately through GitHub Releases. The application source, invitations and private records remain private. The Windows beta runs locally with provider downloads and account connections disabled. The dashboard checks recorded evidence. It cannot authenticate ownership, issue licenses or guarantee approval or monetization.

The current focus is maintenance through real creative projects. Priorities include testing installation and recovery on clean Windows machines, improving Godot dependency reporting and making evidence exceptions easier to understand. See the [installation guide](INSTALL.md) and [free beta terms](TERMS.txt).

[Engineering decisions and testing](ENGINEERING.md) · [Project notice](NOTICE.md) · [Feedback guidelines](FEEDBACK.md)
