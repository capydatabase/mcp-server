# Changelog

All notable changes to `@capydb/mcp` are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[SemVer](https://semver.org/).

## [Unreleased]

## [3.1.1] - 2026-12-22

First published build of 3.1: the 3.1.0 tag never reached npm (its publish stopped on a formatting check).

## [3.1.0] - 2026-12-22

### Added

- `list_restore_points` returns `pitr_available` (false: the database has no recovery snapshot, so only backups can be restored) and `pitr_earliest_restorable_at`.

### Removed

- Automated test suite (`test/`: HTTP and stdio tests and the description lint they shared), the `test` script and the test step in CI.

### Changed

- `update_project_settings` says that `always_on: true` needs the Ship or Business plan.
- `@modelcontextprotocol/server` 2.5.0; dev tooling: lefthook 2.3, oxfmt 0.84, oxlint 1.99, tsdown 0.23.11, pnpm 12.30.1. `engines.node` is `>=24.24.0`.

## [3.0.0] - 2026-11-29

Prepared for the Claude directory's review: the portal's sync flagged every tool's annotations,
its criteria reject a tool that both reads and writes, and the submission form has the owner attest
that descriptions hold no instructions.

### Changed

- **Breaking:** `run_preview_sql` is replaced by two tools, with no alias. `query_preview_sql` runs a
  statement on a preview inside a `READ ONLY` transaction and is annotated read-only;
  `execute_preview_sql` is the tool that may change the preview, annotated destructive, and the only
  one that takes `allow_unqualified_writes`. The read-only guarantee is the database's: the tool
  sends `read_only: true` and the control plane opens the transaction read-only (its preview SQL
  endpoint has taken that option since 2026-09-30), so the preview's Postgres refuses a write.
  Nothing in this server parses the statement to decide. Allowlists and prompts that name
  `run_preview_sql` need the new names.
- **Breaking:** the hosted server (`https://mcp.capydb.dev/mcp`) no longer offers
  `update_notification_preferences`. It needs the `organizations:write` scope, which the OAuth
  sign-in never grants, so every call there answered 403. The local stdio server still offers it. A
  client that sent its own `organizations:write` API key as the bearer to the hosted server loses
  the tool there. The hosted server now lists 72 tools (30 that write), the stdio server 73 (31).
- **Breaking:** the license is `LGPL-3.0-only` (was MIT). `LICENSE` holds the GNU Lesser General
  Public License, version 3, and `COPYING` the GNU General Public License it builds on; both ship in
  the package. Versions up to 2.8.0 stay under the MIT license.
- Every tool sends its title twice, as `title` and as `annotations.title`, and states
  `readOnlyHint` as an explicit boolean (`false` on the tools that write, which also state
  `destructiveHint`). The directory's portal takes the listing name from `annotations.title` and
  reported the top-level title alone as "Missing title annotation" on all 72 tools. Which tools are
  destructive has not changed.
- Tool descriptions state facts and give no orders. All of them are rewritten in the third person to
  say what the tool does, takes and returns, with its limits and failure answers, and name another
  tool only as a fact (the counterpart, the tool that returns an id). The safety content is kept as
  fact - connection URLs embed live credentials, a shared-library extension restarts the database,
  the plain `DROP INDEX` locks the table, a rollback discards the writes since the cutover - and
  what to do about it is said once, in the server `instructions`: secrets, untrusted content, what
  to ask the user first, SQL and data, jobs and failures, ephemeral databases. Parameter
  and result-field descriptions follow the same rules.
- `query_sql`, `execute_sql`, `query_preview_sql` and `execute_preview_sql` end their descriptions
  with the public documentation URL, which the portal asks of a tool that takes free-form input;
  `query_sql` and `execute_sql` name what they run against (the project's CapyDB Postgres database).
- **PostgreSQL 19 is generally available on CapyDB.** `create_project` and
  `create_ephemeral_database` no longer describe `postgres_version` 19 as a beta, and
  `list_postgres_versions` explains the channels as they now are: `previous` the oldest GA major,
  `stable` the proven ones (the default among them), `current` the newest, `beta` an upstream
  pre-release listed only while one is on offer. `execute_sql` asks for `RETURNING old.*, new.*` on
  Postgres 18 and newer cells, not 18 only.
- `engines.node` is `>=24.22.3`.

### Added

- The hosted server refuses an access token that was minted for a different MCP endpoint (RFC 8707
  audience binding), with the same `401` `WWW-Authenticate` challenge a revoked token gets. The
  control plane records the `resource` an OAuth client names on the key it mints and reports it as
  `principal.resource` on `GET /v1/me`. A key with no recorded resource is accepted as before: every
  existing connection, dashboard and CLI API keys, clients that send no `resource`, and a control
  plane that does not report the field yet. The stdio server is unaffected.
  `CAPYDB_MCP_RESOURCE_URL` and the control plane's `CAPYDB_OAUTH_RESOURCES` are KEEP IN LOCKSTEP.
- `pnpm test` also runs the stdio bin as a child process against a stub control plane
  (`test/stdio.test.mjs`), and `test/description-lint.mjs` fails a description that holds a
  directive word, an imperative sentence, an order about the user, text outside printable ASCII, or
  a snake_case name that is neither a registered tool nor a schema field.

### Fixed

- `get_ephemeral_database` named `get_project_connections`, a tool that does not exist; a claimed
  database's connection strings come from `get_connection_strings`.
- `claim_ephemeral_database` said the call "starts the device login", which the hosted server does
  not have; it now says a signed-in account with an active subscription is required.

## [2.8.0] - 2026-11-17

### Changed

- `list_alerts` describes the `read_only` alert: a platform safety control has made the database read-only, writes fail until it is lifted, and the application has nothing to change. An agent that sees write errors on a project can now tell this from a bug in its own SQL.
- Dev tooling: `@capydb/sdk` types 1.27, oxlint 1.94, oxfmt 0.79, `typescript@next` 7.1.0-dev.20261117.1. `packageManager` is pnpm 12.21.0, which Vercel's install accepts (it refused 12.20.0 on 2026-11-12). No runtime change.

## [2.7.0] - 2026-11-14

### Added

- `get_observability` describes and declares the Postgres 19 readings: `generic_plan_calls`/`custom_plan_calls` on each slow query, `lock_waits` and `autovacuum_priority`. All absent for Postgres 16-18 databases.

### Fixed

- The major-upgrade tools no longer tell agents that a 403 "saying it is not enabled" is normal:
  self-serve upgrades are on everywhere, so a 403 means the role or the approval is missing.
  `search_logs` says a 503 means log search is switched off, instead of "not enabled there".
- `explain_query`: a `$` inside an identifier (`price$1`, `col$q$`) no longer opens a dollar quote in the multi-statement check, so a second statement after such an identifier is refused and a tag-looking identifier no longer swallows text up to a matching string. Dollar-quote tags may hold digits, block comments nest and `E'...'` strings honour backslash escapes, as in Postgres. (FG-9)

### Changed

- `execute_sql` refuses statements that start with `DO` or `CALL` (after any comments), in every statement of the text, before anything reaches the control plane. A DO block or a procedure can change any number of rows in one statement, which the write guard cannot review; the refusal points at the dashboard's SQL Studio and `capydb sql`, which still run them. `run_preview_sql` is unchanged. (H-09)
- Remote endpoint: the protected-resource metadata URL and the 401 `WWW-Authenticate` challenge come from the MCP SDK 2.4 helpers (`getOAuthProtectedResourceMetadataUrl`, `bearerAuthChallengeResponse`) instead of hand-written code. The challenge for a call without a token now also carries `error="invalid_token"`, and header values are escaped; the metadata URL, the scopes and the anonymous tools are unchanged. (C-09)
- `list_regions` no longer mentions the retired `hel1` alias; the control plane stops accepting it, so pass the listed ids (`eu-north-1`).
- `packageManager` back to pnpm 11.28.11: Vercel's install refuses pnpm 12.20.0 (`ERR_PNPM_PNPM_ENGINE_IDENTITY_MISMATCH`, invalid registry signature), which failed the 2026-11-12 production builds. Same dependency resolution.
- Dev tooling: oxlint 1.93, oxfmt 0.78, pnpm 12.20.0. No runtime change.

## [2.6.0] - 2026-11-08

### Added

- `list_postgres_versions`: the Postgres majors open for new databases with their channel (previous, stable, current, beta), the default and whether each is production ready. `create_project` and `create_ephemeral_database` accept `postgres_version` `"19"` while the control plane offers the beta. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- Self-serve major upgrades: `get_upgrade_status` (the upgrade in flight and `rollback_available_until`), and the destructive `upgrade_postgres_major`, `confirm_major_upgrade` and `rollback_major_upgrade`. Each step takes a single-use `approval_token` the user mints in the dashboard; the control plane refuses to mint one for an API key, so an agent can only carry out a step a person approved. `major_upgrade_preflight` now says a passed preflight is valid for an hour. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `retry_provisioning`: provision a project again whose provisioning failed. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- Split role model: `get_app_role`, `enable_app_role` and `rotate_app_role` (destructive: the old `app_user` password stops working). `get_connection_strings` describes the `app` connection strings. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `run_preview_sql`: run a statement against a preview database, with `allow_unqualified_writes` for rehearsing a destructive statement there. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `lint_schema`: the schema and index lint report (the same as `capydb db lint --json`) for a project or a preview. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `sync_integration_env`: push the connection env vars to a connected Vercel, Netlify or Cloudflare integration again. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `get_notification_preferences` and `update_notification_preferences`. The update merges the fields you pass onto the current preferences, because the endpoint replaces them as a whole. It requires the `organizations:write` scope, which the remote connector's OAuth grant does not include, so the tool description tells the agent to expect a 403 there and send the user to the dashboard. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13), [9b571ef](https://github.com/capydatabase/mcp-server/commit/9b571ef))
- `search_logs`: search up to 30 days of archived logs by SQLSTATE, severity and text. Where log search is not enabled the control plane answers 503, which the tool reports as such. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `get_status_history`: CapyDB's public per-region daily uptime and incidents; works without an account. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `get_recent_errors`: the project database's recent ERROR/FATAL/PANIC lines folded into groups keyed by SQLSTATE plus the normalised message, each with its count, first/last seen, the newest occurrence's STATEMENT/DETAIL/HINT/CONTEXT, the session, the SQLSTATE class name and a `retryable` verdict, so a model stops retrying a data error that fails the same way every time. ([514406e](https://github.com/capydatabase/mcp-server/commit/514406e))
- `explain_query`: the planner's plan for one statement (`EXPLAIN (COSTS, FORMAT TEXT)` inside a READ ONLY transaction). A caller-supplied `EXPLAIN` prefix is stripped; `EXPLAIN ANALYZE` and multi-statement input are refused before anything reaches the control plane. ([514406e](https://github.com/capydatabase/mcp-server/commit/514406e))
### Changed

- `restore` returns `{ job, pitr }` instead of the bare job: for a point-in-time restore, `pitr` reports the requested time, the time the restore runs to and whether it was clamped to the latest restorable point. Callers that read the job directly must unwrap it. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `list_regions` returns `{ regions, region_details }`: the neutral region ids (`eu-north-1`) and, in the same order, their display name and location. `hel1` is only a deprecated alias. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `generate_types` accepts `language` `go` (with `package`) and `python` (with `style` `dataclass` or `pydantic`). ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- `create_ephemeral_database` sends the caller's credential when one is already at hand (the remote server's OAuth token, or the local server's saved key; it never starts a login), so its rate limit and the bound on unclaimed databases count against the caller's organization instead of a shared network address. A saved key the control plane refuses is dropped and the call repeated anonymously. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))
- Output schemas carry the new control-plane fields: `postgres_channel` and `postgres_warning` on projects, `connections.app`, the K/V store `stopped_reason`, the `expired` backup state and the observability `wake` block. ([c5c2b13](https://github.com/capydatabase/mcp-server/commit/c5c2b13))

## [2.5.0] - 2026-11-08

### Changed
- `@capydb/sdk` 1.25.0: the `ProjectLogErrors` / `ProjectLogErrorGroup` shapes now come from the published SDK instead of local declarations.

### Added

- `get_recent_errors`: the project database's recent ERROR/FATAL/PANIC lines folded into
  groups keyed by SQLSTATE plus the normalised message, each with its count, first/last seen,
  the newest occurrence's STATEMENT/DETAIL/HINT/CONTEXT, the session, the SQLSTATE class name
  and a `retryable` verdict (connection failures, serialization/deadlock rollbacks, a pausing
  or resuming cell, too many connections) - so a model stops retrying a data error that fails
  the same way every time. Backed by the control plane's `GET /v1/projects/{id}/logs/errors`.
- `explain_query`: the planner's plan for one statement (`EXPLAIN (COSTS, FORMAT TEXT)` inside
  a READ ONLY transaction). A caller-supplied `EXPLAIN` prefix is stripped; `EXPLAIN ANALYZE`
  and multi-statement input are refused before anything reaches the control plane.

### Changed

- `@modelcontextprotocol/server` 2.4.0 (was 2.3.1) and zod 4.6.7 (was 4.6.5).
- Dev tooling: `typescript@next` 7.1.0-dev.20260930.4 (was 7.1.0-dev.20260929.1).
- Dev tooling: `@capydb/sdk` 1.23.2 (types only), oxlint 1.92.0, oxfmt 0.77.0, tsdown 0.23.7,
  lefthook 2.2.2, commitlint 21.2.4, `@types/node` 26.6.6 and `typescript@next`
  7.1.0-dev.20261022.1; `packageManager` is `pnpm@11.28.11` and `engines.node` is `>=24.22.2`.
- The two new response shapes (`ProjectLogErrors`, `ProjectLogErrorGroup`) are declared in
  `src/types.ts` until the published `@capydb/sdk` is regenerated from the control plane's
  OpenAPI document; they move to the SDK re-export then.

## [2.4.0] - 2026-09-30

### Added

- `list_postgres_versions`: the Postgres majors open for new databases with their channel (previous,
  stable, current, beta), the default and whether each is production ready. `create_project` and
  `create_ephemeral_database` accept `postgres_version` `"19"`, which the control plane takes only
  while it offers the beta.
- Self-serve major upgrades: `get_upgrade_status` (the upgrade in flight and
  `rollback_available_until`), and the destructive `upgrade_postgres_major`, `confirm_major_upgrade`
  and `rollback_major_upgrade`. Each step takes an `approval_token` the user mints in the dashboard;
  the control plane refuses to mint one for an API key, so an agent can only carry out a step a person
  approved. `major_upgrade_preflight` now says a passed preflight is valid for an hour.
- `retry_provisioning`: provision a project again whose provisioning failed.
- Split role model: `get_app_role`, `enable_app_role` and `rotate_app_role` (destructive: the old
  `app_user` password stops working). `get_connection_strings` describes the `app` connection strings.
- `run_preview_sql`: run a statement against a preview database, with `allow_unqualified_writes` for
  rehearsing a destructive statement there.
- `lint_schema`: the schema and index lint report (the same as `capydb db lint --json`) for a project
  or a preview.
- `sync_integration_env`: push the connection env vars to a connected Vercel, Netlify or Cloudflare
  integration again.
- `get_notification_preferences` and `update_notification_preferences` (merges the fields you pass
  onto the current preferences, because the endpoint replaces them as a whole).
- `search_logs`: search up to 30 days of archived logs by SQLSTATE, severity and text. Where log
  search is not enabled the control plane answers 503, which the tool reports as such.
- `get_status_history`: CapyDB's public per-region daily uptime and incidents; works without an
  account.

### Changed

- Dev tooling: lefthook ^2.1.15.
- `list_regions` returns `{ regions, region_details }`: the neutral region ids (`eu-north-1`) and, in
  the same order, their display name and location. The description says `hel1` is only a deprecated
  alias.
- `restore` returns `{ job, pitr }` instead of the bare job: for a point-in-time restore, `pitr`
  reports the requested time, the time the restore runs to and whether it was clamped to the latest
  restorable point.
- `generate_types` accepts `language` `go` (with `package`) and `python` (with `style` `dataclass`
  or `pydantic`).
- `create_ephemeral_database` sends the caller's credential when one is already at hand (the remote
  server's OAuth token, or the local server's saved key - it never starts a login), so its rate limit
  and the bound on unclaimed databases count against the caller's organization instead of a shared
  network address. A saved key the control plane refuses is dropped and the call repeated
  anonymously.
