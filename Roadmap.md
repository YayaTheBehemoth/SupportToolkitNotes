# Roadmap

Working backlog, not commitments.

Implementation status is grounded in the SupportToolkit source repository and tests. Discovery and architectural findings are tracked in these notes.

## Added December 8, 2026

See [[Documentation Checkpoint - 2026-12-08]].

- [x] Documentation checkpoint for `v0.5.0` to `v0.6.2`.
- [x] Endpoint availability monitoring considered and rejected as a module (needs a resident deployment model). See [[Architecture and Decisions]].
- [ ] Add `v0.6.0`, `v0.6.1` and `v0.6.2` rows to the source README's release history (code-owner action).
- [ ] Delete the merged branches `feature/config-format-version` and `feature/usage-history` (owner's decision).

## Added November 26, 2026

See [[Development Journal - 2026-11-26]] and [[Architecture and Decisions]] (November 25).

- [x] Zammad replaces osTicket in the lab (osTicket's API cannot delete tickets); seeded with the lab's companies and a bulk-delete customer.
- [x] Zammad ticketing provider (branch `feature/zammad-provider`, lab-validated). Measure: 3 files outside the provider's folder.
- [x] Bulk delete follows the profile's `ticketing` system; each system declares its deletion rules; Zendesk unchanged.
- [x] Bulk delete on Zammad with a separate deletion token, exact-match search and ticket numbers (lab-validated).
- [x] Merge `feature/zammad-provider` into `main` (owner's decision). Merged November 27 (`f425af4`), released in `v0.6.0`.
- [x] The usage report follows the profile's `backup` and `commercial` settings, so the review and the usage report read the same backup data; Duplicati usage (storage per customer) and Dolibarr billing lines as lab sources. Production behaviour unchanged (lab-validated November 27). Supersedes the deferred Dolibarr usage item below. See [[Development Journal - 2026-11-27]].
- [x] Bulk delete: search by ticket number, and a link to each ticket in its system, for every ticketing system (validated in the lab and against production Zendesk).
- [x] Merge into `main` and release, so other operators get the bulk delete features (owner's decision). Released in `v0.6.0`.
- [ ] Decide how the lab stands in for the production backup system's usage reads (second system only, or also a stand-in that answers like it).
- [ ] Investigate the usage report's storage-conversion discrepancy seen during a demo (parked, separate from the lab).
- [ ] Zammad ticket text in the bulk-delete preview (one extra call per ticket; left out for now).
- [ ] Configure a Zammad connection (including `bulkDelete` and its deletion token) in the profile wizard; set in the configuration file or by `configure lab` for now.

## Added November 20, 2026

Direction and reasons: [[Strategy Checkpoint - 2026-11-20]].

- [x] Linux support: platform-chosen secret store, dev container, Ubuntu CI (branch `feature/linux-dev`).
- [x] Merge `feature/linux-dev` into `main` (owner's decision). Merged and released as `v0.5.0` on 2026-11-23.
- [x] osTicket ticketing provider behind a provider-neutral ticketing target (branch `feature/osticket-provider`, lab-validated). Measure: 29 files outside the provider's folder, no layering rules. See [[Development Journal - 2026-11-20]].
- [x] Providers can own their connection settings (`IProviderConnections`, `ProviderSettings`); osTicket moved out of Core. A further ticketing system now changes its provider folder plus one entry in each of two composition registries. Acronis, Zendesk and Business Central stay in Core by decision.
- [ ] Configure osTicket in the profile wizard (it is set in the configuration file for now).
- [ ] Document the `ticketing` profile setting in the source README.
- [x] Duplicati backup provider behind the Backup Aggregator's sources (branch `feature/duplicati-provider`, lab-validated). A third backup system now needs its provider folder, its module adapter and one entry in each of two composition registries. See [[Development Journal - 2026-11-20]].
- [ ] Configure a profile's `backup` and `ticketing` settings in the wizard (set in the configuration file for now).
- [x] Dolibarr commercial-entitlement provider behind the monitoring scope (branch `feature/dolibarr-provider`, lab-validated). A further commercial system now needs its provider folder and one entry in each of two composition registries. See [[Development Journal - 2026-11-20]].
- [ ] Dolibarr behind the usage report's billing source (deferred by decision; the usage report compares billing with Acronis storage).
- [ ] Provider-neutral wording in the monitoring-scope report ("Acronis tenants", "Entitled BC customers").
- [ ] Fleet + osquery compliance provider. **Deferred (decided November 20):** compliance exists only on the unfinished `feature/compliance-investigation` branch, built directly on Microsoft Graph interfaces with no provider-neutral seam. Fleet waits until that module is reworked to the shape of the other seams (selection, composition registry, provider-owned settings).
- [ ] Record `v0.4.1` in a documentation checkpoint (usage report, architecture refactor with `Composition/` and `Domain/`); these notes stop at `v0.4.0`. It should now cover `v0.5.0` as well. Partly done: [[Documentation Checkpoint - 2026-12-08]] covers `v0.5.0` to `v0.6.2`; `v0.4.1` is covered by its README release row only.
- [x] Refresh the "Current architecture" tree in [[Architecture and Decisions]], which still shows `v0.4.0`. Refreshed December 8 to `v0.6.2`.
- [ ] Stamp the version from the release tag into the exe, and show it in the web UI and `--help`. (After `v0.5.0`, an old exe was mistaken for a regression in the usage report, because the exe does not show its version.)
- [ ] A clear "LAB" marker in the console and web UI when the `lab` profile is active (proposed, not decided).
- [ ] Add the usage-report readability change to the `v0.5.0` row of the source README's Release history (missing from the release notes).

## Updated November 3, 2026 (`v0.4.0`)

- [x] Remove BackupHealth (`v0.4.0`).
- [x] Zendesk bulk deletion workflow, receipts and web page (`v0.4.0`). Sandbox-validated only.
- [ ] Organizational end-to-end validation of Zendesk bulk delete, starting with the supervised run on approved tickets (archived and recently closed).
- [ ] Record in Notes: the Zendesk audit-log entry for an API deletion, and the leftover-secret test result.
- [ ] Verify `--domain` search (`requester:*@domain`); replace it if Zendesk does not support it.
- [ ] Run the Backup Aggregator web page in production mode.
- [ ] Test the hidden-typing secret prompt of `configure import` interactively.
- [ ] Add `dev acronis-usage` and `dev usage-compare` to the `v0.4.0` README release row; reword the README project-status sentence about the operator interface.
- [ ] Remove leftover sandbox test organizations and people tagged `st_seed`.
- [ ] Refresh the CLI command catalogue (Claude project space) for `v0.4.0`.

## Added November 2, 2026

- [ ] Remove BackupHealth as a separate change: keep the Acronis resource-status provider and keep older configuration files loadable. See [[Modules/BackupHealth]].
- [ ] Zendesk bulk deletion: user checks before building (which user the existing OAuth client acts as and whether it can delete; whether agents may delete; audit-log entry for an API deletion in the trial; localhost redirect port; English wording of the 24-hour rule). See [[Modules/Zendesk Bulk Delete]].
- [ ] Zendesk bulk deletion: UI-independent workflow with fake-handler tests and a CLI path.
- [ ] Zendesk bulk deletion: WPF project for that module only, plus a second publish target in the release script.
- [ ] Zendesk bulk deletion: trial test, then one supervised production run on approved tickets that include both archived and recently closed tickets.
- [ ] Record a fresh `dotnet test` result for `v0.3.0`.
- [ ] Correct the source README introduction, which still says `Current release: v0.2.4` and lists BackupHealth as current (code-owner action).
- [ ] Review `feature/scope-visibility-wait-usage-probe` for merge, including the read-only allowlist addition.

## Priorities revised October 20, 2026

- [ ] Finish synthetic, multi-tenant, exception-first Compliance reporting with explicit collection failures.
- [ ] Seek authorized organizational Zendesk end-to-end validation; do not assume a personal test proves organizational behavior.
- [x] Confirm read-only BC subscription exposure and stable customer identity independently of feature development. (Released in `v0.3.0` with automatic name matching instead of a stable shared identifier; README states live read-only exercise.)
- [ ] Test synthetic Power Automate approval/rejection **as a proof of concept**; production deployment and scheduling are not prerequisites.
- [ ] Create a sanitized BackupAggregator process-engineering case study (before/after, technical decisions, measured evidence where available).
- [ ] Maintain one Obsidian/GitHub Notes source of truth; avoid manually duplicated Copilot documents.
- [x] Refresh the source README, example configuration and Notes to match `v0.2.4` and the feature branches (October 22). See [[Documentation Checkpoint - 2026-10-22]].
- [ ] Keep the CLI command catalogue (Claude project space) in step with command changes.
- [ ] ~~Record a fresh `dotnet test` result for `v0.2.4`~~ Superseded by the `v0.3.0` item above; the `251` figure belongs to `v0.2.3`.

**Deferred:** No universal deployment, hosting, operator UI or persistence architecture until concrete module needs and approved operating environments are understood. (November 2: one module-specific GUI decided, for Zendesk bulk deletion. This does not change the platform-level deferral.) Older items below are historical backlog entries and may be stale. See [[Strategy Checkpoint - 2026-10-20]].

## Earlier backlog

- [ ] Resolve authorized Graph/Intune access and tenant discovery.
- [ ] Validate one authorized tenant's compliance data and create synthetic fixtures.
- [ ] Investigate the historical Acronis 49-vs-44 count discrepancy.
- [ ] Verify a clean Windows ZIP release installation. (Release workflow already validates extraction and startup; a manual clean-machine check is still open.)
- [ ] Keep fixture schemas aligned with observed API behavior.
- [x] Update the SupportToolkit README and local.config.example.json for Zendesk destinations. (Done October 22, local edit; see [[Documentation Checkpoint - 2026-10-22]].)

## Ticketing

- [x] Keep ticketing a shared capability, not an operational module.
- [x] Add connection-scoped named Zendesk destinations.
- [x] Select exactly one Zendesk destination from each profile.
- [x] Reject missing or invalid group routing configuration.
- [x] Include instance/group identity in ticket idempotency.
- [x] Make existing-connection reuse explicit in the wizard.
- [x] Validate synthetic development-group routing in a personal trial.
- [ ] Add automated wizard interaction tests for connection reuse, destination selection and duplicate-instance warnings.
- [ ] Investigate durable duplicate-ticket prevention beyond the provider's idempotency window.
- [ ] Evaluate an additional safety confirmation for direct CLI ticket submission.
- [ ] Validate organizational Zendesk routing, triggers, automations and notifications before deployment.
- [ ] Document deployment permissions and operator handoff after organizational discovery.

## Compliance — discovery stage

- [ ] Tenant-grouped compliance exception normalization.
- [ ] Explicit unknown/incomplete reporting.
- [ ] Synthetic fixtures grounded in authorized discovery.
- [ ] Confirm minimum permissions and supported Graph/Intune access paths.

Compliance remains in discovery until operational and technical requirements are understood.

## Later candidates

- [ ] Clear fixture-mode onboarding documentation. (The README covers fixture mode; a walkthrough for non-developers is still open.)
- [ ] Stale endpoint monitoring following workflow discovery.
- [ ] Defender/Intune correlation, subject to access and operational validation.
- [ ] Incident-response assistance after procedure discovery.
- [ ] Reusable sanitized data-anonymization helpers when justified.

Related: [[Ticketing and Configuration]], [[Architecture and Decisions]], [[Compliance Monitor]].

## October 14 discovery milestones

### Compliance fixture development
- [x] Reported: exception-first device list using synthetic Graph responses.
- [x] Reported: setting-level evidence, collection diagnostics and readable investigation reports.
- [ ] Add missing-device scenarios.
- [ ] Add conflicting-evidence scenarios.
- [ ] Add incomplete-observation scenarios and assert explicit uncertainty.
- [ ] Independently establish authorized live Graph access and completeness.

### Backup monitoring entitlement — updated October 15
- [x] Reported: four production comparison runs for **unscoped** BackupAggregator inventory.
- [x] Identify commercial subscription evidence as the entitlement source; reject scheduled-report recipients as a proxy.
- [x] Inspect BC subscription header/line fields and verify one representative line-to-customer join.
- [x] Observe active and blocked subscription examples with blank end dates.
- [x] Implement a configurable monitoring-item evaluator and ordinary/exception synthetic fixtures.
- [x] Implement tenant selection using fictional resolved identities; keep scope uncertainty visible.
- [x] Add fixture-only scoped inventory execution with independent inventory/scope/overall completeness.
- [x] Reported: CLI demonstration of three selected tenant inventories and two unresolved cases, with zero external calls.
- [ ] Confirm final scoped-review automated test summary locally.
- [ ] Find an existing supported, authorized read-only API/service/export for the subscription records; the inspected table viewer did not offer export.
- [ ] Establish required authentication, permissions and explicit production access approval.
- [ ] Validate full entitlement semantics (status, dates, line duplication and contract transitions).
- [ ] Investigate stable external references/provisioning for BC-to-Acronis customer matching.
- [ ] Define operational policy for missing and conflicting monitoring scope.
- [ ] Integrate production BC acquisition and monitored-only execution **only after** identity and policy validation and explicit authorization.

**Branch (as of October 15):** `feature/business-central-monitoring-scope` remained unmerged at the time.

**Update November 2:** merged and released in `v0.3.0` (October 27). Production acquisition, conservative automatic name matching and the scoped review are now on `main`. Still open from the list above: full entitlement semantics across contract transitions, a stable external reference instead of name matching, and a source for which tenants are actually monitored. See [[Modules/BackupAggregator]].

Related: [[Development Journal - 2026-10-15]], [[Modules/BackupAggregator]].
