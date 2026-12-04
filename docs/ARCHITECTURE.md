# Storage Viewer — current status, HLD and LLD

As assessed on 17 October 2026. This describes the current working tree at commit `e86c980`, including uncommitted changes. 
It is an implementation description, not a promise of release readiness.

## 1. Where the project stands

**Verified in source:** Storage Viewer is a local desktop utility that measures folder sizes, shows process usage, suggests cleanup candidates, 
and previews and applies file organisation. 
Python supplies the behaviour; a local HTML page supplies four tabs through pywebview.

Think of the UI as a control desk, `Api` as the dispatcher, workers as inspectors, 
and the journal as the record of organisation operations.
Unlike a simple inspection tool, the dispatcher also authorises filesystem changes after review, or through explicitly enabled watcher auto mode.

| Area | Current implementation | Verification boundary |
|---|---|---|
| Storage | Capacity, volumes, folder selection, drill-down, breadcrumbs, sort, type breakdown, top 20 files, cancellation, partial results | Scanner unit tests passed in this assessment |
| Processes | CPU and memory sampling through psutil; UI refreshes every 2 seconds | Process-list test blocked by sandbox permission |
| Cleanup | Large/old files, installers/archives, empty folders, exact duplicates, developer build clutter, ignore list; confirmed Trash action | Cleanup unit tests passed; native Trash interaction not exercised here |
| Organise | Screenshots and type presets; move/copy to destination; grouping inside one folder; view-only grouping; preview, filtering and pagination | Organisation unit tests passed; current UI not exercised here |
| Safeguards | Protected paths/types, no-overwrite operations, linked PowerPoint asset warnings, revalidation, journal and conditional undo | Unit coverage exists; these are prototype safeguards, not race-proof guarantees |
| Rules and watcher | JSON rules, import/export, overlap warnings, opt-in suggest/auto watcher while app is open | Rule/watcher unit tests passed |
| Packaging | Mac/Windows build scripts, PyInstaller spec, signing/notarisation script; local `dist/StorageViewer.app` exists | Existing binary freshness, signing and clean-machine behaviour not verified |
| Commercial release | No account, billing, updater or cloud backend | Release validation remains necessary |

**Assessment:** a functional prototype suitable for controlled validation. Public-release readiness has not been established.

### Evidence from this assessment

Command: `.venv/bin/python -m unittest discover -s tests -v`.

Result: **66 tests ran; 65 passed and 1 errored**. `test_process_sampler_first_sample_has_no_cpu` could not enumerate macOS processes: `PermissionError: [Errno 1] Operation not permitted` from psutil's `sysctl` call. This run does not establish an all-green test suite. Native UI smoke tests and packaging were not run.

The working tree already contained changes to README.md, app.py, index.html, organise.py, tests/test_organise.py and tests/ui_smoke.py. They were included in this architecture assessment and left intact.

### Documentation conflicts

AGENTS.md describes a read-only, three-tab app. The current implementation has four tabs and permits file changes. Its read-only convention is still relevant to measurement but no longer describes the complete runtime. README.md, features.md and RELEASE_CHECKLIST.md also contain older statements that conflict with current code: missing processes/cleanup/organisation, no database, absent Windows adapter, and unfinished scanner improvements. `app.py` and `mover.py` contain outdated module docstrings too. For current behaviour, the source takes precedence in this document; historical release claims remain unverified.

## 2. High-level design (HLD)

### Purpose and users

Help a desktop user understand storage usage and process resource consumption, then review cleanup or organisation actions before changing files. Developer build clutter and screenshot/Downloads organisation are implemented use cases. Commercial demand and willingness to pay remain assumptions, not measured results.

### Runtime and boundaries