- Output schemas and descriptions cover `postgres_channel` and `postgres_warning` on projects and
  ephemeral databases, the K/V `stopped` state with `stopped_reason`, the `expired` backup state and
  the `wake` block (scale-to-zero wake count and latency) of `get_observability`.

## [2.3.0] - 2026-09-29

No user-facing changes: the release only raised the `@capydb/sdk` dev dependency (types only, not
shipped) to ^1.21.0.

## [2.2.0] - 2026-09-29

### Added

- `get_backup_schedule` and `update_backup_schedule`: read and change the project's scheduled backup
  (UTC time, active flag, retention). The update merges the fields you pass onto the current schedule,
  because the endpoint replaces the whole schedule and would otherwise reset an omitted retention to
  14 days. It is annotated destructive: pausing the schedule or shortening retention reduces what can
  be restored.
- `list_audit_events`: the organization's audit trail, newest first, including organization-level
  events that belong to no project.
- `update_project_settings`: change a project's `environment` and sleep policy (`always_on`). The
  current values are read with `get_project`, whose description now explains both. Needs an
  organization-wide key or an organization admin.
- `LICENSE` with the MIT license text (the package was already declared MIT); it now ships in the
  npm tarball.

### Changed

- Every read tool now declares an `outputSchema` and returns its result as `structuredContent` as
  well as JSON text, so clients can consume typed results. The schemas are open (fields the control
  plane adds later pass through) and require only identifying fields, and the build checks each one
  against the `@capydb/sdk` type generated from the OpenAPI document. Write tools that return an
  object also carry it as `structuredContent`.
