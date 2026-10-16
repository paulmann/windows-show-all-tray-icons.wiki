# Backups and Snapshots

TrayIconGuard snapshots are small, human-readable JSON files that capture the promotion
state of every registered tray icon. They are the safety net under every bulk operation:
before promoting everything, restoring defaults or applying an old snapshot, the program
writes one automatically (default on). This page documents the file format, the triggers,
the retention rule and the restore semantics — including the one sharp edge worth knowing.

---

## Contents

- [Where snapshots live](#where-snapshots-live)
- [File format (schema 8)](#file-format-schema-8)
- [When snapshots are created](#when-snapshots-are-created)
- [Restore, export, delete](#restore-export-delete)
- [Retention](#retention)
- [Sharp edge: restoring resurrects vanished keys](#sharp-edge-restoring-resurrects-vanished-keys)
- [CLI equivalents](#cli-equivalents)
- [See also](#see-also)

---

## Where snapshots live

```
%LOCALAPPDATA%\TrayIconGuard\backups\TrayIconState-<yyyyMMdd-HHmmss>.json
```

Names are timestamped with local time; the Backups page and `--restore-latest` order by
file write time, newest first (`src/core/backup.cpp`).

## File format (schema 8)

```json
{
  "schema": 8,
  "app": "TrayIconGuard 8.3.0",
  "note": "auto",
  "created": "2026-10-16T09:41:07",
  "icons": [
    { "id": "{9B17123C-…}", "exe": "C:\\Program Files\\App\\app.exe",
      "iconResource": "C:\\Program Files\\App\\app.exe,-101", "promoted": true }
  ],
  "iconCount": 14,
  "promoted": 13
}
```

| Field | Meaning |
|---|---|
| `schema` | format generation; currently 8 |
| `app` | creating build's self-reported version string |
| `note` | origin: `auto` (before bulk change), `manual` (Backups page), `cli` (`--backup` / `--promote-all` auto-backup) |
| `created` | local timestamp, sortable |
| `icons[]` | per icon: store id, executable path, icon resource, promoted flag |
| `iconCount` / `promoted` | summary counters shown in the Backups list |

Writes go through the atomic helper (temporary file + `MoveFileExW` replace), so a crash
mid-write cannot truncate an existing snapshot.

## When snapshots are created

| Trigger | Note value | Gate |
|---|---|---|
| UI *Promote all now* / tray *Promote all now* | `auto` | `behavior.autoBackup` |
| `--promote-all` | `auto` (via the same path) | `behavior.autoBackup` |
| Backups page *Create snapshot now* | `manual` | always |
| `--backup` | `cli` | always |

`--restore-defaults` and restore operations themselves do not auto-snapshot; take one
first if the current state matters to you.

## Restore, export, delete

- **Restore** (row action, *Restore latest*, `--restore-latest`): reads the file, iterates
  `icons[]`, and writes `IsPromoted` per id; returns the number of values applied. A
  confirmation dialog precedes UI restores.
- **Export** (row action): copies the file verbatim to a chosen path (save dialog).
- **Delete** (row action): removes the file after confirmation; the file-name argument is
  validated to contain no `\`, `/` or `..` before use — a path-traversal guard
  (`src/core/backup.cpp:122-127`).

## Retention

After every create, the folder is pruned to the **30 newest** snapshots
(`backup::Prune(30)`). There is no age-based pruning for snapshots (unlike logs, which
rotate at 14 days).

## Sharp edge: restoring resurrects vanished keys

Restore writes `IsPromoted` through the same helper that promotes icons, and that helper
creates missing subkeys. Restoring a snapshot that mentions icons whose registrations no
longer exist therefore re-creates empty subkeys for them in `NotifyIconSettings`. Windows
will clean such orphans up on its own schedule; if you prefer not to have them, prune old
snapshots after major application uninstalls. This behavior is traced, not speculative
(`reg::SetDword` uses `RegCreateKeyExW`).

## CLI equivalents

```powershell
TrayIconGuard.exe --backup            # write a snapshot now (note: cli)
TrayIconGuard.exe --restore-latest    # apply the newest snapshot
```

Both print their outcome line and follow the exit-code contract (`0` ok, `3` failure —
e.g. `no snapshots found` when the folder is empty).

---

## See also

- [[GUI Pages Guide]] — the Backups page control by control
- [[Configuration Reference]] — `behavior.autoBackup`
- [[Troubleshooting]] — recovering from a bad bulk change
- [[Architecture]] — atomic write helper and folder layout
