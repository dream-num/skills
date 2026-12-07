# Binding SDK

Plain HTML/CSS/JS pages bound to live Univer Sheet data through `data-univer-*` attributes. The page
runs in a sandboxed iframe; a host application connects it to a Server SDK collaboration backend.
Maintained in the open-source [`dream-num/univerkit`](https://github.com/dream-num/univerkit)
repository (Apache-2.0; packages that depend on Univer Pro follow the Univer license terms). Pin
exact versions and re-read the installed package READMEs after upgrading.

## Packages

| Package | Role |
| --- | --- |
| `@univerkit/html-view` | Parser and validator (`parseHtmlView`, `getHtmlViewUnitIds`, `parseCellReference`, `parseRangeReference`, `isHtmlViewFilename`). Runs in Node or a browser; executes nothing |
| `@univerkit/html-view-renderer` | Browser-only, root entrypoint only (`renderHtmlView`, plus lower-level `createBindingHost`, `createHtmlViewDocument`, `mountHtmlView`). Embeds the in-iframe runtime automatically — no Vite plugin, virtual module, or `/render` subpath |
| `@univerkit/binding-engine` | Headless engine, one instance per Sheet Unit: reads, writes, subscriptions, `insertRowsWithValues`, collaboration lifecycle |

All three share one exact version, independent of the Univer release group, and accept Univer peers
through their declared `peerDependencies` range. Install the latest matching Univer versions beside
them; for registry setup and tag selection, see [versions-and-license.md](versions-and-license.md).
Browser hosts also install `@univerjs-pro/collaboration-client`, `@univerjs-pro/collaboration-client-ui`
(for `BrowserCollaborationSocketService`), and `@univerjs-pro/license` (a required peer; configuring
a key is optional), pinned to your application's Univer SDK version.

```bash
npm install --save-exact @univerkit/binding-engine@<tag> @univerkit/html-view@<tag> @univerkit/html-view-renderer@<tag>
```

Run generated or user-edited HTML through `parseHtmlView` from `@univerkit/html-view` first; it
rejects invalid references and unsupported controls, and `getHtmlViewUnitIds()` lists the declared
Units.

## Architecture

- Needs a [Server SDK](server-sdk.md) collaboration backend (snapshot, changeset, WebSocket,
  session-ticket and authz routes). Create the Unit with `createUnitFromData()` on the server and
  follow `quick-start` and `permissions` there; this SDK does not provide the backend. A page opened
  as a plain file does nothing: `window.univerBinding` exists only inside a rendered view.
- The iframe never holds an engine or credentials. Calls cross a message channel to the host, which
  owns one engine per Unit.
- A UI Sheet editor (Facade UI extensions are global to a JS environment) and the headless engine
  must run in separate JS environments, for example separate pages or iframes.
- Formula results converge through the collaboration service, so other editors see them too.

## Binding syntax

Cell reference: `unitId:sheetId:A1`. Range reference: `unitId:sheetId:A1:B10` (inclusive, ordered;
a single-cell range is `A1:A1`). Encode each id separately with `encodeURIComponent` and escape HTML
attribute characters. Ids are case sensitive and are stable ids, not tab names. Coordinates are
fixed: `B7` is zero-based row 6, column 1. No `$A$1`.

| Attribute | Direction | Behavior |
| --- | --- | --- |
| `data-univer-cell-text` | cell to element | Replaces `textContent`; `null` becomes empty. Use a dedicated leaf element |
| `data-univer-cell-model` | cell and control | Form control synced both ways; valid edits are written back |
| `data-univer-cell-subscribe` | cell to callback | Declares a cell subscription for `subscribeCellById(elementId, cb)` |
| `data-univer-range-subscribe` | range to callback | Declares a rectangular-range subscription for `subscribeRangeById(elementId, cb)` |

One binding attribute per element; no nesting inside a text binding; none on metadata, `script`,
`style`, or void elements.

`cell-model` controls:

| Control | Value | Submits on |
| --- | --- | --- |
| `input` (text or default), `textarea`, single `select` | string | `change` |
| `input type="number"` | finite number | `change` |
| `input type="range"` | finite number | throttled `input` (about 100 ms), final `change` |
| `input type="checkbox"` | boolean | `change` |

Controls start disabled until data arrives. An empty number field stays a draft; it never writes
zero or clears the cell. Remote updates do not overwrite an active draft. Native `min`, `max`,
`step`, `disabled`, and `readonly` are honored.

Minimal page (ids illustrative; `B2` numeric, `B5` a formula):

```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Budget</title></head>
<body>
  <label>Income <input type="number" min="0" step="1"
    data-univer-cell-model="my-book:my-sheet:B2"></label>
  <p>Balance: <span data-univer-cell-text="my-book:my-sheet:B5">Loading...</span></p>
  <pre id="rows" data-univer-range-subscribe="my-book:my-sheet:A2:C4"></pre>
  <script>
    window.univerBinding.subscribeRangeById(
      "rows",
      ({ value }) => { document.getElementById("rows").textContent = JSON.stringify(value); },
    ).catch(console.error);
  </script>
</body></html>
```

## `window.univerBinding`

Created before author scripts run (type `BindingEngineClient` from `@univerkit/html-view-renderer`).
Every method returns a promise; invalid references, authorization failures, and failed loads reject.

| Method | Notes |
| --- | --- |
| `subscribeCellById(elementId, cb)` / `subscribeRangeById(elementId, cb)` | Binds a callback to an element carrying `data-univer-*-subscribe`. Delivers current state before resolving to a disposable, then updates on value changes |
| `getCellState(ref)` / `getRangeState(ref)` | One-shot reads for button handlers and validation |
| `setCellValue(ref, value)` | Scalar write; resolves when the local write is issued |
| `insertRowsWithValues(params)` | Inserts rows and fills values in one operation |
| `getCollaborationStatus(unitId)` / `subscribeCollaborationStatus(unitId, cb)` | Sync state |
| `flush()` | Submits control drafts, drains writes, waits for server acknowledgement |

JavaScript references use raw (unencoded) ids and zero-based indexes: `{ unitId, sheetId, row, col }`
for a cell and `{ unitId, sheetId, range: { startRow, endRow, startColumn, endColumn } }` for a
range (inclusive). Cell state is `{ value }`; range state is `{ value }` holding a 2D array. `value`
is a string, number, boolean, or `null`. Formulas read as their calculated result; empty and missing
cells read `null`.

Writes are scalar only: string, finite number, or boolean. Strings stay literal (`"=SUM(A1)"` is
text, not a formula), `null` is rejected so a cell cannot be cleared, and a write replaces any
existing formula or rich text. Dispose subscriptions on `pagehide`; the runtime also cancels the
rest when the page closes.

## Host side

Import `renderHtmlView` from the root `@univerkit/html-view-renderer` entrypoint. The SDK embeds the
iframe runtime and manages the handshake, Shadow DOM container, messaging, Engine lifecycle, and
built-in binding Inspector.

```ts
import { BindingEngine } from "@univerkit/binding-engine";
import { renderHtmlView } from "@univerkit/html-view-renderer";
import { BrowserCollaborationSocketService } from "@univerjs-pro/collaboration-client-ui";

const view = renderHtmlView({
  container,
  html,
  locale: "en-US", // optional: "en-US" | "zh-CN"
  policy: {
    allowedOrigins: [], // external origins for scripts/styles/fetch
    mediaSources: [],   // optional image/audio/video URLs or path prefixes
  },
  async loadEngine(unitId, signal) {
    await authorizeUnit(unitId, signal); // yours: application access check
    signal.throwIfAborted();
    const engine = new BindingEngine({
      unitId,
      collaborationClientConfig: {
        socketService: BrowserCollaborationSocketService,
        snapshotServerUrl: "/universer-api/snapshot",
        collabSubmitChangesetUrl: "/universer-api/comb",
        collabWebSocketUrl: `${location.protocol === "https:" ? "wss:" : "ws:"}//${location.host}/universer-api/comb/connect`,
        wsSessionTicketUrl: "/universer-api/user/session-ticket",
        authzUrl: "/universer-api/authz",
      },
    });
    const abort = () => engine.dispose();
    signal.addEventListener("abort", abort, { once: true });
    try {
      await engine.load();
      signal.throwIfAborted();
      return engine;
    } catch (error) {
      engine.dispose();
      throw error;
    } finally {
      signal.removeEventListener("abort", abort);
    }
  },
  onError: (error) => console.error(error),
});