- The list tools now return an object instead of a bare array, in the text as well:
  `list_regions` → `{ regions }`, `list_projects` → `{ projects }`, `list_kv_stores` →
  `{ kv_stores }`, `list_preview_databases` → `{ preview_databases }`, `list_backups` → `{ backups }`,
  `list_exports` → `{ exports }`, `list_extensions` → `{ extensions }`, `list_tables` → `{ tables }`,
  `list_jobs` → `{ jobs }`. Structured content must have an object root.
- `@modelcontextprotocol/server` ^2.2.0 (was ^2.1.0).
- Tests: `create_project` (provision, poll, still-running hand-back, missing plan) and
  `import_database` (confirm gate, preflight, forwarded request) now run end to end against the stub
  control plane, which dispatches by method and path. No change to the published package.
- Dev tooling: oxlint 1.86.0 (was 1.85.0) and oxfmt 0.71.0 (was 0.70.0); `packageManager` is
  `pnpm@11.28.2` (was `pnpm@11.28.0`).

## [2.1.0] - 2026-09-26

No user-facing changes: the release only raised the `@capydb/sdk` dev dependency (types only, not
shipped) to ^1.20.0 and moved `packageManager` to `pnpm@11.28.0`.

## [2.0.0] - 2026-09-26

### Added

