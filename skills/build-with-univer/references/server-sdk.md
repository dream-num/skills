# Server SDK

Composable Node.js packages embedded inside your application backend for real-time collaboration
and Office file import/export. Your application owns users, ACLs, business tables, storage
infrastructure, domains, and deployment; the SDK owns OT, revisions, snapshots, sessions, rooms,
and format conversion.

Core collaboration pipeline:

```text
Transport (HTTP/WS) -> Endpoint (client protocol, sessions, rooms) -> Service (lifecycle, OT) -> IDatabaseAdapter
```

Choose the import/export entry point by scenario: use `@univerjs-pro/exchange-node` directly for
standalone file conversion in Node.js, or assemble `UniverFileService` and `UniverExchangeService`
(optionally paired with `ExchangeJobRunner` Workers) alongside Collaboration SDK for collaborative
applications.

## Authoritative docs and examples

Read the current docs Markdown twin (`.md`) and matching runnable example before writing code.
Full Server SDK index: `https://docs.univer.ai/server/llms.txt`. Runnable examples live in
[`dream-num/univer-collaboration-examples`](https://github.com/dream-num/univer-collaboration-examples)
(`main`). When docs or GitHub are unreachable, inspect the installed packages' `README.md` and
`.d.ts` files under `node_modules/@univerjs-pro/*`.

| Topic | Docs URL (`.md`) |
| --- | --- |
| Overview, architecture, and runtime requirements | `/server.md`, `/server/requirements.md` |
| Minimal server and browser quick start | `/server/collaboration/quick-start.md`, `/server/collaboration/browser-integration.md` |
| Runnable examples catalog | `/server/collaboration/examples.md` |
| Collaboration overview, module boundaries, and packages | `/server/collaboration/overview.md`, `/server/collaboration/modules.md`, `/server/collaboration/packages.md` |
| Database adapters (SQLite, PostgreSQL, PostgreSQL + S3, custom) | `/server/collaboration/database-adapters.md` |
| Identity, session tickets, authorization, middleware, and events | `/server/collaboration/identity-and-authorization.md`, `/server/collaboration/middleware-and-events.md` |
| Extensions: File storage, Exchange, History, Comments, Worktree | `/server/collaboration/extensions.md`, `/server/collaboration/extensions/{file-storage,exchange,history,comments,worktree}.md` |
| Standalone Node.js / browser Office import and export | `/server/import-export.md`, `/server/import-export/node.md`, `/server/import-export/browser.md` |
| Single-node, split, and multi-node deployment | `/server/deployment.md` |
| License configuration and limits | `/server/license.md`, `/server/collaboration/license.md`, `/server/import-export/license.md` |
| Performance baselines (collaboration and import/export) | `/server/collaboration/performance.md`, `/server/import-export/performance.md` |

All paths above are relative to `https://docs.univer.ai`. For package version pinning and license
wiring across runtimes, see [versions-and-license.md](versions-and-license.md).

## Stable architectural invariants

- **Application-owned document creation:** expose document creation through your own authenticated
  API, persist the product record and ACL first, then call `service.createUnitFromData()` or
  `createUnitFromSnapshot()` with a server-generated `unitID`. On startup with persistent storage,
  seed a startup Unit only when loading throws `UNIT_NOT_FOUND`.
- **Server-side authorization on every boundary:** enforce permissions on the server across all
  three core hooks (`service.use("readUnitData", ...)`, `endpoint.use("joinUnit", ...)`, and
  `service.use("submitChangeset", ...)`, plus unit lifecycle hooks). Attach authorization middleware
  independently to every enabled service (`UniverCollabService`, History, Comment, Worktree, File,
  and Exchange). Each service runs its own middleware chain.
- **Identity and WebSocket handshake:** set `context.userID` inside `transport.use()` from verified
  server-side credentials (cookie, session, or token). Browser WebSocket connections authenticate
  through the one-time Session Ticket issued by the authenticated `wsSessionTicketUrl` HTTP
  endpoint. Implement `POST .../authz/-/object/-/batch_allowed` in your host app backed by the same
  ACL.
- **Middleware purity and `customData`:** keep `applyChangeset` and `commitChangeset` middleware
  side-effect-free because revision CAS retries re-run them; run post-commit side effects in
  `service.on(...)` listeners. Store only plain JSON values in `context.customData` so context
  crosses process boundaries cleanly (such as decoupled Exchange Workers).
- **Browser client integration:** in plugin mode, register `UniverLicensePlugin` first, apply the
  collaboration dependency overrides (`IUndoRedoService`, `IAuthzIoService`, `IMentionIOService` set
  to `null`), and open existing Units through `univerAPI.getCollaboration().loadSheetAsync(unitID)`.
  Expose build-time browser env vars explicitly (in Vite, `VITE_`-prefixed or mapped via `define`).
- **Custom `IDatabaseAdapter` contract:** guarantee atomic unit creation, revision CAS on commit,
  submission idempotency keyed by `(unitID, sid, reqId)`, and atomic batch delete/recover, and
  verify against the SDK adapter testkit.
- **Graceful shutdown:** dispose resources in reverse order of assembly on `SIGINT`/`SIGTERM`
  (`transport.dispose()`, then extension and core services with `timeoutMs` where supported, then
  storage adapters).
- **Office import/export specifics:** detect imported numeric cells by type marker
  (`t === CellValueType.NUMBER`, as `v` may be a numeric string), enforce upload size bounds, and
  use persistent file and task storage in production.

## Replace example shortcuts before production

| Example shortcut | Production replacement |
| --- | --- |
| Fixed `userID` in `transport.use()` | Verified session or token auth mapped to a stable `userID` |
| Always-allow `batch_allowed` route | Host ACL matching server middleware rules |
| Memory or local SQLite demo storage | PostgreSQL (+ S3) or a testkit-verified custom adapter |
| Fixed Unit created at startup | Authenticated app API calling `createUnitFromData()` after ACL creation |
