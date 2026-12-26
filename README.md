# Smart File Organizer

A desktop tool that scans a folder (a local drive or a OneDrive synced folder, or OneDrive through Microsoft Graph), proposes how to organise it, and changes files only after you approve a preview. Every change is journalled and can be rolled back.

## Safety model

| Rule | How it is enforced |
|---|---|
| Dry run by default | The UI starts with **DRY-RUN** ticked. Turning it off needs a confirmation, and so does each Execute. On the CLI, `execute` only changes files with `--apply` and a typed `YES`. |
| No deletion | "Delete" means *move to* `<root>/_quarantine/<plan-id>/`, keeping the original sub-path. Permanent deletion is a separate **Purge quarantine…** action that asks for the batch name and then the word `DELETE`. |
| No overwrite | Targets get `_2`, `_3`… suffixes if the name is already taken. The move itself refuses to replace a file: Windows `rename` fails on an existing target, and POSIX uses `link`+`unlink`. |
| Locked, changed or online-only files | Skipped and reported. Windows detects files in use by opening them with no sharing. A file whose size changed since the scan is skipped. OneDrive online-only placeholders are never opened, hashed or moved (`onedrive.move_online_only: false`). |
| Verify after every move | The destination must exist, the source must be gone, and size, modification time and SHA-256 must match. If verification fails, the file is moved back. |
| Recovery manifest | `manifests/<run-id>.jsonl`. Every step is written and fsynced *before* and *after* it runs, so an interrupted run can still be rolled back. A copy goes to `<root>/99_Organization_Reports/`. |
| Rollback | Reverses moves in the opposite order and removes the folders the run created. Files edited after the move are skipped unless you tick *Restore files modified after the move*. |
| Timestamps | Same-volume moves are renames, which keep all timestamps. A cross-volume move uses `copy2`, which keeps the modification and access times but not the Windows creation time. |
| Privacy | Nothing is uploaded anywhere. Content classification is **off** by default; when on, text is read locally and held only in memory. Logs and reports show the path and category of a personal document, never its contents. Runs of 6+ digits in personal file names are masked (`Aadhaar_******.pdf`). |
| Excluded locations | OS and application folders (Windows, Program Files, AppData, Library, node_modules, .git…), system and hidden folders, and links/junctions. System locations are refused as a root. |

## Install

Python 3.10+ (tested on 3.12, Windows 11).

```bash
python -m venv .venv
```
```bash
.venv\Scripts\python -m pip install -r requirements.txt
```
Optional, for reading PDF and DOCX text when content classification is on:
```bash
.venv\Scripts\python -m pip install -r requirements-content.txt
```
On macOS or Linux use `.venv/bin/python`.

## Run

Desktop UI:
```bash
.venv\Scripts\python -m smart_organizer
```

1. **Select Root Directory** (or Browse…).
2. **Scan** lists every file and folder, and flags odd names (no extension, `final_new_latest`, `(1)`, generic names, double extensions).
3–6. **Analyse Personal / Empty / Duplicates / Suggest Organization** build the plan once, then switch the view.
7. **Preview** lists the approved changes and writes a preview Excel report.
8. **Execute** simulates the run in dry-run mode. With dry-run off it applies the approved changes.
9. **View Activity Logs**.
10. **Rollback** a previous run.

In the table, double-click the **Approve** column (or press Space) to approve or unapprove a move or quarantine. Double-click **Rename** to accept a suggested name. Rows are colour-coded: yellow means medium confidence and needs your confirmation; grey means manual review. Select a row to see *why* it was classified that way.

Command line (same engine):
```bash
.venv\Scripts\python -m smart_organizer plan --root "D:\Data"
```
```bash
.venv\Scripts\python -m smart_organizer execute --root "D:\Data" --plan <plan.json>
```
```bash
.venv\Scripts\python -m smart_organizer execute --root "D:\Data" --plan <plan.json> --apply
```
```bash
.venv\Scripts\python -m smart_organizer rollback --root "D:\Data" --run <run-id>
```

Try it on generated data first:
```bash
.venv\Scripts\python tools\make_demo_tree.py %TEMP%\sfo-demo
```

## What it decides

| Confidence | Score | Default |
|---|---|---|
| High | ≥ 0.75 | Move is pre-approved in the preview |
| Medium | ≥ 0.50 | Proposed, waits for your approval |
| Low | < 0.50 | Left where it is, listed under *Manual review* |

Signals: a file-name keyword (0.6, plus 0.1 per extra keyword), a parent-folder name (0.3), the extension (per category), a known project name (0.85), a project detected from folder names (0.6, never pre-approved), and document content (0.3–0.5, only when enabled). Ties go to the category listed first in `config.yaml`.

