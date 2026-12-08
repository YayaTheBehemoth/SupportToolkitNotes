# Development Timeline

Retrospective chronology; dates approximate where no exact commit date was established.

| Period | Milestone |
|---|---|
| Late September 2026 | Compliance-monitoring concept; Lighthouse CSV limitations |
| Late September | Early Python automation ideas evolved into modular C#/.NET |
| Sep 30–Oct 6 | BackupHealth, Acronis API client, fixtures, provider/module separation |
| Oct 6–7 | BackupAggregator activity grouping, pagination, result-vs-state discovery |
| Oct 7–8 | Tenant accounting, classification and exception reporting |
| Oct 8–11 | CLI, configuration profiles, onboarding, portable EXE and Zendesk ticketing |
| Oct 10–12 | Graph/Lighthouse permission and availability roadblocks |
| Oct 11 | Endpoint monitoring and incident-response automation brainstorming |
| Oct 12 | Independent compliance aggregation idea and public Obsidian knowledge base |
| Oct 12–13 | Zendesk connection-scoped destinations, explicit group routing, resolver and provider tests |
| Oct 13 | Synthetic trial routing validation; wizard connection-reuse usability correction |
| Oct 13 | Zendesk destination routing merged into SupportToolkit main |
| Oct 15 | Business Central subscription discovery and unmerged, fixture-driven entitlement evaluation, selection and scoped backup inventory execution |

## Zendesk routing observations

One Zendesk connection can hold multiple named group destinations. Profiles select exactly one; the Zendesk provider sets group_id during ticket creation.

Local tests and a controlled synthetic trial submission established that the development queue receives correctly routed tickets.

A second synthetic ticket was observed in the operations group; the view alone does not establish how it was submitted.

A confusing wizard flow exposed the difference between a connection name and a destination name. Connection reuse is now an explicit, selectable path.

## Remaining limitations

Idempotency protection depends on the Zendesk retention window. Organizational Zendesk behavior has not been validated.

*Resolved October 22:* the README and `local.config.example.json` were updated for the routing configuration. See [[Documentation Checkpoint - 2026-10-22]].

## General theme

Production and trial observations repeatedly expose assumptions that local fixtures and initial implementations cannot prove.

Related: [[Ticketing and Configuration]], [[Development Journal - 2026-10-12]], [[Roadmap]].

## October 14, 2026

- Compliance: reported working fixture-driven exception list, setting-level evidence, collection diagnostics and investigation reports. Next: missing, conflicting and incomplete evidence scenarios; live authorization remains separate.
- BackupAggregator: reported fourth successful production comparison run. Monitoring entitlement emerged as a separate requirement from backup inventory.
- Scheduler configuration was investigated and rejected as an entitlement source; exploratory integration was not merged.
- Commercial subscription records identified as operational entitlement source; authorized read-only export and cross-system identity discovery planned. No production monitoring-scope integration implemented.

Related: [[Development Journal - 2026-10-14]].

## October 15, 2026

- Business Central UI discovery verified the subscription header/line relationship and a representative customer join. Active and blocked examples showed line presence and a blank end date are insufficient to establish entitlement.
- No supported API/export or cross-provider customer identity mechanism was confirmed.
- The unmerged monitoring-scope code branch now contains a fixture evaluator, a tenant selector and selected-tenant backup inventory execution.
- Local CLI output reported three selected healthy synthetic inventory reviews and two unresolved-scope cases; scope completeness correctly remained false.
- Existing production all-tenant inventory and ticketing remain unchanged. Next dependency: a read-only data-access and stable-reference discussion with BC development.

Related: [[Development Journal - 2026-10-15]].

## October 17–20, 2026 — Stabilization and release progression

- October 17: Core audits, provider hardening and configuration refactoring were integrated into `main` at `5705aa5`; **251 automated tests passing** was reported for this stabilized checkpoint.
- October 18–19: That baseline was released as Windows prerelease `v0.2.3`. Compliance and BC feature work remained on separate branches.
- October 19: `v0.2.4` was published with a focused Teams/SharePoint workload accounting correction and additional regression tests (`fc56e15`). GitHub comparison on October 20 confirms `v0.2.4` matches `main`.
- Organizational Zendesk integration and end-to-end production ticketing were still pending confirmation; Acronis production-data validation and personal Zendesk trial validation are separate evidence.

Related: [[Modules/BackupAggregator]], [[Strategy Checkpoint - 2026-10-20]].

## October 21–22, 2026

- October 21: `CLAUDE.md` added to `main` (`83a7bf1`) with engineering workflow and Git-ownership rules; Compliance and Business Central branches merged `main` to pick it up.
- October 21 (evening): Business Central branch commit `6513b79` added a read-only Business Central provider with delegated sign-in, a `dev bc-subscriptions --production` diagnostic and an opt-in `backup-aggregator scoped-review`. No validated production read is recorded.
- October 22: documentation refresh of the README, example configuration and these notes. See [[Documentation Checkpoint - 2026-10-22]].

