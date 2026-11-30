# Cross-plugin contracts

_Enumerated 2026-05-20; refreshed for the 9-plugin consolidation on 2026-09-15. Update whenever a plugin starts reading from or writing to a file owned by a different plugin._

These are the **implicit file-format dependencies** between Nucleus plugins. Each row is a contract: one plugin owns the writer, another plugin reads. Changing either side without updating the other breaks the contract silently.

Use this doc as a checklist before merging plugin changes that touch any path listed below.

---

## Container rules

- Research finds.
- Comms writes.
- Growth decides who.
- Clients owns the account after signature.
- Ops routes and monitors, owns no domain.
- Cortex remembers.
- Today's Brief is every "what's going on" surface at any cadence.
- Admin is money and paperwork.
- Alignment is internal coherence.

## Where things live

| Plugin | Owns | Explicitly does not own |
|---|---|---|
| cortex | Identity/voice data files (`memory/me/`), shared memory nodes, decay/rehearsal, indexing, `/listen` + `/morning` ingest pipeline, memory-as-git | Drafting, sending, deciding who to contact, any plugin's user-facing config schema |
| ops | `chief-of-staff` agent (`/cos`), `/status`, `/diagnose`, schedule library (`/register-schedules`), cross-plugin health checks | Any domain workflow (pipeline, drafting, client work, money) — it routes and monitors only |
| briefing | `/brief`, `/review`, `/timeline`, `/dashboard`, and every "what's going on" surface regardless of cadence (daily/weekly/ad hoc) | Deciding what to do about what it surfaces; it renders and annotates, downstream plugins act |
| growth | `pipeline-analyst`/`pipeline-forecast` agents, relationship ranking and outreach targeting decisions (`relationships-director`), signal/referral pipeline | Drafting outreach copy (that's comms), owning the client relationship post-signature (that's clients) |
| clients | The account after signature — engagement lifecycle, client-status drafts, deliverable QA | New-business decisioning (growth), invoicing/billing (admin) |
| comms | Voice capture (`setup-voice`), all drafting (`post-assembler` agent, `/post`, `/style*`) | Deciding who to contact or what to research; it writes, it doesn't decide or find |
| admin | Money and paperwork — time tracking, invoice generation | Any non-financial client or relationship workflow |
| research | Finding and ranking — `news-curator` agent, `/roundup` staging to `staged/roundup/` | Drafting the final post (comms owns `/post` via `post-assembler`) |
| alignment | Internal cross-team coherence — Slack scanning via `alignment-scanner` | External-facing communication or client/relationship decisions |

---

## Foundation files

### Config-root and cloud lifecycle

Cortex owns resolution and synchronization through `references/core-contract.md`
§1 and §11B, `scripts/lib/config_root.py`, and `scripts/cortex_cli.py`. All eight
companion plugins consume this contract through their generated
`references/openai-portability.md`; the shared generator lives in Nucleus.

Readers must preserve explicit and pointer precedence, recognize a materialized
`~/cortex-root`, and check reachability before using state. Cortex 4.30.0 adds the
read-only `root-status` command. An unavailable root must not become an empty-memory
success or an implicit replacement root. Filesystem cloud hosts use the designated
org/private repos and Cortex bootstrap/sync; MCP-only hosts need exposed operations
or verified host-side orchestration. Every scheduled job verifies its own binding.

These adapter changes are published in the companion patch versions pinned by
`2026.10.30-rc.6`. Existing sessions and installed caches must load those versions
before claiming the new instructions are active.

`<config-root>/memory/me/identity.md`
- **Writer:** cortex `/setup-identity`
- **Readers:** every plugin (skipped in their setup if exists)
- **Format:** markdown with stable `Actor ID` plus person, company, primary tools, and communication-default sections
- **Version:** stable since cortex v4.0
- **Breaking change protocol:** if `identity.md` schema changes, every reader plugin needs a coordinated update. Treat as a Nucleus-wide major version bump.