- **Personal documents** go to `personal_sks/<original sub-path>/<original name>` and are never renamed. Strong words (passport, aadhaar, payslip, resume…) give high confidence. Ambiguous words (pan, cv, visa, salary, certificate…) give medium. Camera-style photo names give medium. Any work evidence (client, confidential, project name, a strong work keyword) caps the score at medium; a project name caps it at low. This keeps confidential project files out of `personal_sks`.
- **Duplicates**: files are grouped by size, then by SHA-256 (quickXorHash on OneDrive Business). The copy kept is, in order: one already inside the organised hierarchy, one whose name does not look like a copy, the oldest, the shortest path. The other copies are proposed for quarantine, **never pre-approved**.
- **Empty and temporary files**: zero-byte files (except `.gitkeep`, `__init__.py`…), top-most empty folders, and temp or cache names (`~$*`, `*.tmp`, `Thumbs.db`, `.DS_Store`…) not modified for 7 days. All are pre-approved for *quarantine*, not deletion.
- **Already appropriate**: nothing is moved if it is already in the organised hierarchy, inside a known or detected project folder, or in a folder whose name matches its category (e.g. `Reports/`).
- **Renames** follow `Project_Description_YYYYMMDD.ext` and keep the extension. They are **never pre-approved**. The *Rename mapping* sheet lists every original and suggested name.

## Configuration

`config.yaml` holds the target hierarchy, categories and keywords, known projects (e.g. `Jefferies`), thresholds, exclusions, temp patterns, the naming pattern and privacy options. Plans, manifests, logs and reports live outside the scanned root, in `%LOCALAPPDATA%\SmartFileOrganizer\<root>_<hash>\` (override with `state_dir`), so a dry run leaves the root untouched. After a real run, the report and manifest are also copied to `<root>/99_Organization_Reports/`.

## OneDrive

- **Synced folder (recommended)**: select `C:\Users\<you>\OneDrive - <Org>` as a local root. Online-only placeholders are detected from their file attributes and left alone, so a scan never downloads your OneDrive.
- **Microsoft Graph (cloud-only files)**: select *OneDrive (Graph API)* and enter a drive path such as `/Documents`. This needs an Azure AD app registration that your tenant admin may have to approve:
  1. Register an app with a mobile/desktop redirect URI, and set **Allow public client flows** to *Yes*.
  2. Add the delegated permission `Files.ReadWrite`.
  3. Put its client ID in `onedrive.client_id`.
  4. On first use, a device code is shown; sign in at microsoft.com/devicelogin.

  The token cache is encrypted with Windows DPAPI (or the OS keyring on macOS/Linux) in the state folder. Moves use `conflictBehavior=fail`, so nothing is overwritten. In Graph mode, a purge sends items to the OneDrive recycle bin.

## Reports

Each preview or run writes `organization_report_<run>.xlsx` and `.csv`. The workbook has these sheets: Summary (the dashboard figures), Plan, Duplicates, Needs review, Rename mapping and Inventory. The Plan sheet columns are: original path, file name, type, size, suggested category, suggested destination, suggested name, confidence, proposed action, approval, execution status, final path, duplicate group and reasons. Examples generated from the demo tree are in `samples/`.

## Tests

```bash
.venv\Scripts\python -m pytest -q tests
```

The tests cover:
- the inventory and its exclusions
- a dry run that leaves every file's hash and timestamp unchanged
- execute followed by rollback restoring the exact tree
- no overwrite
- locked and changed files being skipped
- detection of duplicates, empty folders and temp files
- personal files being moved, with planted content absent from logs and reports
- interrupted-run recovery
- report columns
- classification and naming rules
- the Graph client (paging, throttling retry, 404, 409)
- a full Graph execute and rollback against an in-memory drive

## Known limits

- The Graph integration is tested against mocked responses only. It has not been run against a live tenant (no client ID was available).
- On macOS and Linux, file locks are advisory, so a file open in another app is not always detected.
- Cross-volume moves (rare, since quarantine and targets live under the root) do not preserve the Windows creation time.
- The recovery manifest has to hold real paths so it can roll back. Its copy in `99_Organization_Reports` therefore shows personal file names unmasked.
- Classification is rule-based. Tune the keywords in `config.yaml` to your own vocabulary.

## Layout

```
smart_organizer/
  config.py        config loading, state folder per root
  models.py        FileRecord, PlanItem, Plan
  storage/local.py local/synced file system: scan, lock check, no-overwrite move
  storage/graph.py Microsoft Graph client, MSAL device-code sign-in, DPAPI token cache
  scanner.py       inventory and name flags
  cleanup.py       zero-byte, temp, empty folders
  duplicates.py    size + hash grouping, keep recommendation
  classifier.py    confidence-scored categories, personal detection, project detection
  content.py       local PDF/DOCX/TXT text (optional)
  naming.py        rename suggestions
  planner.py       builds the approvable plan, dashboard figures
  executor.py      execution, manifest, verification, rollback
  report.py        Excel/CSV
  privacy.py       masking for logs and reports
  core.py          Organizer session used by UI and CLI
  ui/app.py        tkinter interface
tools/make_demo_tree.py   synthetic test data
tests/                    pytest suite
samples/                  sample reports from the demo tree
```