## October 26 – November 2, 2026

- October 26: explicit Zendesk ticket submitter and requester required per connection (`65f158e` on `main`), merged into both feature branches.
- October 26–27: monitoring-scope branch gained multi-item entitlement, operator tenant exclusion, automatic name-based customer-to-tenant matching and a full scope report. An acknowledged-exceptions mechanism was added and removed again.
- October 27: **`v0.3.0` released** with Business Central monitoring scope on `main`.
- October 29–30: new branch `feature/scope-visibility-wait-usage-probe` (in-progress wait, stray-tenant check, Acronis usage probe, usage comparison). Unmerged.
- October 31 – November 2: Zendesk bulk ticket deletion scoped with the internal stakeholder; design decisions recorded in [[Development Journal - 2026-11-02]], nothing built. A GUI was decided for that module only (WPF), and BackupHealth was marked for retirement. See [[Documentation Checkpoint - 2026-11-02]].

## November 2–3, 2026

- November 2: bulk delete implemented with PKCE sign-in, selection and receipts, and BackupHealth removed (`53a0d24`); UI-agnostic ticket preparation, `BackupReviewSession` and `LayeringTests` (`9100fd3`); usage-probe branch merged.
- November 2–3: local web UI (`cded2a1` onward): launch-token security, Backup Aggregator and Zendesk bulk delete pages, Simple / Detailed view; unrecognised settings kept on save; `configure import` and zip launchers.
- November 3: **`v0.4.0` released**; all feature branches except compliance merged and deleted. The WPF plan from November 2 was replaced by the web UI. See [[Documentation Checkpoint - 2026-11-03]].
- November 19–20: Linux support on `feature/linux-dev` (platform-chosen secret store, dev container, Ubuntu CI). See [[Strategy Checkpoint - 2026-11-20]].
- November 20: osTicket ticketing provider on `feature/osticket-provider`, behind a provider-neutral ticketing target, discovered and verified in a Codespace lab. See [[Development Journal - 2026-11-20]].
- November 20: Duplicati (backup) and Dolibarr (commercial entitlement) providers; all three second-provider branches merged into `feature/linux-dev`; `lab/up.sh` and `configure lab`. Fleet + osquery deferred. See [[Development Journal - 2026-11-20]].
- November 23: `feature/linux-dev` merged into `main` (`820f5fa`); **`v0.5.0` released** (Windows x64 prerelease), including the usage-report readability change (comparison in the Acronis portal's GB). Day-to-day development moves to the local Windows machine; the Codespace is used for the lab only. The lab also runs on the local Windows machine in WSL, with start and stop scripts.
- November 25–26: on `feature/zammad-provider`, Zammad replaces osTicket in the lab; Zammad ticketing provider; bulk delete renamed and made to follow the profile's ticketing system, with each system declaring its deletion rules; bulk delete on Zammad with a separate deletion token. Decision: modules follow the profile's capability selection, with access kept apart per purpose. See [[Development Journal - 2026-11-26]].
- November 26–27: bulk delete gains ticket-number search and per-ticket links for every system (validated in the lab and against production Zendesk); the usage report follows the profile's backup and commercial systems, with Duplicati and Dolibarr as lab sources. See [[Development Journal - 2026-11-27]].
- November 27: `feature/zammad-provider` merged into `main` (`f425af4`); **`v0.6.0` released**, with Acronis storage shown as the portal shows it. **`v0.6.1` released** the same day, attaching an Intune Win32 package to each release.
- November 30 – December 1: usage history read from temporary Acronis usage reports, through a separate write transport limited to reports it created itself; on-demand lookups from the usage report page. A failed Intune removal is now reported as a failure. Understanding gate added to the source `CLAUDE.md`.
- December 3: settings file versioning and settings import from the web UI's Profile page; `feature/usage-history` merged (`73b35b0`); **`v0.6.2` released**. See [[Documentation Checkpoint - 2026-12-08]].
- December 8: endpoint availability monitoring considered and rejected as a module. See [[Architecture and Decisions]].

## Release dates

| Version | Date |
|---|---|
| `v0.1.0` | 2026-10-09 |
| `v0.2.0` | 2026-10-11 |
| `v0.2.1` | 2026-10-11 |
| `v0.2.2` | 2026-10-13 |
| `v0.2.3` | 2026-10-17 (tag date is that of commit `5705aa5`; release published October 18–19 per the October 20 checkpoint) |
| `v0.2.4` | 2026-10-19 |
| `v0.3.0` | 2026-10-27 |
| `v0.4.0` | 2026-11-03 |
| `v0.5.0` | 2026-11-23 |
| `v0.6.0` | 2026-11-27 |
| `v0.6.1` | 2026-11-27 |
| `v0.6.2` | 2026-12-03 |
