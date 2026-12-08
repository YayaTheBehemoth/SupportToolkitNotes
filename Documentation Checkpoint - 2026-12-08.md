# December 8, 2026 — Documentation checkpoint: v0.5.0 to v0.6.2

**Status:** Documentation refresh. No code-repository Git action is implied.

## Evidence used

| Source | Used for |
|---|---|
| `main` at `4241e7f` (December 7); tags `v0.5.0` (`68b9696`), `v0.6.0` (`a2ad145`), `v0.6.1` (`20dbe15`), `v0.6.2` (`73b35b0`) | What each release contains, from commit history and source |
| Source read of the Acronis usage-report transport, the settings format, settings import and the Intune scripts | The behavior described below |
| Earlier notes ([[Development Journal - 2026-11-26]], [[Development Journal - 2026-11-27]]) | Lab validation and measurements |

This is a source read, not a test run. No test counts are recorded here. The GitHub release notes were not read; the source README's release history stops at `v0.5.0`.

## What changed since the November 3 checkpoint

The provider-agnostic work (Linux support, osTicket, Duplicati, Dolibarr, Zammad, bulk delete following the profile) is recorded in [[Strategy Checkpoint - 2026-11-20]] and the November journals. This checkpoint records what was released after it.

| Version | Tagged commit date | Contents |
|---|---|---|
| `v0.5.0` | 2026-11-23 | Linux support and the per-capability system choice (osTicket, Duplicati, Dolibarr), `configure lab`. See [[Strategy Checkpoint - 2026-11-20]]. |
| `v0.6.0` | 2026-11-27 | Zammad provider merged (`f425af4`): ticketing and bulk delete. Bulk delete follows the profile's `ticketing` system, searches by ticket number and links each ticket. The usage report follows the profile's `backup` and `commercial` systems. Acronis storage is shown as the Acronis portal shows it (TB counted from 1,024 GB). |
| `v0.6.1` | 2026-11-27 | Each release also attaches an Intune Win32 package (`.intunewin`) and its settings sheet. |
| `v0.6.2` | 2026-12-03 | Usage history for one customer, on demand from the usage report page. A failed Intune removal is reported as a failure. The settings file is versioned. A settings file can be imported from the web UI's Profile page. |

After `v0.6.2`, `main` has one housekeeping commit (`4241e7f`, ignores settings backups and import temporary files).

## Usage history: a narrow, deliberate write to Acronis

Acronis offers daily usage history only through **usage reports**, which have to be created. So usage history is the first time SupportToolkit writes to Acronis, which was read-only until now.

How the write is bounded (source-confirmed):
- **A separate transport.** The existing read-only Acronis transport is unchanged. Usage reports have their own handler (`AcronisUsageReportHandler`), built in its own `*HttpPipeline.cs`, and it is the only Acronis transport that may write.
- **An allowlist of one job.** It allows the token request, creating a report that runs once, is saved and emails nobody, and reading or deleting **only reports this same handler saw being created**. Everything else is refused before it is sent, so a report made by a person cannot be read, changed or deleted through it. HTTPS is required.
- **Always cleaned up.** One class creates, waits for, reads and deletes each temporary report. Whatever happens after the create, cancellation included, deletion is attempted (three attempts, 90-second limit), then checked.
- **Leftovers are visible.** If the create's outcome is unclear, a delete fails, or the report is not confirmed gone afterwards, the outcome says something may remain in Acronis. It is never reported as clean.
- **Unknown stays unknown.** A day that a tenant lacks or reports twice is unknown for that day; negative usage is unknown; no usage recorded is reported as such, not as zero.

This follows the pattern of the ticketing and deletion gates: an explicit operator action, a transport that can do only that one thing, and an outcome that admits uncertainty.

## Settings file versioning

- The file carries `formatVersion`. A file without it is format 1, which covers every file written before the version existed.
- Changes stay additive where possible: a new setting needs no new format, because older builds keep settings they don't recognise.
- Only a change an older build would misread (a rename or restructure) raises the format, together with an upgrade step from the previous one. Older files are upgraded **in memory**; reading never writes. The next save writes the current format and keeps a copy of the older file first.
- A file newer than the build is refused rather than misread. An unusable `formatVersion` is an error that does not print the value.
- No upgrades exist yet; the current format is 1.

## Settings import from the web UI

- The Profile page imports a settings file with the same importer as `configure import`, then lists what the new settings still need on this computer. Secrets are named, never read out, and still have to be entered in the console.
- Because a browser never reveals where a chosen file was, the page looks for copies with the same name and exactly the same content in the usual folders, and offers to delete them. Protected folders (the settings folder, the application folder) and links never count, and every rule is checked again at deletion, so a file that changed in between is kept.

## Intune packaging

- The release workflow builds `SupportToolkit-<version>.intunewin` and a settings sheet beside the zip.
- It installs per user, with no admin rights: the app in `%LOCALAPPDATA%\Programs\SupportToolkit`, a Start menu shortcut, and detection through `HKCU\Software\SupportToolkit` value `Version`.
- Settings, receipts and stored credentials live elsewhere and are not touched by install or removal. Exit code 1618 means SupportToolkit is running and Intune retries later.
- The work deployment that uses this package is operator-reported and is not documented here.

## Decisions since November 20

- **Understanding gate (December 1).** Before any commit, push, tag, release or deployment, the owner explains the change and answers scenario questions. A merge or release of already-explained changes needs a teach-back only for what is new (December 3). Recorded in the source `CLAUDE.md`.
- **Endpoint availability monitoring rejected as a module (December 8).** See [[Architecture and Decisions]].

## Still open

- The source README's release history has no rows for `v0.6.0` to `v0.6.2` (code-owner action).
- The release version is not stamped into the executable; only the Intune package carries a `version.txt`.
- Branches `feature/config-format-version` and `feature/usage-history` are merged into `main` and can be deleted (owner's decision). `feature/compliance-investigation` stays open.
- Configure a profile's `backup`, `ticketing` and Zammad settings in the wizard (configuration file or `configure lab` only today).
- The leaks listed in [[Strategy Checkpoint - 2026-11-20]] (Acronis-shaped resource categories, Business Central vocabulary in monitoring scope) were not re-checked for this checkpoint.

Related: [[Home]], [[Architecture and Decisions]], [[Roadmap]], [[Development Timeline]], [[Documentation Checkpoint - 2026-11-03]].