await view.ready;
```

Size `container` in the host application and retain `view`. Your app must establish the user session
before loading; pass a custom `createUniver` factory to `BindingEngine` when wiring licenses or
extra Sheet plugins.

- **Save and continue:** `await view.flush()` submits control drafts and waits for server
  acknowledgement.
- **Leave safely:** `await view.prepareToLeave()` pauses editing and saves; call `view.resume()` if
  navigation is canceled. On save failure, keep the page open and let the user retry.
- **Track state:** `view.subscribe((state) => ...)` exposes `phase`, `inspecting`, `pending`
  (`drafts`, `writes`, `confirmation`), and per-Unit `sources`.
- **Inspect bindings:** `view.inspect.open({ loadMetadata? })` / `view.inspect.close()` toggles the
  built-in binding Inspector panel and overlays.
- **Cleanup:** `view.dispose()` releases connections, owned Engines, and the SDK root without
  implicit saving.

## Security boundary

| Layer | Mechanism |
| --- | --- |
| Isolation | iframe `sandbox="allow-scripts"` without same-origin: no access to host DOM, cookies, credentials, or Univer instances |
| Network | CSP limits external origins to `policy.allowedOrigins` (and media elements to `policy.mediaSources`); neither grants workbook access |
| Credentials | Never enter the iframe; the page cannot replace collaboration config or issue arbitrary commands |

- Declared references are not an access list. Page JavaScript can request Units it never declared,
  so authorize every Unit twice: in `loadEngine` on the host and in the Server SDK on every read
  and write.
- Treat AI-generated or user-authored HTML as untrusted, and keep `allowedOrigins` and
  `mediaSources` minimal and exact.
- Never loosen the sandbox to fix a load error. Check IDs, cell types, session, routes, and CSP
  console errors.

## Charts and limits

Draw charts with inline SVG or canvas fed by `data-univer-range-subscribe` + `subscribeRangeById`.
External scripts and requests are blocked by the page CSP unless their origin is in `allowedOrigins`;
bundle chart libraries or verify CDN access under your CSP.

- Coordinates are fixed: references do not follow row or column inserts and deletes. No named ranges.
- Writes are scalar: no formulas, no clearing (`null` is rejected). Read-then-write is not atomic
  across collaborators.
- No `select multiple`; only the input types listed above.
- One engine per Unit per host; each Sheet UI editor needs its own JS environment.
- Current binding packages cover Sheet only.

## AI-generated views

Generation is an application concern. Give the model the real Unit and Sheet ids, a header row and
sample values, and the rules in this file; validate output with `parseHtmlView` before saving and
open it in a test view against a scratch Unit. Call the LLM from your server; the key stays
server-side.

## Reference

- Open-source repository and runnable example: [`dream-num/univerkit`](https://github.com/dream-num/univerkit)
  (`examples/html-data-binding-basic`).
- Installed packages: each ships `README.md` and `docs/` (`render.md`, `integration.md`,
  `javascript-api.md`, `binding-inspection.md`) inside `node_modules`.
- Build the backend from the Server SDK examples ([server-sdk.md](server-sdk.md)): it needs real
  authentication and authorization, not a fixed user or an always-allow permission query.