- One Python application process with an embedded native WebView.
- One self-contained `index.html`: HTML, CSS and JavaScript; no frontend framework or external assets.
- JavaScript calls Python methods through `window.pywebview.api`; no HTTP server or REST API.
- Storage and findings use background threads. The optional watcher has a separate thread.
- Local persistence comprises SQLite organisation history, JSON rules/ignore settings, and a JSONL cleanup log.
- OS integration supplies folder selection, volume data, process metrics, Trash and macOS thumbnails.
- No cloud, telemetry, accounts, AI classification or network service in the implemented application architecture.

### Architecture flow diagram

Solid arrows are labelled with their role. All components shown are local to the user's machine.

```mermaid
flowchart TB
    User[Desktop user] -->|clicks and confirms| UI[index.html: Storage / Processes / Cleanup / Organise]
    UI -->|async bridge method calls| API[app.py: Api dispatcher]
    API -->|native folder picker| WV[pywebview desktop window]
    API -->|start background job| SC[scanner.py: ScanJob]
    API -->|start background job| F[findings.py: FindingsJob]
    API -->|sample on request| P[processes.py: ProcessSampler]
    API -->|build reviewed Trash plan / apply| C[cleanup.py: CleanupPlanner]
    API -->|build preview| O[organise.py: build_plan]
    O -->|dependency lookup input| R[refs.py: PowerPoint link index]
    API -->|confirmed selections / undo| M[mover.py: Mover]
    API -->|configure / read status| W[watcher.py: Watcher]
    W -->|periodic previews| O
    W -->|enabled auto-mode selections| M
    API -->|save / load| Settings[rules.py and ignore.py]
    W -->|read rules| Settings
    M -->|record / recover operations| DB[(journal.sqlite3)]
    Settings -->|persist| JSON[(rules.json / ignored.json)]
    C -->|append results| Log[(history.jsonl)]
    SC -->|metadata only| FS[Local filesystem]
    F -->|metadata and duplicate contents| FS
    R -->|read pptx relationships| FS
    M -->|copy / link / unlink files| FS
    C -->|Trash via adapter| OS[platform_adapter.py and OS services]
    P -->|psutil metrics| OS
    API -->|volumes / platform paths| OS
    API -->|request thumbnails| T[thumbs.py: bounded macOS sips]
    T -->|read images / temporary output| FS
    API -->|snapshots and results| UI
```

The watcher calls `build_plan` with an index supplied by its own reference scan/cache. The manual preview API scans presentations before invoking `build_plan`; the plan builder receives this index rather than discovering it itself.

### Responsibilities and trade-offs

| Design choice | Benefit | Cost or limitation |
|---|---|---|
| Python + local WebView | Small implementation and native desktop shell | Native packaging and permissions require platform testing |
| Plain single-file UI | No build chain or remote assets | Growing file combines rendering, interaction and state |
| Fresh scan on drill-down | No stale persistent inventory | Repeated traversal costs time |
| Logical file sizes | Simple, explainable measurement | Cannot reconcile APFS physical usage |
| Preview before manual mutation | Users can inspect individual decisions | Preview can become stale; apply must revalidate |
| SQLite operation journal | Organisation history, recovery and undo | Filesystem changes and DB commits are not one atomic transaction |
| Deterministic rules | Explainable, offline classification | Extension/name heuristics do not understand file meaning |

## 3. Low-level design (LLD)

### Entry point and bridge

Evidence: [app.py](../app.py), especially `Api` at line 20 and `main` at line 222.

`main()` creates `Api`, reads the adjacent/bundled HTML and creates a 1080×760 window with a 760×540 minimum. It binds close events to scan cancellation and watcher shutdown, then starts pywebview with debugging disabled.

`Api.__init__()` creates the sampler, planners, SQLite journal, mover, rule/ignore stores and watcher. It calls `Mover.reconcile()` before the UI opens. Recovery can complete interrupted filesystem operations, so startup is not wholly read-only.

