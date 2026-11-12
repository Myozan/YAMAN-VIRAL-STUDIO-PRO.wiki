# QA 3.9 — Process Recovery & Backup Integrity

## Purpose

QA 3.9 hardens worker-crash cleanup and backup integrity on top of QA 3.8. Product version remains v1.8.0.

## FFmpeg process ownership

- Media commands use `app.process_control.run_media_process`.
- On Windows, each encoder process is assigned to a Job Object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`.
- When a worker is forcibly terminated, Windows closes its Job Object handle and terminates the associated FFmpeg process tree.
- If process assignment fails, the encoder is terminated and the media operation fails rather than leaving an unmanaged process.
- The shared runner is wired into the main render pipeline and face-tracked framing.
- This guarantee is specifically verified for Windows worker processes; it is not a multi-host process supervisor.

## Verified backup manifest v2

- Each workspace file and SQLite snapshot includes byte size and SHA-256 digest.
- Backup copies are read back and compared with their source before the manifest is finalized.
- The manifest is atomically renamed into place last, so an interrupted backup without a complete manifest is rejected by restore.
- SQLite uses the online backup API and is staged on local temporary storage before the NAS copy.
- Restore preflights all file paths, checksums, sizes and SQLite integrity before modifying the target.
- Restored workspace files are copied to temporary files and atomically replaced.
- Restore remains backward-compatible with v1 snapshots, which do not include hashes.

## Production lease validation

The Windows integration test uses production defaults:

| Setting | Default |
|---|---:|
| Task lease | 90 seconds |
| Task lease heartbeat | 15 seconds |
| Worker heartbeat | 10 seconds |
| Stale worker threshold | 45 seconds |
| Global active tasks | 1 |

Two independent Uvicorn processes share one disposable local SQLite database. The first claims a task and is forcibly terminated; the second waits for lease expiry, reclaims the task and completes it. The test verifies retry attempt count and SQLite integrity.

## NAS rehearsal boundary

The QA host had no mapped network share. Local disposable backup/restore tests do not certify a physical NAS, SMB permissions, network interruption behavior, throughput or hardware reliability.

For production sign-off, run backup to the actual UNC share and restore into a separate disposable workspace on that share. Never place the live SQLite WAL database on the NAS.

## Commands

```powershell
python tools/backup_workspace.py --destination "\\NAS\YamanBackups"
python tools/restore_workspace.py --snapshot "<snapshot-folder>" --workspace ".\workspace-restore-test" --confirm-restore
```

Stop all YAMAN/Uvicorn processes before restoring into the production workspace.
