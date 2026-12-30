# AssetQuill

**Track asset permissions as you create. Review matching files in bulk.**

AssetQuill is a Windows app for creators working on games, apps, videos and social posts. Watch a production folder, keep the agreement with the asset record and see where each asset is used. When a sound appears in your game, trailer and launch post, you can follow its recorded links back to one agreement.

**Free Windows beta 1.13.7** · Windows x64 · English and 简体中文

[Download the Windows x64 installer](https://github.com/songyuchen2584/AssetQuill-Showcase/releases/download/v1.13.7-beta/AssetQuill-1.13.7-Free.exe) · [Release notes and checksum](https://github.com/songyuchen2584/AssetQuill-Showcase/releases/tag/v1.13.7-beta) · [Installation guide](INSTALL.md)

**Unsigned prerelease.** Windows may show “Unknown publisher” or a SmartScreen warning. Verify the SHA-256 checksum before installing. No invitation is required.

## Your first production batch

**[Start the setup tutorial](PRODUCTION.md)** · [Connect MCP](PRODUCTION.md#optional-setup-with-codex-or-another-mcp-client) · [Review a batch](PRODUCTION.md#4-review-a-batch-during-production)

1. **Create a project.** Choose **Add project**, select your working folder and destinations, and leave **Monitor future changes automatically** on.
2. **Record the source once.** Archive the applicable agreement. Create a dedicated folder profile manually or let your generator propose one through MCP.
3. **Review matching files together.** Open **Overview → Review together → Review N files**. Verify the listed files, evidence, credits and covered destinations in one decision.
4. **Track reuse.** Link source files to finished exports. Check the affected destinations when a file changes or a restriction appears.

### What happens to portrait 101?

Suppose you review 100 eligible portraits together. That decision covers those 100 file versions. When the generator saves portrait 101, the scanner can apply the same source details without another MCP call. The new file still needs review unless a separate verified folder rule covers it.

Link your saved agreement under **Provider terms**. AssetQuill checks it during individual reviews, bulk reviews and folder approvals. A detected commercial prohibition can block every linked export. Importing a document never approves an asset. [See why a group might be missing](PRODUCTION.md#why-is-there-no-batch-button).

## See how a restriction travels

[Watch the 16-second demo](media/walkthrough.gif) · [Follow the case study](DEMO.md) · [Explore the architecture](ENGINEERING.md) · [Share feedback](https://github.com/songyuchen2584/AssetQuill-Showcase/issues/new/choose)

![AssetQuill identifies a noncommercial audio file affecting a trailer on Steam and YouTube. Eight of twelve asset records pass.](media/overview.png)

*Lantern Vale is a fictional project. The screenshots use the offline dashboard with synthetic records.*

### One track, two blocked files

The reviewer has a personal-use agreement for `river-at-dusk.wav`. The project is commercial. AssetQuill follows the recorded link from the trailer to the track and identifies the same source in both the Steam and YouTube checks.

| Recorded result | Original agreement | After a fictional amendment |
| --- | ---: | ---: |
| Passed | 8 | 10 |
| Blocked | 2 | 0 |
| Still need attention | 2 | 2 |

The amendment covers the track and its use in the trailer. The missing artwork evidence and font credit stay open. [See the updated dashboard](media/resolved.png).

## During production and at release

- **Inventory a project.** Run a one-time audit or watch a folder. Fingerprints help identify changed files and exact copies.
- **Record origin and evidence.** Keep receipts, agreements, generator details and review decisions alongside asset records in a local database.
- **Trace dependencies.** See which recorded input affects an export. Unlinked inputs can still be missed.
- **Prepare for release.** Separate asset issues from platform tasks. Social workflows cover YouTube, TikTok, Instagram and Snapchat Spotlight.

## Already have a project?

A one-time audit can find existing files, nearby licenses and some embedded clues. A file alone may not reveal its generator, subscription or original terms. Start monitoring before the next delivery so you can record those facts while they are available.

## Project status

This repository contains public documentation and demonstrations. Windows installers are distributed separately through GitHub Releases. The application source, invitations and private records remain private. The Windows beta runs locally with provider downloads and account connections disabled. The dashboard checks recorded evidence. It cannot authenticate ownership, issue licenses or guarantee approval or monetization.

The current focus is maintenance through real creative projects. Priorities include testing installation and recovery on clean Windows machines, improving Godot dependency reporting and making evidence exceptions easier to understand. See the [installation guide](INSTALL.md) and [free beta terms](TERMS.txt).

[Engineering decisions and testing](ENGINEERING.md) · [Project notice](NOTICE.md) · [Feedback guidelines](FEEDBACK.md)