| API group | Methods | Behaviour |
|---|---|---|
| Overview | `overview`, `volumes`, `choose_folder` | Disk capacity, platform labels, native selection; selected folders enter allowed scope |
| Storage | `start_scan`, `scan_status`, `cancel_scan` | Single storage job; snapshots admit discovered folders for drill-down |
| Processes | `processes` | Samples process and machine CPU/memory |
| Findings | `start_findings`, `findings_status` | Single findings job, independent of storage job |
| Cleanup | `preview_cleanup`, `apply_cleanup` | Build from completed/partial findings; consume plan on apply |
| Ignores | `ignore_add`, `ignore_remove`, `ignore_list` | Persist cleanup exclusions |
| Organise | `organise_preview`, `organise_apply`, `thumbnails` | Build plan, store actionable previews in memory, consume on apply |
| History | `history`, `undo` | Recent organisation batches and conditional reversal |
| Rules | `rules_list`, `rules_save`, `rules_delete`, `rules_export`, `rules_import` | Validate declarative JSON; report overlaps |
| Watcher | `watch_start`, `watch_stop`, `watch_pause`, `watch_status` | Configure in-process periodic suggestion/auto behaviour |

Allowed paths initially include home, platform roots and standard folders. Picker selections and discovered storage rows extend them. `_ok_folder()` also accepts an immediate child of an allowed folder. These checks are application scope controls, not a hostile-filesystem security boundary.

### Storage algorithm and state

Evidence: [scanner.py](../scanner.py), `ScanJob` at line 28; [index.html](../index.html), storage polling at line 23.

1. Capture root device ID, start time, cancellation event and state lock.
2. Enumerate immediate children first so queued rows appear before recursive sizing.
3. Skip symlinks, special files and directories on a different device.
4. Traverse each folder iteratively with a stack using `os.scandir` and `stat(follow_symlinks=False)`.
5. Aggregate logical `st_size`, counts, extension categories and a heap of the 20 largest files.
6. Copy state under the lock for each snapshot; return rows sorted by bytes.
7. Freeze elapsed time when execution ends.

Scan snapshot fields: `path`, `status`, `rows`, `files`, `bytes`, `errors`, `links`, `mounts_skipped`, `error_samples`, `top_files`, `types`, `current`, `elapsed`.

Row fields: `name`, `path`, `kind`, `bytes`, `files`, `errors`, `status`.

```mermaid
stateDiagram-v2
    [*] --> scanning
    scanning --> complete: traversal ends without errors
    scanning --> partial: traversal ends with access or metadata errors
    scanning --> cancelled: cooperative cancellation observed
    scanning --> failed: unexpected exception
```

Row states include queued, scanning, complete, partial, unavailable and not scanned. Error samples are capped at 20. Immediate-child rows and the traversal stack are not strictly bounded. Storage retains no complete recursive inventory or scan cache. `cancel_scan()` signals both storage and findings jobs.

### Findings and cleanup

Evidence: [findings.py](../findings.py), [cleanup.py](../cleanup.py).

Defaults: large ≥100 MB; old ≥180 days and ≥10 MB; duplicate eligibility ≥1 MB. Finds installers/archives by extension, empty folders, and recognised developer output directories. Manifest checks distinguish node_modules, Pods and Rust target; Xcode DerivedData is also covered.

Duplicate detection groups candidates by size, hashes contents and verifies equal content. Findings displays are capped, generally at 100 items/groups; underlying candidate collection is not a bounded storage inventory. Job phases include walking, hashing and done.

Cleanup preview accepts only paths present in the findings snapshot. It blocks protected paths, the review root, and a selection removing every known duplicate copy. Apply consumes the plan ID, rechecks metadata/type or folder conditions, checks that another duplicate path remains, then delegates to `send2trash` through the platform adapter. It appends a JSONL result log. In-app organisation undo does not cover cleanup; users restore via the OS Trash UI.

Developer-directory checks are weaker than a recursive content snapshot: they establish directory identity by path/type, not that all contents are unchanged since review. Duplicate-preservation checks at apply time establish another path exists, not a fresh proof of identical contents.

### Organisation plans and execution

Evidence: [organise.py](../organise.py), [mover.py](../mover.py), [refs.py](../refs.py), [thumbs.py](../thumbs.py).