`<config-root>/memory/me/voice.md`
- **Writer:** comms `/setup-voice` and comms `/style-learn`
- **Readers:** growth, comms (`post-assembler`), clients `/client-status`, comms `/style`
- **Format:** markdown with `## Tone`, `## Vocabulary`, `## Banned phrases`, `## Style rules` sections
- **Version:** stable since cortex v4.0
- **Note:** the file itself is cortex-owned data (lives under cortex's `memory/me/` scope), but the capture/interview command moved to comms's `/setup-voice` in the Phase 2 capability moves (2026-09-15). `/style-learn` two-stage triage still adds entries; format remains compatible with cortex readers.

---

## Memory files

`<config-root>/memory/index.md`
- **Writer:** cortex `indexer` skill (auto-maintained; zero-LLM)
- **Readers:** cortex `memory-librarian` agent, Obsidian users browsing the vault, any non-cortex agent that wants a catalog entry point
- **Format:** see `cortex/references/memory-index.md`
- **Version:** added in cortex v4.5.0
- **Refresh triggers:** `/end-day` Step 5.5, `/cleanup` Step 4.5, explicit `/reindex`, `/listen`/morning post-merge

`<config-root>/memory/hot.md`
- **Writer:** cortex hot-cache regeneration (zero-LLM file walk)
- **Readers:** cortex `/recall` Step 0 auto-fire
- **Format:** see `cortex/references/hot-cache.md`
- **Version:** added in cortex v4.7.0
- **Refresh triggers:** `/listen`, `/morning` post-merge, `/end-day` Step 5.6
- **Configurable:** `cortex.user-context.md` `hot_cache.enabled: false` disables

`<config-root>/memory/log.md`
- **Writer:** cortex `log-writer` skill (centralized v4.7.2+)
- **Readers:** humans (via `grep`), Obsidian, `/diagnose` for activity audit
- **Format:** see `cortex/references/log-chronicle.md`
- **Version:** centralized in cortex v4.7.2; format stable
- **Append rule:** never modify prior entries; entries are `## [YYYY-MM-DD HH:MM] <op> | <summary>`

`<config-root>/memory/triage-log.md`
- **Writer:** cortex `/remember` Step 0 cheap-tier triage (v4.2+)
- **Readers:** `/remember` (dedup against recent triage decisions), `/sweep` (when shipped, for dedup)
- **Format:** see `cortex/CLAUDE.md` triage-log section
- **Version:** stable since cortex v4.2

`<config-root>/memory/DASHBOARD.md`
- **Writer:** cortex `/remember` Step 3 (active node summaries)
- **Readers:** cortex `/recall` auto-fire, `memory-librarian`
- **Format:** see `cortex/commands/remember.md` Dashboard File Format
- **Version:** stable since cortex v4.0

`<config-root>/memory/.decay-config.md`
- **Writer:** cortex (auto-created on first v4.4+ run); user-editable
- **Readers:** `indexer`, `memory-librarian`, `/recall` decay flagging, `/cleanup`, `/rehearse`
- **Format:** YAML thresholds + per-type modifiers
- **Version:** added cortex v4.4.0

---

`<config-root>/memory/decision/<YYYY-MM-DD>-<slug>.md` (cortex 4.38.0+)
- **Writer:** `cortex_cli.py record-decision` only, called by cortex `/remember` and `/morning`. Never hand-written; `/listen` proposes but does not write.
- **Format:** frontmatter `type: decision`, `decided`, `decided_by` (Actor ID; required, never `unresolved`), `status` (`active` | `superseded`), optional `supersedes` / `superseded_by`, `affects`, `recorded_by`; sections Decision, Inputs, Why, Affects, Revisit when.
- **Invariants:** a record is never deleted and never edited to change what was decided; a changed decision is a new record with `supersedes`, and the old one is marked `superseded` with its text intact; only the newest record in a chain can be superseded.
- **Pointers:** each affected node carries one line, `DECISION [confirmed:<date>] <title> → [[decision/<id>]] [by:<actor>]`. Readers of inline `DECISION` entries keep working; entries written before 4.38.0 are not migrated.
- **Index:** listed under "Decisions" in `memory/index.md`.

## Staged-state files (post-v4.8.1 reorg paths)

`<config-root>/memory/staged/commit-drafts/<date>.md`
- **Writer:** cortex `/listen` Step 4
- **Reader:** cortex `/morning`
- **Format:** structured proposals with type / target node / confidence / source
- **Pre-v4.8.1 path:** `<config-root>/memory/.commit-drafts/<date>.md` (auto-migrated on next load)
- **Verification fields (cortex 4.33.0+):** `/listen` Step 4.5 runs `cortex_cli.py record-verification`, which adds five bullets under each proposal (`Citation check`, `Verification`, `Verifier confidence`, `Evidence`, `Verification reasons`) and a `## Verification` count section above `## Proposals`. Readers must treat a draft without them as `not run`. The fields are evidence for review; they are never copied into a node on accept, and no reader may merge or drop a proposal because of them.
- **Review grouping (cortex 4.35.0+):** `cortex_cli.py triage-draft --config-root <root> --draft <date>` (read-only) sorts open proposals into `brief` (from yesterday's brief), `batch` (`Verification: pass` and `Conflicts: none`), and `review` (everything else, including every proposal in an unchecked draft). `/morning` walks `review` one at a time and shows `batch` once as a list for a single accept (medium risk). A user whose policy has no medium tier gets no batch. A conflict found at write time removes that proposal from the batch.

`<config-root>/memory/staged/verifier-outcomes.md`
- **Writer:** cortex `/morning` Step 2.9, via `cortex_cli.py append-line` (4.35.0+)
- **Format:** one line per review: date, draft date, and counts by recorded verification and user decision (`pass:accepted`, `pass:edited`, `pass:rejected`, `fail:rejected`, `fail:accepted`, `unverifiable:*`, `notrun`, `deferred`). Counts only; no proposal text or names.
- **Purpose:** the evidence for any later decision about unattended merges. `pass:edited` + `pass:rejected` over all `pass` is the overturn rate.

`<config-root>/memory/staged/research-drafts/<date>-research-gaps.md`
- **Writer:** cortex `gap-researcher` agent (invoked by `/research-gaps`)
- **Reader:** cortex `/merge-research-draft`
- **Format:** see `cortex/agents/gap-researcher.md` output section
- **Pre-v4.8.1 path:** `<config-root>/memory/.research-drafts/<date>-research-gaps.md`

`<config-root>/memory/staged/heartbeat-drafts/<today>.md` (withdrawn 2026-11-16)
- Proposed for a `/sweep` heartbeat that was never built. Nothing writes or reads this path. The proposal was replaced by the daily nudges check; see "Nudges" below.

`<config-root>/memory/staged/queues/reindex`
- **Writer:** cortex `/remember` Step 3.5 (deferred refresh marker)
- **Reader:** cortex `indexer` skill (consumes on next run, deletes marker)
- **Format:** appendable, one line per touched node; ignored if > 200 lines (just full regenerate)
- **Pre-v4.8.1 path:** `<config-root>/memory/.reindex-queue`

`<config-root>/memory/staged/queues/rehearse.md`
- **Writer:** cortex `/cleanup` section I (deferred entries)
- **Reader:** cortex `/rehearse` (priority queue)
- **Pre-v4.8.1 path:** `<config-root>/memory/.rehearse-queue.md`

`<config-root>/memory/staged/skip-logs/rehearse.md`
- **Writer:** cortex `/rehearse` (skip + suppress 30 days)
- **Reader:** cortex `/rehearse` (next-batch selection respects skip-log)
- **Pre-v4.8.1 path:** `<config-root>/memory/.rehearse-skip-log.md`

`<config-root>/memory/staged/skip-logs/research.md`
- **Writer:** cortex `/research-gaps` and `/merge-research-draft` (rejected gaps)
- **Reader:** cortex `/research-gaps` (suppress repeats for 90 days)
- **Pre-v4.8.1 path:** `<config-root>/memory/.research-skip-log.md`

`<config-root>/memory/staged/skip-logs/morning-reject.md`
- **Writer:** cortex `/morning` (rejected proposals)
- **Reader:** future `/listen` runs (suppress proposing the same thing)
- **Pre-v4.8.1 path:** `<config-root>/memory/.morning-reject-log.md`

`<config-root>/staged/roundup/<date>.md`
- **Writer:** research `/roundup` (stages picked candidates; never drafts)
- **Reader:** comms `/post` (drafts the roundup post in the user's voice via `post-assembler`); `/roundup --draft` chains straight into `/post` when comms is installed
- **Format:** summaries + source links + themes; see `research/commands/roundup.md`
- **Contract:** research finds and stages, comms writes; `/roundup` completes normally with a "drafting unavailable" note if comms isn't installed

---

## Per-plugin user-context files

`<config-root>/plugins/archive/`
- **Writer:** cortex `/migrate-plugin-configs` (4.31.0) and manual moves; append-only in practice
- **Readers:** none at runtime. No command may depend on a file here.
- **Naming:** `<original-name-without-.md>.<YYYY-MM-DD>.md`; backups as `<base>.<YYYY-MM-DD>.bak.md`
- **Rule:** a retired config file is archived only after its replacement exists. `plan-tomorrow.user-context.md` is still read by briefing and is not legacy.

`<config-root>/plugins/cortex.user-context.md`
- **Writer:** cortex `/setup-sources` (sources section), `/setup-obsidian` (obsidian section); user-editable
- **Readers:** all cortex commands consulting autonomy, hot-cache config, decay config, sources, listen settings, sweep settings (future), memory_as_git settings (future)
- **Sections (as of cortex v4.8.0):** `autonomy:`, `hot_cache:`, `note_sources:`, `listen:`, `decay:`. Future: `sweep:`, `memory_as_git:`
- **Version:** stable schema; sections add over time

`<config-root>/plugins/briefing.user-context.md`
- **Writer:** briefing `/setup-brief`
- **Readers:** briefing `/brief`, `/process-brief`, `/plan-tomorrow`
- **Format:** section toggles, sort defaults, placeholder hints

`<config-root>/plugins/clients.user-context.md`
- **Writer:** clients `/setup-projects`; user-editable
- **Readers:** clients project workflows, clients `/client-status`, admin invoice/project resolution
- **Format:** engagement catalog, client/project aliases, commercial defaults, and connector mapping
- **Version 0.8.0:** `## Access zones` and `## Naming conventions` are required for project setup. `/setup-projects` adds them with user-confirmed zone assignments while preserving existing settings. `## Notification recipients` holds separate finance and delivery-team lists; missing lists may be captured during setup.
- **Access contract:** executed contracts and commercial terms stay in the finance zone. Scope Briefs, calendar descriptions, and shared Cortex client/person nodes contain project-safe fields only and pass the pricing-leak check. Missing finance access produces a handoff, not a project-zone copy of the contract. The Cortex client node owns the phased plan and immediate next step; host-specific project prompts are no longer outputs.
- **Migration:** may import once from `project-setup.user-context.md`; runtime must not depend on the retired plugin path

`<config-root>/plugins/clients-status.user-context.md`
- **Writer:** clients `/setup-status`; user-editable
- **Readers:** clients `/client-status`
- **Format:** reporting cadence, audiences, sections, delivery channels, and approval defaults
- **Migration:** may import once from `client-status.user-context.md`; runtime must not depend on the retired plugin path

`<config-root>/plugins/clients.sow-template.md`
- **Writer:** clients `/setup-projects` SOW sample flow; user-confirmed before write
- **Readers:** clients `/sow`, clients `/review-deliverable`, ops `/status`, ops `/diagnose`
- **Format:** `## Format spec` fenced JSON, ordered `## Section skeleton`, verbatim approved `## Boilerplate clauses`, and `## Defaults from sample`
- **Version:** complete schema introduced in clients v0.7.1. A v0.7.0 file without `## Boilerplate clauses` is incomplete and must be enriched from its approved source sample.
- **Privacy:** persist normalized reusable boilerplate only. Raw samples and engagement-specific section bodies remain temporary and must not be stored in the plugin/config directory.

`<config-root>/plugins/admin.user-context.md`
- **Writer:** admin `/setup-time`; user-editable
- **Readers:** admin `/track-time`, `/invoices`, `/seed-register`, `/setup-notice`; clients `/project-setup` Step 6.4/6.5 (billing register + accountant recipients, when configured)
- **Format:** per-client billing config (`## Clients and billing`), categories, calendar tagging, block rules, invoice preferences, time-log location, and (as of admin v0.5.0) `## Billing register` (backend, location, accounting connector, contract location; as of admin v0.7.0 also the Google Sheets spreadsheet ID, the user's `### Workbook layout` map, unit-count sources, and a retired previous backend) and `## Billing packet / accountant handoff` (accountant recipients, packet format, prep/send days, legacy-invoice-documents toggle)
- **Version 0.5.0:** billing register and accountant-handoff sections added; additive, no breaking change to the existing per-client block

`<config-root>/plugins/admin-register/` (or a Google Sheets workbook, per `## Billing register`; Airtable as a register backend is deprecated as of admin v0.7.0)
- **Writer:** admin `/seed-register` (build or refresh from accounting connector + contracts), admin `/setup-notice` and clients `/project-setup` Step 6.4 (per-engagement records; a required step as of clients v0.10.0), admin `/invoices` (month tab + packet rows; `--reconcile` fills invoice data), user edits
- **Readers:** admin `/invoices` (billing packet generation and validation)
- **Schema:** local files — admin `references/register-schema.md` (Customers, Projects, Line Items, Billing Packets log; one CSV per entity; Cost Assignments deprecated). Google Sheets workbook — no fixed schema: the user chooses tabs, columns, row types and packet format, and admin `/setup-time` stores them as a layout map in `admin.user-context.md`; admin `references/register-google-sheets.md` defines the roles and write rules, and `references/templates/register-workbook-starter.md` is an optional starter. The workbook is edited in place and never recreated; project and contract-line keys must match exactly.
- **Critical contract:** `accounting_name` fields on Customers/Projects and `accounting_product_service` on Line Items must match the accounting system exactly — admin `/invoices` validates against these before drafting a packet. Unclear fields are written as the literal string `NEEDS CONFIRMATION`, never guessed, and block only the affected line at draft time.
- **Shared logic:** `admin` `references/setup-notice-generation.md` is invoked directly by clients `/project-setup` (cross-plugin reference to admin's reference doc, same pattern as clients already using admin's `/setup-time` as a companion-plugin step) — if admin's register-record shape changes, this doc is the single source both plugins must stay in sync with.

`<config-root>/plugins/<plugin>.user-context.md`
- Same pattern for every plugin's setup output.

---

## Autonomy policy and risk tiers (policy 2.0.0, cortex 4.34.0+)

- **Default text:** cortex `references/autonomy-policy.md`, between the `policy:start` and `policy:end` markers. Five sections: `## Always`, `## Low risk: runs without asking`, `## Medium risk: one review for the batch`, `## High risk: approval for each item`, `## Never`.
- **User copy:** the Autonomy policy section of `<config-root>/memory/CLAUDE.md`. The user copy governs; its normalized SHA-256 controls re-acknowledgment.
- **Acknowledgment:** `<config-root>/memory/me/autonomy-acknowledgment.json`, `policy_version` `2.0.0`, or `1.0.0-kept` for a user who chose to keep the 1.0.0 shape (`Always` / `Ask first` / `Never`).
- **Tier of an action:** the highest tier of anything it does; `high` when unsure. Low runs without asking. Medium is shown once as a batch with evidence and written only after the user accepts. High is previewed and approved immediately before each item. Sends, SOWs, proposals, invoices, billing packets, CRM changes, schedule changes, deletions, and metered spend are high.
- **1.0.0-shape policy:** has no medium tier. Every `Ask first` item, and anything that would be medium, is handled as high.
- **Unattended runs:** low-risk work only; everything else is staged. Durable memory is never written unattended. The medium tier does not change this.
- **Route plans:** ops `/cos` `route_plan.risk_tier` is `low | medium | high | never` (ops 0.16.0; was `always | ask_first | never`). The value is the planner's estimate; the higher tier applies if the workflow does more.
- **Parallel plans (ops 0.19.0):** `route_plan.mode` is `single` (default) or `parallel`. A parallel plan has 2 to 4 `workers`, each `{id, target, brief, output, required_context, risk_tier: low}`, and an `assemble` sentence. Workers only read and draft; each gets its brief and named context, never the conversation. `then` (either mode) lists steps that write, send, or change a record as `{action, target | null, risk_tier, why}`; a send is always a separate `high` step. In either mode the top-level `risk_tier` is the highest tier anywhere in the plan: main target, workers, and `then` (ops 0.20.0). The parent keeps each fact with its source, shows worker disagreements, and reports a failed worker as a missing part.
- **Confirmation modes** (`auto` / `suggest` / `confirm` / `manual`) belong to commands and never lower a tier.
- **Routing is by subject (ops 0.20.0):** `/cos` routes by what a request is about. A plugin named in the request is a hint; a job title or persona carries no routing weight, and when it conflicts with the subject the subject wins. `route_plan.target.role` names a read-only agent to use, or is `null`; it is not a staff role.

## `/listen` run lifecycle (cortex 4.40.0+)

- `cortex_cli.py listen-start --config-root <root>` probes that the root is readable and writable, ensures `<root>/.gitignore` protects `archive/` and `memory/staged/`, writes `memory/staged/queues/listen-in-progress` as `<started>|<expected-completion>|<token>`, and writes `memory/.lock` as `listen|<started>|<token>`. Exit codes: 0 `ok` (returns `token`), 3 `unreachable`, 4 `already-running`, 5 `busy`.
- `cortex_cli.py listen-finish --config-root <root> --token <token>` removes the marker and lock only if their last field is that token.
- A run that did not get `ok` created nothing and must not call `listen-finish`.
- Readers of the marker (cortex `/morning` via `memory-diff`) use only the first two fields.
- The brief-mining procedure is cortex `references/listen-brief-mining.md`; `/listen` reads it in full at Step 1.5 and records `brief_mining_skipped` with a `partial` receipt if it cannot.

## Read-only helper scripts used by `/morning` (cortex)

`cortex_cli.py memory-diff` (4.39.0), `triage-draft` (4.35.0), `open-nudges` (4.37.0), and `check-citations` (4.32.0) only read, and report names, counts and statuses, never content. `/morning` acts on their output rather than re-deriving it. On a host that cannot run them, the command does the same reading by hand and says so; only the config-root guard stops a run. Display layouts for `/morning` live in cortex `references/morning-formats.md`.

## Agent run log (ops 0.21.0+)

`<config-root>/plugins/ops/agent-runs/<YYYY-MM>.jsonl`
- **Writer:** ops `hooks/log_agent_run.py`, run by the plugin's `SubagentStart` and `SubagentStop` hooks. Automatic, background, silent, always exits 0. Writes nothing when the config root is unresolved or unreachable and never creates one.
- **Format:** schema `2.0.0`, one JSON object per line: `ts` (UTC), `event` (`start` | `stop`), `agent` (`plugin:agent`), `agent_id` (pairs a start with its stop), `session_id`, `actor_id` (from `memory/me/identity.md`, else `unresolved`), `source: hook`.
- **Never contains:** prompts, replies, file paths, names, or any content.
- **Readers:** ops `/agent-metrics` and `/status`, briefing `/dashboard`.
- **Sync:** under `plugins/`, so it syncs through the private repository only.

`<config-root>/plugins/ops/agent-runs/notes.jsonl`
- **Writer:** ops `/log-agent-run`. Judgment entries: `timestamp`, `actor_id`, `agent`, `parent_skill`, `confidence`, `user_action`, optional `notes`.
- **Retired:** `~/.brightway-state/agent-log.jsonl`. Nothing writes it; `/agent-metrics` reads it if present.

## Nudges (Phase 2; growth 0.7.0+)

Spec: `docs/proposals/sweep-heartbeat.md`. Formats are fixed here before the code is written.

`<config-root>/plugins/growth/triggers.md`
- **Owner:** user. **Starter:** growth `references/triggers.template.md`.
- **Format:** a Markdown table, one row per trigger: `Trigger` (`stale-deal` | `no-reply` | `owed-follow-up`), `On` (`yes` | `no`), `Threshold` (a number), `Unit` (`days` | `business-days`), `Notes`. A missing file or row means the default: `stale-deal` 15 days, `no-reply` 5 business days, `owed-follow-up` 7 days (undated; a dated item fires the day after its date).

`<config-root>/memory/staged/nudges/<date>.md`
- **Writer:** growth `/nudges`, through `cortex_cli.py`. **Reader:** cortex `/morning`.
- **Format:** one `### Nudge <n>` block per item with `Trigger`, `Key`, `Subject` (deal, thread, or commitment), `Quiet since` (date), `Days quiet`, `Source` (CRM record ID, thread ID, or memory path), and `Draft` (the prepared message, or `none`). Private: syncs through the private repository only.

`<config-root>/memory/staged/nudges/ledger.jsonl`
- **Writer:** growth `/nudges` (flags) and cortex `/morning` Step 2.95 (acted, snooze, dismiss), append-only through `cortex_cli.py append-line`.
- **Format:** one JSON object per line: `ts`, `key` (`<trigger>:<id>`), `event` (`flagged` | `acted` | `snoozed` | `dismissed`), `as_of` (the last-activity date the flag was based on; `flagged` only), `until` (snooze only), `by` (actor ID).
- **Rule:** a key is flagged again only when its last-activity date is later than the `as_of` of its last `flagged` line, or the trigger's threshold has passed again since that line. A `dismissed` key is never flagged. A `snoozed` key is not flagged before `until`. `acted` (cortex 4.37.0) means the user used the draft; it closes the item in `/morning` but does not suppress a later flag, because acting on it creates new activity and the item is only flagged again if that goes quiet too.
- **Open items:** cortex `cortex_cli.py open-nudges` (read-only) lists items in the day files with no `acted`, `snoozed`, or `dismissed` line for their key dated on or after that file. `/morning` Step 2.95 walks them and moves a fully handled day file to `staged/nudges/archive/<date>.md`.

## Daily flow contracts

`<config-root>/briefs/<date>.md`
- **Writers:** briefing `/brief` (creates), cortex `/listen` Step 1.5g and `/morning` Step 4.6 (append or replace `## Reflection`), optional cortex `/end-day` Step 4 (same reflection shape), briefing `/process-brief` (appends `### Processed annotations`)
- **Readers:** briefing next morning's `/brief` Yesterday's Reflection card; cortex `/listen` Step 1.5 maps stable item ids back to titles/nodes and runs the unmarked-item inference pass
- **Format:** see briefing `commands/brief.md` markdown twin template
- **Critical contract:** the `## Reflection` section format MUST match among cortex `/listen` Step 1.5g, `/morning` Step 4.6, optional `/end-day` Step 4, and briefing `/brief`. If any writer changes the section header or bullet shape, briefing breaks silently.

`<config-root>/briefs/` directory (folder-level contract)
- **Daily-notes integration:** cortex `/setup-obsidian` writes `.obsidian/daily-notes.json` pointing at this folder. Obsidian's daily-notes plugin reads it. Contract: `briefs/<YYYY-MM-DD>.md` filename format must hold.

---

## Archive + raw substrate

`<config-root>/archive/<date>/`
- **Writer:** cortex `/listen`
- **Readers:** cortex mining agents (read-only against own archive), `/listen --remine`
- **Format:** see `cortex/references/archive-layout.md`
- **Immutability rule:** archives are append-only after creation; `/listen` refuses to overwrite an existing date unless `--rewrite`.
- **Business sources (cortex 4.45.0+):** optional `crm.md`, `finance.md` and `airtable.md` hold metadata for records changed that day (names, IDs, dates, statuses, amounts; no note or comment text). `/listen` is read-only against those systems. CRM is on when connected; finance and Airtable need `listen.business_sources` in `cortex.user-context.md`. Amounts in `finance.md` never appear in a memory proposal. Formats: `cortex/references/listen-business-sources.md`.
- **Privacy:** the most sensitive directory in `<config-root>/`. Always excluded from git via the v4.7.2 gitignore template.

---

## Schedule library

`<config-root>/plugins/ops/schedules.md`
- **Writer:** user or ops `/register-schedules` when copying the immutable starter
- **Reader:** ops `/register-schedules`; host schedulers receive translated definitions
- **Format:** see `ops/references/schedules.template.md`
- **`Runs on` column (ops 0.15.0, 2026-11-16):** each row is `cloud` or `local-device`. A row without the column is `local-device`. `cloud` is valid only for a workflow that documents a cloud contract (bootstrap the two sync repositories, run, publish); cortex `/listen` does as of 4.29.
- **Created by:** the user, ops `/register-schedules`, or cortex `/migrate-plugin-configs` (4.31.0), which carries a pre-reorg `plugins/ops.schedules.md` here or copies the starter. None of them overwrites an existing file.
- **Schedule entries reference commands from multiple plugins** — implicit contract that those commands exist.

`<config-root>/plugins/ops/schedule-registrations/<host-id>.json`
- **Writer:** ops `/register-schedules`, atomically after a confirmed scheduler mutation that passes binding verification for the row's `runs_on` mode
- **Reader:** ops `/register-schedules` reconciliation on that host
- **Format:** schema `1.1.0` (ops 0.15.0); scheduler ID + definition fingerprint (includes `requires_local_device` + `folders`) + `runs_on` (`cloud` | `local-device`) + `requires_local_device`/`folders` themselves + `binding` (`verified` | `unverified-until-first-receipt`) + registration/verification timestamps. Readers treat a `1.0.0` record, which has neither new field, as `runs_on: local-device`, `binding: verified`; the writer upgrades a record when it next updates it. A `local-device` row's fingerprint is unchanged from `1.0.0`.
- **Unverified cloud rows (ops 0.18.0):** a record with `binding: unverified-until-first-receipt` has `last_verified_at: null` until a succeeded receipt upgrades it. `--verify` also checks a library row that has a live task but no record, and writes the record if the task now passes.
- **Library rows (starter):** `nightly-listen` (required, cloud), `daily-nudges` (optional, cloud, growth `/nudges`, weekdays 06:30; ops 0.18.0), `weekly-end-week` and `weekly-roundup` (optional, local-device).
- **Host boundary:** never sync an ID as if it were portable; live scheduler state wins over the cache
- **Reachability invariant (2026-09-18, amended 2026-11-16):** every schedule reads/writes `<config-root>`, so registration requires verified access from the intended execution environment. That environment is now declared per row. **`cloud` rows:** `create_trigger`/`update_trigger` requests `requires_local_device=false` with no folders and both sync repositories attached; verification requires an enabled task with no device requirement, an empty folder list is expected, and when the scheduler cannot show attached repositories the record is `binding: unverified-until-first-receipt` until a succeeded receipt exists. The same schedule must not be registered in both modes. **`local-device` rows (unchanged):** in Cowork, `create_trigger`/`update_trigger` requests `requires_local_device=true` and `folders=[<config-root>]`; `list_triggers` must return both a non-`NONE` `derived_state.folders_state` and the resolved root in `derived_state.folders`. Failed verification must not produce an active registration record. `/register-schedules --verify` reads scheduler state without mutating the task (it may update local `last_verified_at`).
- **OpenAI boundary:** those Cowork tool names and response fields are not portable APIs. A Codex local project setting or cached `ACTIVE` flag alone does not prove access. Require an exposed host scheduler's equivalent live environment/path verification plus a root read/write probe in the scheduled context; otherwise report binding verification unavailable and return manual definitions. Never fabricate Cowork fields or mark an unverifiable schedule healthy. See [OpenAI setup](OPENAI_SETUP.md#scheduled-listen-verification).

`<config-root>/plugins/ops/schedule-runs/<schedule>/<run-id>.json`
- **Writer:** scheduled workflow when the host permits local receipt writes. Cortex `/listen` Step 1.6 (was 1.5j before 4.40.0) specifies `outcome`, `state_source` (`state.json | artifact-db | none`), and brief-mining counts; its Step 0 root gate specifies `status: "failed"`/`error_code: "config_root_unreachable"` here, at an authorized fallback, or on stdout if no writable location is reachable. The candidate has schema and lifecycle gaps noted below; it does not yet guarantee a terminal receipt on every exit.
- **Readers:** `/diagnose`, ops `/status` (SCHEDULED LOOP section — requires a `<26h` succeeded receipt AND a verified live binding for the row's `runs_on` mode via `/register-schedules --verify`, never the scheduler's own success flag alone; for a `cloud` row a stale local receipt is reported as `local-copy-not-synced`), humans auditing automation
- **Format:** metadata only — outcome, source coverage statuses, output paths/hashes, sanitized error codes; never connector payloads or memory content
- **Path audit (2026-09-18):** both pinned writers use `plugins/ops/schedule-runs/`, not `memory/staged/queues/receipts/` as stated in the original handoff. No path migration shipped; do not introduce a second receipt store based on that handoff.
- **Schema 1.1.0 (cortex 4.36.0, ops 0.17.0):** adds required `actor_id` (the Actor ID the run acts for, the accountable person) and `actor_source` (`identity` | `registration` | `unresolved`). `outcome` is `succeeded | partial | skipped | failed`. Readers also accept the 1.0.0 shapes: `outcome: "success"`, `status: "succeeded"` / `status: "failed"`, and a singular `error_code`. A receipt with no `actor_id` is read as "not recorded", not as a failure; `actor_id: "unresolved"` carries the `actor_unresolved` error code and is a `/status` warning. An actor is never guessed.
- **Writer helper:** `cortex_cli.py write-receipt` resolves the actor from `memory/me/identity.md` (falling back to the actor named in the registered prompt), validates the outcome, refuses to let extra fields override core ones, and prints the receipt to stdout with exit code 2 when the file cannot be written.
- **Registration:** every registered prompt names its actor, and the registration record stores `registered_by`. A schedule is not registered without an identity. Registrations made earlier keep working and are offered a prompt update.
- **Resolved incompatibility (was "known candidate incompatibility"):** cortex emitted `outcome: "succeeded"` while ops defined `outcome: "success"` and `/status` accepted only `status: "succeeded"` or `outcome: "success"`. As of 1.1.0 the vocabulary is the one above and `/status` accepts all of them. Still open: Step 1.5j runs before the remaining ingest steps, so its receipt does not prove whole-run completion.

---

## Brief artifact-runtime pointer (2026-09-18)

`<config-root>/briefs/.artifact-runtime.json`
- **Writer:** briefing `/brief` Step 3.0, overwritten on every hosted-artifact publish that discovers a shared-state capability. No-op on desktop Cowork (which mirrors state directly to disk and never needs this pointer).
- **Format:** `{"artifact_url": "...", "capability": "db", "collection": "briefs", "doc_id_pattern": "<date>", "updated_at": "<ISO-8601>"}`
- **Readers:** briefing `/brief` Step 0.A2 preflight (reads yesterday's doc back before the closures pass), cortex `/listen` Step 1.5a preflight (reads `<target_date>`'s doc back before mining). The pointer locates state; it does not grant access or establish that the current host exposes a database tool.
- **Absent/stale handling:** a missing file, or a read failure against the capability it names, is logged and treated as absent — never a hard failure for the calling command.
- **OpenAI boundary:** preserve the local v0.7.0 state-file contract. Read a hosted database only through an actually available, authorized capability; otherwise report it unavailable and retain existing local state. Do not invent `artifact-capabilities`, database calls, or a runtime pointer for a Markdown brief. The pointer lacks a provider/tool binding and freshness/conflict protocol, so automatic cross-host readback is not certified. Never let an unverified hosted snapshot replace newer explicit local actions.

## Collaborative memory writes

`<config-root>/memory/proposals/<actor-id>/<date>/<proposal-id>.md`
- **Writer:** the actor's proposal-producing workflow; append-only/immutable after creation
- **Reader:** the designated Cortex merge workflow
- **Format:** Cortex `references/shared-memory-writes.md` schema `1.0.0`
- **Boundary:** required before multiple actors write the same shared memory; raw connector content and `memory/me/` data are forbidden

`<proposal-id>.decision.jsonl`
- **Writer:** designated merge workflow under the shared Cortex lock
- **Reader:** humans and replay/idempotency checks
- **Format:** append-only decision events (`accepted`, `rejected`, `conflict`, `superseded`) with reviewer actor and resulting revision

---

## Subagents (cross-command contracts)

**Tool limits (2026-11-16).** Every agent declares its limits in frontmatter; `scripts/check_openai_ecosystem.py` fails if one does not.

| Agent | Limit | Enforced |
|---|---|---|
| cortex `memory-librarian`, `verifier`; ops `chief-of-staff`; comms `post-assembler` | `tools: Read, Grep, Glob` | Allowlist: no write, shell, web, send, or connector tools |
| research `news-curator` | `tools: WebSearch, WebFetch, Read, Grep, Glob` | Allowlist |
| cortex `gap-researcher` | `tools: WebSearch, WebFetch, Read, Grep, Glob, Write` | Allowlist; `Write` is for its staged draft |
| cortex `note-taker`; alignment `alignment-scanner`; growth `pipeline-analyst`, `pipeline-forecast` | `disallowedTools:` `Write`, `Edit`, `NotebookEdit`, `Agent`, plus named connector send/write tools | Denylist; connector reads are inherited |
| growth `relationships-director` | `disallowedTools:` `NotebookEdit`, `Agent`, plus named connector send/write tools | Denylist; keeps `Write`/`Edit` because `mode: research` persists a person page |

- An allowlist cannot express "every connector the user has", and connector tool names vary by user and host, so agents that read connectors use a denylist.
- Denylist agents keep the shell: on Claude Code, withholding `Bash` also removed file search for the agent (tested 2026-11-16), and an agent left with `Agent` handed the search to a sub-agent that had a shell. So `Agent` is withheld and the shell is not. Not writing through the shell is a rule in each agent file, not an enforced limit.
- The named connector tools use the claude.ai connector names (`mcp__claude_ai_Gmail__send_message`, `..._reply`, `..._forward`; `mcp__claude_ai_Slack__slack_send_message`, `..._schedule_message`, `..._create_canvas`, `..._update_canvas`; `mcp__claude_ai_HubSpot__manage_crm_objects`; `mcp__claude_ai_Google_Calendar__create_event`, `..._update_event`, `..._delete_event`, `..._respond_to_event`). A connector installed under another name is not covered.
- Whether Cowork honors `tools:` / `disallowedTools:` for plugin agents is not documented. Enforcement was confirmed in Claude Code only.
- **Open:** `relationships-director` describes itself as read-only yet writes person pages and `DASHBOARD.md` directly rather than through `cortex_cli.py`. Unchanged here; owner decision.


`memory-librarian` (cortex)
- **Called by:** `/recall`, `/search`, `/research-gaps`
- **Returns:** synthesized summary with citations + confidence rating
- **Contract:** read-only; never writes memory

`note-taker` (cortex; mode: transcript / conversation / activity)
- **Called by:** `/end-day` Step 2/2a, `/listen` Step 3, future `/sweep`
- **Returns:** structured proposal list (type / target node / content / confidence / source)
- **Contract:** read-only against memory; write only to `.commit-drafts/` (post-reorg: `staged/commit-drafts/`)
- **Version:** the three former mining roles were consolidated into this explicit mode-dispatched role in cortex v4.19.0.

`gap-researcher` (cortex)
- **Called by:** `/research-gaps`
- **Returns:** web-researched proposals with ≥2-source rule + privacy rules
- **Contract:** writes only to `staged/research-drafts/` (post-reorg)

`verifier` (cortex 4.32.0+)
- **Called by:** cortex `/listen` Step 4.5 (4.33.0+; every mined memory proposal, explicit brief marks skipped). clients `/sow` Step 5.5 and `/client-status` Step 3.5 (0.9.0+); admin `/invoices` Step 4.5 (0.6.0+). Document callers follow "Checking a drafted document" in cortex `references/verification.md`: claims are the facts a reader acts on, sources are files (connector or pasted material is saved to a temporary file outside `<config-root>`), failures are shown with evidence and never fixed silently, and a caller without cortex prints "Not independently checked".
- **Input:** config root; numbered claims, each with its cited sources and optional target; optional output of `cortex_cli.py check-citations`; optional reference material (a contract, a billing register).
- **Returns:** JSON, schema `1.0.0`: per claim a `verdict` (`pass` | `fail` | `unverifiable`), `confidence` (`high` | `medium` | `low`), quoted `evidence` (source, locator, quote of 25 words or fewer), and `reasons` codes. Partial support is `fail`. A `pass` at `low` confidence is not allowed.
- **Contract:** read-only by tool allowlist (`Read, Grep, Glob`); invoked with fresh context (never given the producer's reasoning); a different model from the producer; never rewrites a failed claim. A verdict is evidence for the user and authorizes no write. Full rules in cortex `references/verification.md`.
- **Deterministic first pass:** `cortex_cli.py check-citations --config-root <root> --draft <date|path>` reports `fail` | `pass-verbatim` | `needs-verifier` and a `citation_count` per proposal, names and statuses only.
- **Recorded as:** `Verification:` (`pass` | `fail` | `unverifiable` | `not-run`), `Verifier confidence:`, `Evidence:`, `Verification reasons:` next to the claim. `not-run` when the verifier was unavailable; never `pass` for an unchecked claim.

`relationships-director` (growth; mode: rank / research)
- **Called by:** growth ranking and touchpoint workflows, including the absorbed signal and referral flows
- **Returns:** ranked relationship actions or a deep single-contact research summary, according to the caller-selected mode
- **Contract:** read-only against external systems (CRM, email, web); never writes

`pipeline-analyst`, `pipeline-forecast` (growth)
- **Called by:** growth (new-business bucket), briefing planning, clients, admin, and forecast schedules
- **Returns:** ranked pipeline analysis / forward projection
- **Version:** moved from ops to `growth/agents/` in the Phase 2 capability moves (2026-09-15); ops retains only `/status` and `/diagnose`.

`news-curator` (research)
- **Called by:** `/roundup`
- **Returns:** scanned-and-ranked stories with citations, staged for handoff (never drafts)

`post-assembler` (comms)
- **Called by:** `/post`
- **Returns:** drafted post in the user's voice from research's staged candidates or pasted material
- **Version:** moved from research to `comms/agents/` in the Phase 2 capability moves (2026-09-15).

---

## Growth plugin

`<config-root>/plugins/relationships.user-context.md`
- **Writer:** growth `/setup-relationships`
- **Readers:** growth `/relationships`, `/network-rebalance`, `/draft-touchpoint`, `/relationships-action`
- **Sections (v0.3.0+):** `## Identity`, `## Companion plugins`, `## ICP & signal sourcing`, `## Referral network`, `## Tiers`, `## Close personal track`, `## Buckets`, `## Network-expansion voices`, `## Time budget`, `## Scoring overrides`, `## Standalone-install fallbacks`, `## Provenance`.
- **Peer-import behavior:** identity, voice, and CRM are read from their canonical Cortex, comms, and ops files when present. ICP, Apollo/signal preferences, referral taxonomy, and cooling rules are native to growth as of v0.3.0; setup may migrate them once from legacy lead-engine/referral-engine config files, but runtime does not depend on those retired plugins.
- **Version:** added in growth v0.1.0; native signal/referral sections added in v0.3.0.

`<config-root>/relationships/today.md`
- **Writer:** growth `/relationships` (Phase 2)
- **Readers:** humans, Obsidian, briefing (loose-coupling integration TBD), future web-app / Operator desktop reader
- **Format:** markdown brief — header + 3 buckets × 3 options × (person + why-now + channel + time + draft body) + carrying footnote
- **Version:** added in growth v0.1.0

`<config-root>/relationships/<YYYY-MM-DD>.md`
- **Writer:** growth `/relationships` (date-stamped copy of today.md; today.md is symlinked or duplicated)
- **Readers:** historical audit, Obsidian daily-notes (if folder is included in daily-notes config), future web-app
- **Version:** added in growth v0.1.0

`<config-root>/relationships/today.json`
- **Writer:** growth `/relationships`
- **Readers:** future web-app, Operator desktop, briefing render layer (if tight coupling adopted later), sync daemon
- **Format:** see growth `references/today-json-schema.md`. Schema version `0.1.0`. Includes `brief_id` (UUID v4) and stable option IDs in form `<bucket>_<slug>_<date>`.
- **Version:** added in growth v0.1.0; stable-ID + brief_id added in v0.1.1

`<config-root>/relationships/events.jsonl`
- **Writer:** growth `/relationships-action` (and inline path in `/relationships` Step 7 — both write the same event shape)
- **Readers:** future web-app (analytics: completion rate, channel mix, response time, late-action patterns), `/relationships-stats` (future)
- **Format:** append-only newline-delimited JSON. One event per line. See growth `commands/relationships-action.md` Step 3 for the event shape.
- **Append rule:** never modify prior entries. Atomic appends only.
- **Version:** added in growth v0.1.1

`<config-root>/relationships/snoozes.json`
- **Writers:** growth `/relationships-action` when `action: snoozed`; cortex `/listen` Step 1.5h mirrors known-person outreach snoozes from the brief ledger
- **Readers:** growth `/relationships` Step 3 (filter candidate pool against active snoozes), future web-app
- **Format:** JSON array of `{ slug, until_date, reason?, snoozed_at, brief_id }` objects. Entries with `until_date < today` are auto-expired (kept for audit).
- **Ownership:** this remains the single source growth reads. `<config-root>/briefs/.snooze-ledger.json` is a separate item-keyed briefing source; only cortex `/listen` synchronizes qualifying outreach entries between them.
- **Version:** added in growth v0.1.1

`<config-root>/relationships/inbox/` (directory)
- **Writer:** future UI / sync daemon — drops `<uuid>.json` event payloads here
- **Reader:** growth `/relationships-action --file=<path>` — processes one event per invocation, moves file to `inbox/processed/` on success or `inbox/quarantine/` if malformed
- **Format:** JSON event payload per file. See growth `commands/relationships-action.md` Step 1 for the schema.
- **Version:** added in growth v0.1.1

`<config-root>/relationships/templates/<channel>/<scenario>.md` (optional user overrides)
- **Writer:** user (manually)
- **Readers:** growth template loader — overrides bundled defaults by filename
- **Format:** frontmatter schema documented at growth `references/templates/README.md`
- **Version:** added in growth v0.1.0

`<config-root>/memory/team/<slug>.md` (cortex-owned; internal team members)
- **Convention emerging from growth v0.1.x:** internal team members (BrightWay contractors, employees) live under `memory/team/` instead of `memory/person/`. The growth plugin **explicitly does not scope `team/` into its briefing candidate pool** — internal team are collaborators, not subjects of relationship maintenance.
- **Migration trigger:** `/network-rebalance` proposes migrating a `person/` page to `team/` when the page indicates an internal-team role (same-domain email, "Role at BrightWay" section, contractor agreement, etc.). User-gated.
- **Cortex coordination (still pending formal cortex schema bump):** formalize `team/` as a recognized node type in `cortex/references/node-taxonomy.md`. Cortex v4.12.0 shipped memory-as-git + sync-linked-entities + DASHBOARD provenance but did NOT include the `team/` taxonomy formalization — that remains a separate cortex PR. Until then, `team/` works because cortex is permissive about new prefixes (the indexer walks all `memory/*/` subdirs).

`<config-root>/memory/person/<slug>.md` (cortex-owned; growth reads + appends additively)
- **Existing writer:** cortex (graduation, /recall, /remember)
- **New behavior:** growth `/relationships` Step 7 appends to **## Recent interactions** log when the user marks a card "done." Never modifies Identity, Notes, or other sections.
- **Schema additions (additive YAML frontmatter under the `relationships:` namespace):** `tier`, `intent` (v0.2.0+), `buckets`, `relationship_class`, `icp_fit`, `next_touch_target`, `cadence_days_override` (v0.2.0+), `preferred_channels` (array, v0.1.2+; single `preferred_channel` accepted for backward compat), `generosity_ledger`. The `intent` field encodes the dynamic of engagement (client_delivery / drive_active / door_opening / reciprocal / advising / content_share / keep_warm / passive_visibility / awaiting_reply) as an axis orthogonal to but constrained by `tier`. See growth `references/person-page-extensions.md` for the full schema and validation rules.
- **Cortex coordination:** small additive schema bump (candidate cortex v4.12.0). Existing pages remain valid; plugin treats missing frontmatter as sensible defaults. Future plugins writing to person pages should use their own frontmatter namespace (e.g., `referral_engine:`, `weekly_outreach:`) to avoid collisions.

---

## Memory-as-git (cortex v4.12.0+)

`<config-root>/memory/.git/`
- **Writer:** cortex `/setup-identity` Step 3.6 (init) · cortex `/end-day` Step 5.8 (daily commit) · cortex `/morning` Step 0.5 (read for diff)
- **Readers:** cortex `/morning` Step 0.5 (`git diff HEAD~1..HEAD`); humans via Obsidian Git plugin if installed; optional remote (private GitHub / self-hosted)
- **Format:** standard git repo at memory/ root. Initial commit by `/setup-identity`; per-day commits by `/end-day`.
- **Version:** added cortex v4.12.0. Backward compat: `/end-day` Step 5.8 is a no-op if `.git/` doesn't exist (memory-as-git not enabled).

`<config-root>/memory/.gitignore`
- **Writer:** cortex `/setup-identity` Step 3.6 (from `cortex/references/memory-gitignore-template.md`)
- **Readers:** git itself; humans editing memory-tracking rules
- **Format:** see `cortex/references/memory-gitignore-template.md`. Excludes `staged/`, `hot.md`, `index.md`, `log.md`, `.state.json`, deprecated pre-v4.8.1 dotfiles.
- **Version:** added cortex v4.12.0

`<config-root>/plugins/cortex.user-context.md` — `memory_as_git:` section (additive)
- **Writer:** cortex `/setup-identity` Step 3.6 (writes section when user opts in to a remote); user-editable thereafter
- **Readers:** cortex `/end-day` Step 5.8 (reads `push_on_close`); cortex `/morning` Step 0.5 (reads `morning_diff`)
- **Fields:** `enabled`, `remote`, `push_on_close`, `morning_diff`
- **Version:** added cortex v4.12.0

---

## Dashboard artifact template

`briefing/references/nucleus-dashboard-template.html`
- **Writer/owner:** briefing (`/dashboard`)
- **Reader:** briefing's `dashboard` skill when rendering the Cowork HTML artifact
- **Version:** moved from ops (`core-ops`, pre-rename) to `briefing/references/` in the Phase 2 capability moves (2026-09-15), alongside the `/dashboard` command itself. `ops/commands/nucleus-dashboard.md` remains a thin deprecated-alias redirect; ops retains only `/status` and `/diagnose` as real commands.

## DASHBOARD line provenance (cortex v4.12.0+)

`<config-root>/memory/DASHBOARD.md` — provenance comments on every line
- **Writer:** cortex `/remember` Step 3 emits `<!-- by:<command> @ <YYYY-MM-DD> -->` on every DASHBOARD line write/update
- **Reader:** cortex `/cleanup` Section L (DASHBOARD staleness scan) — surfaces lines whose owning command hasn't refreshed in N days, lines with missing provenance, and lines referencing archived/renamed nodes
- **Format:** HTML-comment syntax renders invisibly in Markdown previews. Per-line stale thresholds: auto-mining commands (7d), user-driven (30d), manual (60d). Override per-line via `<!-- by:<cmd> @ <date> · stale-after:<days> -->`.
- **Version:** added cortex v4.12.0. Backward compat: lines without provenance still parse; `/cleanup` Section L surfaces them as "missing-provenance" candidates.

---

## Cross-plugin: briefing state ↔ cortex `/listen` and `/morning`

`mcp__cowork__update_artifact(id: "todays-brief", ...)` — the canonical interactive brief surface
- **Writers:**
  - briefing `/brief` (Steps 3-3a — render full artifact)
  - optional cortex `/end-day` Step 5 invokes briefing `/brief` for tomorrow using the same `todays-brief` id and format
- **Readers:**
  - briefing `/process-brief` Step 1 (reads `tasks` + `annotations` + `outreach_actions`)
  - cortex `/listen` Step 1.5 (mines explicit state and unmarked-item evidence into closures, snoozes, reflection, and staged memory proposals)
  - optional cortex `/end-day` Step 2c/4.0 (same-day synchronous path; writes `.state.processed` for `/listen` idempotency)
  - humans via Cowork artifact UI
- **Artifact id rule:** the id is ALWAYS `todays-brief` — both plugins reference the same persistent surface. **Never** create a new artifact with a different id. Never produce a markdown-only fallback when Cowork is available.
- **Canonical 6-section format (briefing v0.11.0 / state schema v0.7.0):**
  1. **Center of Gravity** — accent banner, the single most important thing; not interactive
  2. **Calendar Block** — visual timeline strip + written list with per-meeting notes
  3. **Priority Tasks** — P0/P1, richer per-row actions (done/delegate/skip/not_important/annotate) + progress bar
  4. **Outreach Queue** — per-contact actions (sent/nudge/skip/let_go), annotations, skip-duration form, category fields, and research link
  5. **Yesterday's Reflection** — read-only
  6. **Today's Reflection** — editable, autosaved, with suggestions from completed tasks
- **Template layout source:** briefing `references/brief-artifact-template.html`. It uses stable `task-`, `outreach-`, and `event-` ids across HTML, Markdown, state, closures, and snooze ledgers.
- **State contract (canonical v0.7.0):** one JSON blob at localStorage key `brief-YYYY-MM-DD`, mirrored to `<config-root>/briefs/<date>.state.json`: `{schema_version:"0.7.0", tasks:{<task_id>:{action,detail,return_on,priority,reprioritized,ts,name}}, annotations:{<item_id>:str}, outreach_actions:{<id>:{name,action,bucket,signal,value_add,detail,return_on,ts}}, reflection:{biggest,blocked,one_thing,ts}, tasks_checked:{<task_id>:bool}, last_interaction_at:iso8601}`. `tasks_checked` remains a v0.4 compatibility mirror. Versions 0.4.x-0.6.0 are additive-compatible; missing `reflection` and `return_on` mean absent, not malformed.
- **State writers:** the Cowork artifact mirror when a verified filesystem MCP tool is available; a discovered hosted-artifact shared-state bridge plus command preflight; `/brief`'s initial empty-state write; `/process-brief` and optional `/end-day` paste paths; and ChatGPT/Codex skills when the user explicitly records an action in chat. OpenAI hosts render stable ids in Markdown and merge only user-supplied choices into the same v0.7.0 file; they never infer a disposition from silence.
- **State read chain:** hosted shared-state preflight when previously discovered → `<date>.state.json` → legacy widget context → paste from **Sync brief state**. `/end-day` alone adds a manual multi-select fallback. Unattended `/listen` never prompts; absent/unreadable state degrades to evidence-based inference against the Markdown/seed plus archive.
- **Closures contract:** `<config-root>/briefs/<date>.closures.json`, normally written by cortex `/listen` Step 1.5e, carries `{closed, carried, snoozed, suppressed, annotations}` for briefing `/brief` Step D0. Only explicit or user-accepted decisions enter `closed`; unreviewed inferences remain staged proposals. **Fallback writer (2026-09-18):** if `/listen` hasn't run for a date, briefing `/brief` Step 0D0 derives the same shape directly from `<date>.state.json` (or a readable artifact-db doc) and writes it itself with `written_by: "/brief fallback"`. Whichever command writes it first is authoritative — `/listen` will not overwrite an existing closures.json for that date.
- **Snooze contract:** `<config-root>/briefs/.snooze-ledger.json`, written by cortex `/listen` Step 1.5h, is keyed by brief item id with `{title,kind,node,return_on,skipped_on,skip_count,last_detail}`. Briefing `/brief` hides future entries and restores due entries. For outreach with a known person slug, `/listen` also mirrors the date into growth's `relationships/snoozes.json`.
- **Fallback audit (2026-09-18):** the portable input remains the local v0.7.0 state file, but briefing 0.12.0 does not yet specify the complete `suppressed`/`annotations` output, apply its derived `snoozed` array to the render filter (which reads the separate ledger), or route fallback `reflection.one_thing` to Center of Gravity (which reads the Markdown reflection). Cortex writes later findings to a `-remine` companion without a corresponding briefing reader. These are unresolved producer/consumer gaps, not a guarantee of full fallback parity; see the [candidate audit](../releases/2026.09.18-rc.1/NOTES.md).
- **Idempotency marker:** optional cortex `/end-day` writes `<date>.state.processed` after same-day explicit write-backs. Cortex `/listen` then skips duplicate explicit writes but still performs the inference pass. `--remine` additionally deduplicates against the prior draft, event log, and ledgers.
- **Brief filtering contract:** briefing `/brief` reads `memory/me/surfacing-prefs.md`, the prior date's closures, and the snooze ledger before every render. Cortex `/listen` stages `not_important` and repeat-ignore learning for `/morning`; optional `/end-day` may apply the same semantics synchronously.
- **Tomorrow seed contract:** cortex `/morning` Step 4.6 writes `<config-root>/briefs/<today>.seed.json` `{priorities:[...], outreach:[...]}`; optional `/end-day` may pre-stage tomorrow with the same shape. Briefing `/brief` reads it to seed Priority Tasks and Outreach Queue.
- **Data-flow trace:** artifact or chat actions → `.state.json` → `/listen` Step 1.5 mechanical ledgers + staged proposals → `/morning` review/merge → source nodes and future briefs. Annotation content in staged state may be sensitive; sanitize/paraphrase before committing it to durable active memory.
- **Version:** briefing v0.11.0 (state schema v0.7.0) + cortex v4.27.0 + growth v0.6.2, 2026-09-17.

### surfacing-prefs.md (cortex brief-mining writers ↔ briefing `/brief` reader)

`<config-root>/memory/me/surfacing-prefs.md`
- **Writers:** cortex `/listen` Step 1.5 stages not-important/repeat-ignore proposals for `/morning` review; optional `/end-day` Step 2c.3 applies the same semantics synchronously. Created from `cortex references/surfacing-prefs-template.md` if missing.
- **Readers:** briefing `/brief` Step 0D (filters priority-task + outreach pulls before render); cortex miners (skip dismissed classes).
- **Format:** markdown — `## Do-not-resurface`, `## Surfacing rules`, `## Action taxonomy (brief priority tasks)`, `## Outreach action taxonomy`, `## Changelog`.
- **Related:** per-task skip counts in `<config-root>/memory/.brief-skip-counts.json` (`{task_id:{count,last_skipped,title}}`) are maintained mechanically by `/listen` Step 1.5h and optional `/end-day`.

### reflections.md (longitudinal reflection store)

`<config-root>/memory/me/reflections.md`
- **Writers:** cortex `/morning` merge path and optional `/end-day` Step 4.2 (append newest-first); artifact-authored reflections first round-trip through `/listen` and the brief twin. Created from `cortex references/reflections-template.md`.
- **Readers:** `/end-week`, `/review`, surfacing decisions.
- **Format:** markdown, one `## YYYY-MM-DD (Day)` block per day with biggest-thing-done / blocker / one-thing-tomorrow bullets. Decays slowly; excluded from the v4.4 decay sweep.

---

## Sync linked entities (cortex v4.12.0+)

`<config-root>/memory/staged/skip-logs/sync-linked.md`
- **Writer:** cortex `/sync-linked-entities` on user `(s)kip` action (logs candidates suppressed for 30 days)
- **Reader:** cortex `/sync-linked-entities` (consults to skip recently-suppressed candidates)
- **Format:** append-only `(source-slug, linked-slug, candidate-id, skip-date, reason)` tuples
- **Version:** added cortex v4.12.0

---

## events.jsonl unified shape (growth v0.2.2+)

`<config-root>/relationships/events.jsonl`
- **Writers:** growth `/relationships-action`, `/relationships` Step 7, `/touchpoint`. All three append using the unified v0.2.2 shape.
- **Reader contract — v0.2.2 unified shape:**
  ```json
  {
    "schema_version": "0.2.2",
    "ts": "<ISO 8601 with TZ>",
    "brief_id": "<UUID or null>",
    "option_id": "<id or null>",
    "person_slug": "<slug>",
    "bucket": "<bucket or null>",
    "channel": "<channel>",
    "action": "copied" | "sent" | "skipped" | "snoozed" | "touchpoint",
    "notes": "<user-supplied text; truncated to keep total event <4KB>",
    "meta": {
      "snooze_until": "<YYYY-MM-DD or null>",
      "late_action": "<bool or null>",
      "source": "<inline|file|natural-language|explicit-args or null>",
      "direction": "<in|out or null>",         // touchpoint-only
      "intent_at_time": "<intent value or null>",  // touchpoint-only
      "tier_at_time": "<tier value or null>"       // touchpoint-only
    }
  }
  ```
- **Backward-compat reader rule:** if `schema_version` missing → treat as v0.2.0 (pre-meta) format; read top-level `snooze_until`, `late_action`, `source` directly. If `meta` missing on a v0.2.0 event, fields read from the top level.
- **Forward-compat rule:** readers MUST ignore unknown `action` enum values gracefully (treat as a generic logged event) and unknown fields inside `meta`.
- **Atomic-append safety (v0.2.2+):** each event line MUST be ≤ 4000 bytes to guarantee POSIX `O_APPEND` atomicity (PIPE_BUF is typically 4096 on macOS/Linux). Writers truncate `notes` if needed and append a `[truncated]` marker; full text lives on the person page Recent Interactions section. Use single `write()` system call (not multiple appends — they're not atomic across calls).
- **Concurrent-writer guarantee:** with the 4KB cap + O_APPEND, three writers in parallel can safely append without corruption. Without the cap, interleaving would corrupt the JSONL.
- **Version history:** v0.1.1 introduced events.jsonl. v0.2.0 added `schema_version` and basic event shape. v0.2.1 added `/touchpoint` with divergent shape (bug). v0.2.2 unified the shape with `meta` nesting + atomic-append cap.

---

## How to use this doc

When you propose a change to a plugin that touches a path listed above:

1. Identify the row in this doc.
2. Note all readers.
3. Plan coordinated updates if the format changes.
4. If a format change is breaking, treat as a Nucleus-wide version event — not a per-plugin patch.

When you write a new plugin or feature that reads from / writes to a path owned by another plugin:

1. Add a row to this doc.
2. Link to the format spec.
3. Note the writer's version + your reader's expectations.

This is a living doc. Append entries; don't delete unless the path is removed entirely.