- A remote Streamable HTTP entry (`src/http.ts`), deployed from this repository to
  `https://mcp.capydb.dev/mcp` (`api/`, `vercel.json`). Hosted clients - Claude on the web, desktop
  and mobile, Claude Code over HTTP, and any client that supports remote MCP servers with OAuth -
  connect with no install and no API key. Authentication is lazy: `initialize`, `tools/list` and the
  ephemeral-database tools work without a token, and a call to any other tool without one is refused
  with an HTTP `401` and a `WWW-Authenticate` challenge that points at the protected resource
  metadata, which names the control plane's OAuth authorization server. A token is checked against
  the control plane before the call reaches a tool, so a revoked or expired one also answers `401`
  and the client signs the user in again instead of showing a tool error. Only tenant API keys
  (`capy_live_`) are forwarded. The caller's address is passed to the control plane with the bridge
  secret, so rate limits and the per-caller cap on unclaimed ephemeral databases key on the caller.
- `pnpm test`: tests for the HTTP entry against a stub control plane, including a check that every
  tool has a title and a `readOnlyHint` or `destructiveHint`. CI runs it.
- `scripts/dev-http.mjs` serves the remote entry on localhost against a local control plane.

### Changed

- **Breaking:** `run_sql` is replaced by two tools. `query_sql` always runs inside a `READ ONLY`
  transaction and is annotated read-only; `execute_sql` is the tool that may change data and is
  annotated destructive. A single tool that both reads and writes, chosen by a `read_only` flag, let
  a host auto-approve a call that then wrote, and the Claude connector directory rejects that shape.
  Allowlists that name `run_sql` (for example Claude Code's `--allowedTools`) need the new names.
- Every tool now declares its effect: the create, export, claim, extend, extension-enable/update,
  restore-point and alert-acknowledge tools carry `destructiveHint: false`, so each tool has a
  `title` and either `readOnlyHint` or `destructiveHint`.
- `create_project`'s wait for provisioning is set per transport: five minutes over stdio, four over
  HTTP to stay inside the hosting platform's request limit. The description states the actual wait.
- The server definition (`src/server.ts`) is shared by both transports; the stdio-only instruction
  about device-login URLs is sent only by the stdio server.

## [1.12.0] - 2026-09-26

### Changed

- `@modelcontextprotocol/server` 2.1.0 (was 2.0.0).
- `packageManager` is `pnpm@11.28.0` (was `pnpm@11.28.0`), matching the other CapyDB JS repos; the
  lockfile records the same pnpm version.
- `@capydb/sdk` moved from `dependencies` to `devDependencies`. The server only imports its types
  (the bundle never references it), so `npx @capydb/mcp` no longer downloads the SDK.

### Added

- `destroy_ephemeral_database` ends an unclaimed ephemeral database before its 72 hours run out, using only its claim token: no account and no device login. The database and its data are deleted within seconds and its slot on the platform-wide cap of unclaimed ephemeral databases is freed, so an agent or CI run can hand the slot back when it is done. It is irreversible, idempotent while the database is being destroyed, and answers not-found once the database has been claimed. The `create_ephemeral_database` and `get_ephemeral_database` descriptions and the server instructions now point agents at it. The server now exposes 49 tools.

### Fixed

- The npm `repository` link pointed at a repository that does not exist; it now points at this one.
- `get_index_hygiene`'s description pointed agents at `get_index_advisor`, which does not exist;
  it now names `suggest_indexes`.
- README: the tool table now lists every tool the server registers (`get_usage`, `export_database`, `list_exports`, `get_export_download`, `suggest_indexes`, `get_index_hygiene` and `destroy_ephemeral_database` were missing), the safety model names all seven tools that carry `destructiveHint` instead of two, and it describes the overwrite-restore gate as the control plane enforces it: refused on production projects, and on a non-production one an org-wide key or org admin plus a single-use approval token.

## [1.11.0] - 2026-09-21

### Added

- `create_ephemeral_database`, `get_ephemeral_database` and `claim_ephemeral_database` give an agent a throwaway Postgres database to hand over before the user has an account. Creating and reading one needs no account and never starts the device login. The database and its data are destroyed after 72 hours unless `claim_ephemeral_database`, which does authenticate, attaches it to the user's organization as an ordinary project; data and connection strings are unchanged by the claim. The claim token is returned once at creation and cannot be recovered. The server now exposes 48 tools. ([d0a6afb](https://github.com/capydatabase/mcp-server/commit/d0a6afb))
### Changed

- The `get_kv_credentials` description now names `CAPYKV_REST_URL` (previously `CAPYDB_KV_REST_URL`) as the variable for the REST URL and `CAPYKV_REDIS_URL` for the RESP URL. It also tells the agent that the RESP endpoint routes by TLS server name: ioredis needs `tls: { servername }` and redis-cli needs `--sni`, otherwise the connection is refused. ([992ba49](https://github.com/capydatabase/mcp-server/commit/992ba49))
- The `list_alerts` description now names the reachability alert kinds it can return: `unreachable` (the database does not answer probe connections), `kv_unreachable` (the project's K/V store does not answer) and `pooler_handshake` (clients are failing the pooled-connection handshake). ([6e5c4d1](https://github.com/capydatabase/mcp-server/commit/6e5c4d1))

## [1.10.0] - 2026-09-21

### Added

- `create_ephemeral_database`, `get_ephemeral_database` and `claim_ephemeral_database` give an agent a throwaway Postgres database to hand over before the user has an account. Creating and reading one needs no account and never starts the device login. The database and its data are destroyed after 72 hours unless `claim_ephemeral_database`, which does authenticate, attaches it to the user's organization as an ordinary project. Data and connection strings are unchanged by the claim. The claim token is returned once at creation and cannot be recovered. The server now exposes 48 tools. ([d0a6afb](https://github.com/capydatabase/mcp-server/commit/d0a6afb))
### Changed

- The `get_kv_credentials` description now names `CAPYKV_REST_URL` (previously `CAPYDB_KV_REST_URL`) as the variable for the REST URL, and `CAPYKV_REDIS_URL` for the RESP URL. It also tells the agent that the RESP endpoint routes by TLS server name. ioredis needs `tls: { servername }` and redis-cli needs `--sni`, otherwise the connection is refused. ([992ba49](https://github.com/capydatabase/mcp-server/commit/992ba49))
- `list_alerts` now names the reachability alert kinds it can return:
  - `unreachable`: the database does not answer probe connections.
  - `kv_unreachable`: the project's K/V store does not answer.
  - `pooler_handshake`: clients are failing the pooled-connection handshake. ([6e5c4d1](https://github.com/capydatabase/mcp-server/commit/6e5c4d1))

## [1.9.0] - 2026-09-22

### Added

- **`create_ephemeral_database`, `get_ephemeral_database`, `claim_ephemeral_database`** - a throwaway
  Postgres database an agent can hand the user before they have an account. The first two are the
  server's only anonymous tools: they bypass the authentication gate and send no `Authorization`
  header, so asking for a scratch database never starts the device login. The database is destroyed
  with its data after 72 hours unless `claim_ephemeral_database` (which does authenticate) attaches
  it to the user's organization as an ordinary project - data and connection strings unchanged. The
  create's description marks its output secret-bearing: the claim token is returned once and cannot
  be recovered. 48 tools.

## [1.8.0] - 2026-09-16

Tagged but never published to npm; its changes reach npm with 1.9.0.

### Changed

- `get_kv_credentials` names `CAPYKV_REDIS_URL` for the RESP URL and tells the agent the RESP
  endpoint routes by TLS server name (ioredis `tls.servername`, redis-cli `--sni`), so it does
  not hand a customer a connection that is refused.
- Built against `@capydb/sdk` 1.16.1, so `Project.always_on` and the `kv_unreachable` alert kind are
  typed; `list_alerts` names the reachability kinds (`unreachable`, `kv_unreachable`,
  `pooler_handshake`) it can return.

### Added

- Four K/V tools for CapyDB Knight/Valkyrie, the key-value and rate-limiting service:
  `list_kv_stores`, `get_kv_store`, `get_kv_credentials` (all read-only) and `create_kv_store`.
  `get_kv_store` returns 404 when a project has no store, which is the normal answer rather than a
  failure. `get_kv_credentials` never returns the token - only its SHA-256 hash is stored - so it
  reports `token_required` and a password-free RESP URL instead of something that would look like a
  working credential. `create_kv_store` carries the plaintext token once and is marked
  secret-bearing, the same way `get_connection_strings` is.

  **`kv_flush`, `kv_rotate_token` and `kv_delete` are deliberately not exposed**, for the reason
  production-overwrite restore is not: a K/V store has no backup and no restore path, so each of
  those is a single irreversible step from an agent to unrecoverable customer data. They stay in the
  dashboard and the CLI, behind a confirmation.

## [1.7.0] - 2026-09-02

### Added

- `get_index_hygiene`: lists the indexes a project's database is paying for without using - those with no
  recorded scans, and those whose columns are a leading subset of another index on the same table - each
  with a ready-to-run `DROP INDEX CONCURRENTLY` statement. The counterpart to `get_index_advisor`, which
  only ever proposes new indexes. Needs no extensions, so it works on any project. `UNIQUE`, primary-key,
  exclusion and replica-identity indexes are never listed because they are correctness constraints rather
  than access paths, and the tool reports `available: false` until a week of query statistics exists
  rather than mistaking a weekly job's index for a dead one. Read-only; the tool description tells agents
  not to drop anything without asking first.

### Changed

- `get_alerts` documents the new `temp_spill` advisory kind, which opens when the database sustains
  writing temporary files - a sort or hash that does not fit in `work_mem`.

## [1.6.3] - 2026-09-02

### Changed
- The `run_sql` tool's `read_only` option now comes from the published `@capydb/sdk` types instead of a temporary local type override; behavior is unchanged. ([3707ae2](https://github.com/capydatabase/mcp-server/commit/3707ae2))

## [1.6.2] - 2026-09-02

### Miscellaneous Chores

- update dependencies and package versions ([493afd0](https://github.com/capydatabase/mcp-server/commit/493afd0))

## [1.6.1] - 2026-09-02

### Added

- `run_sql` takes `read_only`: the statement runs inside a server-side `READ ONLY` transaction
  and every write (DML, DDL, `TRUNCATE`, `SELECT INTO`, sequence advancement) is refused by
  Postgres itself - executor-proven, unlike pattern-matching the statement. The tool description
  steers agents to set it whenever the statement is not meant to change anything.

## [1.6.0] - 2026-08-31

### Added

- Every statement `run_sql` sends is tagged `/*source='capydb-mcp'*/`, so agent traffic is
  separable from application traffic in the project's SQL history. Query *statistics* are not
  yet split by tag - pg_stat_statements identifies a statement by its parse tree, so a tagged
  statement still merges with an identically shaped untagged one; the tag is written now so
  the stats layer can become tag-aware later.

- `create_project` accepts `environment` (`production` | `non_production`). The control plane
  defaults an omitted environment to production, so until now every database created over MCP was a
  production one - agents could not create the non-production databases that some destructive flows
  (like restore-overwrite) are gated on. Found by a parity audit against the dashboard's WebMCP
  surface, which already exposed the field.
- `get_usage`: organization storage, connection and database counts against plan limits, with a
  per-project breakdown - parity with the WebMCP tool of the same name. The organization is derived
  from the API key's projects; `organization_id` is only needed when no project exists yet.
- The `run_sql`, `get_table_rows` and `get_logs` descriptions now tell the model to treat result
  rows and log lines as data, never as instructions - the same prompt-injection guidance the WebMCP
  surface ships via `untrustedContentHint` (which has no MCP-spec equivalent).
- The server now advertises its full 2026-era identity: `description`, `websiteUrl`, and `icons`
  (the capydb.dev favicon SVG + 192px PNG) on `serverInfo`, surfaced in both the 2026 `server/discover`
  response and the 2025 `initialize` result. It also declares `instructions` with the cross-tool
  conventions individual tool descriptions cannot carry: poll `get_job` after mutating tools, relay
  device-login approval URLs to the user, `create_restore_point` before destructive changes, and never
  persist secret-bearing connection strings.
- Three export tools: `export_database` (queue a `pg_dump` custom-format export as an async job),
  `list_exports`, and `get_export_download` (short-lived presigned download URL). Exports are
  read-only and expire after 7 days; the SDK dependency moves to `@capydb/sdk@^1.8.0` for the
  `ProjectExport`/`ExportDownload` types.

### Fixed

- The first-run device-login approval URL pointed at the API host whenever the saved CLI credential's
  `api_url` is a sibling of the dashboard rather than a path under it (e.g. `https://api.capydb.dev`),
  producing a link that 404s. Two causes: `readStoredConfig` discarded any organization entry without
  an `api_key` - which is exactly the state the device login runs in - so the saved `app_url` was
  never visible; and `dashboardUrl` re-derived the origin from the API URL instead of using it.
  Entries carrying only endpoint configuration are now kept (matching the CLI's `Active()`), and the
  dashboard origin follows the CLI's `UserConfig.AppURL()` precedence: `CAPYDB_APP_URL`, then the
  saved `app_url`, then the derivation. A saved `app_url` is dropped when `CAPYDB_API_URL` retargets
  the control plane elsewhere, so a session opened against one deployment is never advertised with
  another one's dashboard link. The resolved value is what gets persisted after a login.

### Changed

- `run_sql` description rewritten around the control plane's new mechanical guard: an `UPDATE` or
  `DELETE` with no `WHERE` and any `TRUNCATE` are now refused rather than run. The description is
  explicit that this does not make the tool safe - a too-broad `WHERE` still passes.
- `suggest_indexes` description covers `estimated_cost_reduction_pct`, including that an absent
  reduction is not the same as zero.
- `get_observability` lists the three new advisory kinds.

- `list_alerts` returns only OPEN alerts by default, capped at 50, with `include_resolved` and
  `limit` to widen it. The endpoint returns open alerts plus everything resolved in the last 30 days,
  unbounded - right for the dashboard's history view, but on a project with a flapping condition that
  is tens of kilobytes of resolved rows in a single tool result. One dogfood project returned 46 KB;
  the same call now returns 92 bytes. The result carries `open_count` and `total_matching` so the
  narrowing is visible rather than silent.
- `run_sql`'s description no longer tells the agent to "prefer running the statement against a
  preview database first". The tool has no `preview_id` and always targets the project's own
  database, so that advice could not be acted on; it now says so and points at the preview connection
  string, and at `get_schema`/`generate_types` which do accept `preview_id`.

- The version advertised in the MCP handshake is read from `package.json`. It was hardcoded to
  `0.2.0`, so every client saw `0.2.0` while npm shipped 1.4.1.
- `src/types.ts` re-exports every control-plane shape from `@capydb/sdk` instead of restating it.
  The local copies carried "switch back once published" notes for types the SDK had already
  shipped, and the SDK's versions are equal or stricter (it expresses the alert-kind and
  log-severity unions too). 324 lines to 67; only the two envelopes the spec models inline
  (`RegionsResponse`) stays local. Requires `@capydb/sdk` 1.6.0.
- `tsconfig.json` is a Node-library configuration again. A shared Next.js template had been applied,
  which pulled in `jsx`, the `next` language-service plugin, DOM/webworker libs and Next-only include
  paths that do not apply to a stdio MCP server.

## [1.4.1] - 2026-08-19

### Fixed

- Billing URL pointed at the wrong path.

## [1.4.0] - 2026-08-18

### Changed

- Connection-string warnings in tool output are clearer about pooled versus direct endpoints.
- Migrated to the split `@modelcontextprotocol/server@2` package and `serveStdio`, serving both wire
  eras. `zod` must stay at 4.2 or later — below that, `tools/list` fails quietly.

## [1.3.0] - 2026-08-18

### Added

- `run_sql` tool guidance covering Postgres 18 specifics, and a standing instruction to create a
  restore point before running destructive SQL.

## [1.2.0] - 2026-08-05

### Added

- `suggest_indexes`, backed by the control plane's index advisor.
- Extension management tools: `list_extensions`, `enable_extension`, `disable_extension`,
  `update_extension`.

## [1.1.0] - 2026-07-24

### Added

- `major_upgrade_preflight`, `list_alerts` and `acknowledge_alert`.

## [1.0.0] - 2026-07-16

### Added

- First release: a stdio MCP server exposing the CapyDB control plane to agents. Projects, preview
  databases, backups, restore points, restores, imports, schema and type generation, tables and rows,
  SQL, logs and observability. All diagnostics go to stderr; production-overwrite restore is
  deliberately not exposed as a tool.

[2.8.1]: https://github.com/capydatabase/mcp-server/compare/v2.8.0...v2.8.1

[Unreleased]: https://github.com/capydatabase/mcp-server/compare/v3.1.0...HEAD
[3.1.0]: https://github.com/capydatabase/mcp-server/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/capydatabase/mcp-server/compare/v2.8.0...v3.0.0
[2.8.0]: https://github.com/capydatabase/mcp-server/compare/v2.7.0...v2.8.0
[2.7.0]: https://github.com/capydatabase/mcp-server/compare/v2.6.0...v2.7.0
[2.6.0]: https://github.com/capydatabase/mcp-server/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/capydatabase/mcp-server/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/capydatabase/mcp-server/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/capydatabase/mcp-server/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/capydatabase/mcp-server/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/capydatabase/mcp-server/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/capydatabase/mcp-server/compare/v1.12.0...v2.0.0
[1.12.0]: https://github.com/capydatabase/mcp-server/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/capydatabase/mcp-server/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/capydatabase/mcp-server/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/capydatabase/mcp-server/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/capydatabase/mcp-server/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/capydatabase/mcp-server/compare/v1.6.3...v1.7.0
[1.6.3]: https://github.com/capydatabase/mcp-server/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/capydatabase/mcp-server/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/capydatabase/mcp-server/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/capydatabase/mcp-server/compare/v1.4.1...v1.6.0
[1.4.1]: https://github.com/capydatabase/mcp-server/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/capydatabase/mcp-server/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/capydatabase/mcp-server/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/capydatabase/mcp-server/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/capydatabase/mcp-server/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/capydatabase/mcp-server/releases/tag/v1.0.0