`build_plan()` supports `elsewhere`, `inside` and `view`. Inside/view require one source and no recursion; existing folders remain intact. Local by-type grouping includes Other and names the video folder Videos. Separate-destination saved rules retain their existing behaviour.

A plan has a deterministic 16-character hash ID, rule version, mode/settings, sources/destination, up to 2,000 rows and summary counts. Each row carries `src`, `dst`, `category`, `rule`, `reason`, `bytes`, `mtime`, `status`, `warnings`, `selected`, `op`, `referenced_by`, and `conflict`.

PowerPoint external relationships warn about linked assets; embedded assets are excluded. Manual checks cover selected sources plus Documents/Desktop/Downloads, subject to limits and unreadable files. Linked assets cannot be moved through `organise_apply`; copying is allowed. This is not a general dependency checker for all document formats.

View-only plans are not stored for apply. Actionable plans remain in API memory until consumed; they do not survive restart. Thumbnail requests are capped at 24 images, 25 MB input each, and bounded output; macOS uses `sips` and returns data URIs. View-only thumbnails currently have no stored plan to look up.

Mover execution:

- Commit a `pending` operation to SQLite before changing files.
- Recheck regular-file type, size and integer-second modification time.
- Same-volume move: `os.link(src, dst)`, then `os.unlink(src)`; an existing destination fails atomically.
- Copy: open destination with exclusive creation, stream bytes, copy metadata.
- Cross-volume move: copy into a hidden temporary file at the destination, flush/fsync, verify size and SHA-256, recheck source metadata, create final destination without overwriting, then unlink source.
- Collision policy: skip or try numbered names.
- Record done/skipped/failed. Undo processes completed operations in reverse, refuses occupied source paths and checks destination type, size and recorded inode. Copy undo sends the copy to Trash.

These checks do not guarantee detection of every edit: same-size content changes and some metadata races can evade them. Undo does not perform a complete content comparison. Recovery examines pending source/destination paths and may finish a move; it is not a full transactional rollback system.

### Persistence model

On macOS, files reside under `~/Library/Application Support/StorageViewer/`.

| Store | Schema / purpose |
|---|---|
| `journal.sqlite3` → `batches` | `id`, `at`, `label`, `plan_id` |
| `journal.sqlite3` → `ops` | `batch`, `idx`, `kind`, `src`, `dst`, `size`, `mtime`, `ino`, `status`, `detail` |
| `rules.json` | Rules: name, sources, dest, preset, group_by, recursive, conflict, priority, exclude, version |
| `ignored.json` | Cleanup exclusion paths |
| `history.jsonl` | Append-only cleanup summaries and per-item outcomes |
| In memory | Current jobs, allowed folders, actionable plans, browser navigation history, watcher state/cache/log |

There is no persistent scan index. JSON writes are direct file writes; they are not a transactional settings database. Journal history returns the most recent 20 batches by default.

### Concurrency and watcher

The storage and findings lifecycle checks share an API lock, but allow one job of each kind to coexist. Each job has its own snapshot lock. The watcher wakes every 30 seconds after being enabled; it begins paused and runs only while the app remains open.

It resolves saved scopes, builds plans, ignores partial-download names and configured exclusions, and waits for the same size/mtime across ticks with a minimum age of 10 seconds. Auto batches contain at most 25 operations and skip known linked assets. The reference cache lasts up to 600 seconds. Suggest mode reports matching counts without moving files.

`Journal` uses a SQLite connection with `check_same_thread=False`; there is no explicit shared mover/journal serialisation lock. Foreground apply, undo and watcher mutation therefore need concurrency validation before release. Long bridge operations such as previews, copies and hashing also require real UI responsiveness checks.

### UI and security boundary

Bridge readiness is detected with `pywebviewready` plus a short fallback timer. Storage polls at 600 ms, findings at 800 ms, and processes at 2 seconds while visible. Filenames generally render through `textContent`. CSP blocks network connections and permits inline script/style and bridge-required `unsafe-eval`; images are data URIs.

