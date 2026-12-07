# Binding SDK

Plain HTML/CSS/JS pages bound to live Univer Sheet data through `data-univer-*` attributes. Pages
run in a sandboxed iframe while a host application connects them to a [Server SDK](server-sdk.md)
collaboration backend.

Source of truth: open-source [`dream-num/univerkit`](https://github.com/dream-num/univerkit)
(Apache-2.0; packages depending on Univer Pro follow Univer license terms) and each installed
package's `README.md` / `docs/`. Read the upstream docs below before writing code rather than
relying on memory.

## Packages

| Package | Role | Authoritative docs |
| --- | --- | --- |
| `@univerkit/html-view` | Node/browser parser & validator (`parseHtmlView`, `getHtmlViewUnitIds`, reference helpers); executes nothing | [README](https://github.com/dream-num/univerkit/blob/main/packages/html-view/README.md) |
| `@univerkit/html-view-renderer` | Browser host (`renderHtmlView`, root entrypoint only; embeds the iframe runtime and built-in Inspector — no Vite plugin or `/render` subpath) | [README](https://github.com/dream-num/univerkit/blob/main/packages/html-view-renderer/README.md) · [render API](https://github.com/dream-num/univerkit/blob/main/packages/html-view-renderer/docs/render.md) · [integration](https://github.com/dream-num/univerkit/blob/main/packages/html-view-renderer/docs/integration.md) |
| `@univerkit/binding-engine` | Headless engine, one instance per Sheet Unit (reads, writes, subscriptions, collaboration lifecycle) | [README](https://github.com/dream-num/univerkit/blob/main/packages/binding-engine/README.md) |

```bash
npm install --save-exact @univerkit/binding-engine@<tag> @univerkit/html-view@<tag> @univerkit/html-view-renderer@<tag>
```

Pin all three to one exact release and match their declared Univer `peerDependencies` range. Browser
hosts also need `@univerjs-pro/collaboration-client`, `@univerjs-pro/collaboration-client-ui`
(`BrowserCollaborationSocketService`), and `@univerjs-pro/license` (required peer; key optional).
For registry setup and tag selection, see [versions-and-license.md](versions-and-license.md).

## Start from the upstream docs and example

| Topic | Where to read |
| --- | --- |
| Runnable end-to-end example | [`examples/html-data-binding-basic`](https://github.com/dream-num/univerkit/tree/main/examples/html-data-binding-basic) |
| HTML binding attributes, supported controls, cell/range syntax | [`packages/html-view/README.md`](https://github.com/dream-num/univerkit/blob/main/packages/html-view/README.md) |
| Complete host wiring (`renderHtmlView` + `BindingEngine`) | [`packages/html-view-renderer/docs/integration.md`](https://github.com/dream-num/univerkit/blob/main/packages/html-view-renderer/docs/integration.md) |
| View lifecycle (`ready`, `flush`, `prepareToLeave`, `resume`, `dispose`), `policy`, state | [`packages/html-view-renderer/docs/render.md`](https://github.com/dream-num/univerkit/blob/main/packages/html-view-renderer/docs/render.md) |
| Page `window.univerBinding` JS API (`subscribe*ById`, `setCellValue`, `insertRowsWithValues`, `flush`) | [`packages/html-view-renderer/docs/javascript-api.md`](https://github.com/dream-num/univerkit/blob/main/packages/html-view-renderer/docs/javascript-api.md) |
| Built-in binding Inspector (`view.inspect.open`) | [`packages/html-view-renderer/docs/binding-inspection.md`](https://github.com/dream-num/univerkit/blob/main/packages/html-view-renderer/docs/binding-inspection.md) |
| Backend collaboration, auth, and permissions | [server-sdk.md](server-sdk.md) |

Every package ships the same `README.md` and `docs/` inside `node_modules/@univerkit/*` matching
the installed version.

## Architecture and security invariants

- **Collaboration backend required:** this SDK does not provide the server. Build the backend from
  [server-sdk.md](server-sdk.md) (`quick-start` + `permissions`), establish a real user session
  before loading, and create Units via `createUnitFromData()`. A page opened directly as a local
  file has no `window.univerBinding`.
- **Two-layer authorization:** declared HTML references are not an access list — page scripts can
  request arbitrary Unit IDs. Authorize every Unit both in `loadEngine(unitId, signal)` on the host
  and in Server SDK middleware on every read and write.
- **Sandbox and CSP:** keep iframe `sandbox="allow-scripts"` without `allow-same-origin` — never
  loosen the sandbox to fix a load error. Credentials never enter the iframe. Keep
  `policy.allowedOrigins` and `policy.mediaSources` minimal and exact; treat AI-generated or
  user-authored HTML as untrusted.
- **Separate JS environments:** a UI Sheet editor and the headless `BindingEngine` must run in
  separate JS environments (for example separate pages or iframes). One engine per Unit per host.
- **Separate write from save:** a resolved write only means the local edit ran. Call
  `await view.flush()` to wait for server acknowledgement, or `await view.prepareToLeave()` before
  navigation (`view.resume()` if canceled); `view.dispose()` never saves implicitly.

## Key limits and AI-generated views

- **Sheet only, fixed coordinates:** references (`unitId:sheetId:A1` / `unitId:sheetId:A1:B10`) use
  stable IDs (not tab names) and do not shift when rows or columns are inserted or deleted. No named
  ranges.
- **Scalar writes only:** string, finite number, or boolean (`null` is rejected); writes replace
  existing formulas or rich text, so bind only input cells.
- **AI-generated pages:** generation belongs in the application (keep LLM calls and keys
  server-side). Pass real Unit/Sheet IDs, headers, and sample rows to the model, validate output
  with `parseHtmlView()` before saving, and test against a scratch Unit.
