# How AssetQuill works

[Showcase](README.md) · [Example project](DEMO.md)

## Design

A Windows Forms launcher manages watched projects. Each project has a local worker and a browser dashboard served on loopback. A separate offline dashboard can review a saved project without the connected worker. The screenshots in this repository use that offline view.

```mermaid
flowchart TD
    A[Selected project files] --> B[Scanner and file fingerprints]
    C[Optional MCP client] --> D[Proposed source records]
    D --> E[(Local SQLite register)]
    B --> E
    F[Reviewer and evidence] --> E
    E --> G[Scope and dependency checks]
    G --> H[Release checklist]
    G --> I[Social publishing review]
    G --> J[Assets needing attention]
```

| Component | Implementation and purpose |
| --- | --- |
| Desktop | C# and Windows Forms manage project workers, tray controls and backups. |
| Local service | Node.js 24 runs file analysis, serves the dashboard and supports a separate MCP process. |
| Storage | SQLite stores project history and evidence. SHA-256 fingerprints identify file content. |
| Interface | JavaScript, HTML and CSS present the review queue and destination checks. |
| Distribution | NSIS packages a Windows x64 runtime. The beta verifies manually supplied update files against a signed record. |

## Production workflow

### File identity and permission are separate

A renamed file can have identical bytes. A visually similar file can have a different license. AssetQuill uses exact matches to find evidence and checks the scope of the recorded permission separately. A similarity suggestion requires review.

### A restriction follows the dependency

A video can have a complete record of its own while a linked recording is restricted. The evaluator walks source links for each destination, remembers results during that evaluation and reports the originating blocker. Missing inputs and cycles require attention. The graph is only as complete as the recorded links and references the scanner can read.

### Bulk review records a decision for specific file versions

The dashboard groups eligible records with matching source, media, terms and evidence. A reviewer confirms commercial scope for the displayed fingerprints and selected destinations. A replacement file can reopen review. New files do not join an earlier batch automatically. [Try a two-file batch](PRODUCTION.md#4-review-a-batch-during-production).

### One generator call can set up a folder

A generator proposes the folder and source. The reviewer checks the evidence, intended use and applicable conditions. Later scans apply the reviewed decision to matching files. Conflicting details, missing proof or an expired rule can reopen review. Folder membership alone cannot authenticate the source.

## Testing and limitations

The development build passed 18 automated suites during the beta packaging cycle. One fixture tested a single setup call followed by 100 qualifying images and two unrelated files. Others covered conflicting records, expiry, backup recovery and dependency propagation. These are engineering checks on controlled inputs. They do not measure real-world copyright detection accuracy.

The packaged beta passed desktop and local dashboard smoke tests. An isolated test installer also verified file integrity, launch, reinstallation and removal with Windows registration disabled. Full installation, upgrade and removal on a clean Windows machine remain validation work. The beta disables live provider lookups, page retrieval, model calls and cross-project evidence transfers. External links, cloud-synced folders and optional MCP clients have their own data handling. Local evidence is sensitive and has no separate application-level encryption.

## Development disclosure

AssetQuill is a solo, AI-assisted development project. OpenAI Codex assisted with implementation, testing, packaging and documentation. The example records are synthetic. Product names identify intended workflows and do not imply endorsement.