The app runs with the user's permissions, without root escalation. Permission failures produce incomplete observations. File contents are read for more than duplicates now: organisation copies/hash verification, presentation relationships and thumbnails also read bytes. Scanning itself remains metadata-only.

## 4. End-to-end architecture sequences

### Example: inspect Downloads

```mermaid
sequenceDiagram
    actor User
    participant UI as Local HTML UI
    participant API as Python Api
    participant Job as ScanJob thread
    participant FS as Filesystem
    User->>UI: Scan Downloads
    UI->>API: await start_scan(path)
    API->>API: Validate allowed scope and active job
    API->>Job: Start daemon thread
    API-->>UI: true
    Job->>FS: scandir / stat, metadata only
    FS-->>Job: Entries, sizes or permission errors
    Job->>Job: Aggregate under state lock
    loop Every 600 ms while scanning
        UI->>API: await scan_status()
        API->>Job: snapshot()
        Job-->>API: Copied state
        API-->>UI: Rows, counts, errors, status
        UI->>UI: Render totals, bars and rows
    end
    User->>UI: Open child folder
    UI->>API: start_scan(child path), fresh traversal
```

### Example: organise Downloads and undo

```mermaid
sequenceDiagram
    actor User
    participant UI as Organise UI
    participant API as Python Api
    participant Plan as refs + build_plan
    participant M as Mover
    participant DB as SQLite journal
    participant FS as Filesystem
    User->>UI: Choose source, mode and grouping; Preview
    UI->>API: organise_preview(settings)
    API->>Plan: Scan presentation links; build deterministic plan
    Plan-->>API: Rows, proposed paths, warnings, plan ID
    API-->>UI: Preview
    User->>UI: Select move/copy and Confirm
    UI->>API: organise_apply(plan ID, choices)
    API->>API: Consume plan; disallow linked-asset moves
    API->>M: apply(plan, selections)
    M->>DB: Commit batch and pending operation
    M->>FS: Revalidate; exclusive copy/link; unlink for move
    FS-->>M: Outcome
    M->>DB: Commit operation result
    M-->>UI: Batch ID and result counts, via API
    User->>UI: History: confirm undo
    UI->>API: undo(batch ID)
    API->>M: Reverse completed operations
    M->>FS: Check destination and original path; restore or skip
    M->>DB: Record undo results
    M-->>UI: Undone/skipped counts, via API
```

## 5. Limits and next steps

**Verified measurement limits:** logical sizes differ from allocated physical storage; hard links count per pathname; APFS clones, snapshots, compression and sparse/cloud files complicate reconciliation. Skipping different-device directories improves scope but does not make `/` an authoritative physical disk report. Files can change during scans; cancellation is cooperative.

**Proposed validation order:**

1. Run the existing unit command in a normal terminal with process-list permission. Completion check: all 66 tests pass or any remaining failures are investigated.
2. Run `.venv/bin/python tests/ui_smoke.py` on macOS, then manually inspect all four tabs using disposable fixture files. Check preview, confirmation, cancellation, copy/move, undo and watcher modes.
3. Validate concurrent watcher/manual operations, interrupted and renamed-destination recovery, permission denial, real external drives, same-size file edits, and large-directory responsiveness. Record timings and failures rather than claiming safety from happy-path tests.
4. Rebuild with `bash build_macos.sh`; check the current source is bundled and test on a clean Mac. Verify Apple Silicon and Intel separately if both are supported.
5. Reconcile stale project documentation, complete Developer ID signing/notarisation and clean-machine Gatekeeper testing before public distribution. Windows remains a separate hardware validation effort.

No application code was changed for this assessment. Expected value is easier review of disk usage and predictable organisation; measured time savings, demand and pricing remain unknown. Finder, macOS Storage settings and Activity Monitor remain simpler options when no reviewed organisation workflow is needed.
