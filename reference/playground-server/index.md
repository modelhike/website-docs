# WASM Playground & DevTester

The two supporting subsystems of `modelhike-cli`: the offline localhost browser playground (`src/wasm_playground/`) and the end-to-end smoke runner (`devtester/`).

---

## WASM Playground Server

### Architecture

The playground is a fully offline, self-contained HTTP/1.1 server bound to `127.0.0.1`. It is a local dev tool — iterative, one connection at a time, no threads, no TLS, no network access beyond the loopback bind:

```text
modelhike wasm-playground
        │
        ▼
WasmPlaygroundServer.serve            (server.blood — socket accept loop, std.os.Libc)
        │
        ▼
WasmPlaygroundRouter.route            (router.blood — pure request → response mapping)
        │
        ├── wasm_web_index_html()     (web_assets_embedded.blood — GENERATED)
        ├── wasm_web_worker_js()      (web_assets_embedded.blood — GENERATED)
        ├── wasm_web_fixtures()       (web_assets_embedded.blood — GENERATED)
        └── wasm bytes                (wasm_assets_embedded.blood — GENERATED, or overridden)
```

The browser page (`index.html`) drives a Web Worker (`worker.js`) that instantiates the WASM module once and answers versioned requests; the compute core is `modelhike-blueprints`' offline playground bridge (`modelhike-blueprints/src/wasm/playground.blood`), wrapped by `modelhike-blueprints/src/wasm/blueprints_playground.blood` and documented in the [modelhike-blueprints WASM guide](/reference/wasm/index.md). No network, no filesystem, no telemetry leaves the loopback server. The UI has Verify, Simulate, Model, Spec & Code, and API views; the API view calls the worker’s `api` method to run the generated `playground-mock-backend-js` app against an in-memory store.

### HTTP codec (`http.blood`)

```blood
pub struct HttpRequest { pub method: str, pub path: str, pub query: str, pub body: Vec<u8> }
pub struct HttpResponse { pub status: u16, pub content_type: str, pub body: Vec<u8> }

pub fn HttpResponse.new(status: u16, content_type: str, move body: Vec<u8>) -> HttpResponse
pub fn HttpResponse.ok_json(json: str) -> HttpResponse       // 200 application/json; charset=utf-8
pub fn HttpResponse.ok_html(html: str) -> HttpResponse       // 200 text/html; charset=utf-8
pub fn HttpResponse.ok_js(js: str) -> HttpResponse           // 200 application/javascript; charset=utf-8
pub fn HttpResponse.ok_bytes(content_type: str, move bytes: Vec<u8>) -> HttpResponse
pub fn HttpResponse.not_found() -> HttpResponse              // 404 text/plain, body "Not Found"
pub fn http_parse_request(bytes: [u8]) -> Option<HttpRequest>
pub fn http_status_text(status: u16) -> str                  // 200/400/404/500 named, else "Status"
pub fn http_serialize_response(r: HttpResponse, omit_body: bool) -> Vec<u8>
```

Parsing splits at the first `\r\n\r\n`, reads the request line, extracts `Content-Length`, and splits the target into `path`/`query` at `?`. Incomplete or malformed buffers return `.None`. Responses always carry `Content-Length`, `Connection: close`, and `Cache-Control: no-store`; for HEAD requests (`omit_body`) the `Content-Length` header still reflects the true body length but no body bytes are written (RFC 9110).

The socket read loop caps a single request at **1 MiB** (`1024 * 1024` bytes) — anything larger is dropped without a response — and reads in 8192-byte chunks, calling `http_parse_request` once per chunk until the request parses. The server therefore parses each request once and uses `std.os.send_all` for the response.

### Router (`router.blood`)

```blood
pub struct WasmPlaygroundRouter {
    pub wasm_bytes: Vec<u8>,
    pub custom_fixture_name: Option<str>,
    pub custom_fixture_content: Option<str>,
}

pub fn WasmPlaygroundRouter.new(move wasm_bytes: Vec<u8>) -> WasmPlaygroundRouter
pub fn WasmPlaygroundRouter.with_custom_fixture(move r, name: str, content: str) -> WasmPlaygroundRouter
pub fn WasmPlaygroundRouter.fixtures_json(r) -> str
pub fn WasmPlaygroundRouter.route(r, req: HttpRequest) -> HttpResponse
```

The router is a pure function of the request, so `wasm_playground_tests.blood` exercises every route without a live socket. Only `GET` and `HEAD` are served — anything else is `404`.

| Route                        | Response                                                                                                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/`                          | `index.html` (`text/html; charset=utf-8`)                                                                                                                                            |
| `/worker.js`                 | the playground Web Worker (`application/javascript; charset=utf-8`)                                                                                                                  |
| `/modelhike_playground.wasm` | the WASM binary (`application/wasm`)                                                                                                                                                 |
| `/api/fixtures`              | JSON array of `{ "name": ..., "content": ... }` fixture entries (encoded with `std.Json`) — custom fixture first (when `--input` was given), then the embedded verification fixtures |
| `/api/health`                | `{"status":"ok","mode":"wasm-playground"}`                                                                                                                                           |
| anything else                | `404`                                                                                                                                                                                |

### Server (`server.blood`)

```blood
pub struct WasmPlaygroundServer { pub router: WasmPlaygroundRouter, pub port: u16 }
pub fn WasmPlaygroundServer.serve(move s, open_browser: bool) -> u8
    needs { std.os.Libc, std.sys.Stdio, std.sys.Process }

pub fn BrowserLauncher.open(url: str) -> bool needs { std.sys.Process }
```

`serve` binds `127.0.0.1:<port>` (default **4801**), prints `WASM Playground running at http://127.0.0.1:<port>` before accepting, and loops forever until killed. Bind failure prints `wasm-playground: cannot bind 127.0.0.1:<port>` to stderr and returns `1`. `BrowserLauncher.open` tries `open` (macOS) first, then `xdg-open`; when both fail it prints `wasm-playground: could not open a browser; visit <url>` and serving continues. `--no-open` suppresses the launch and prints `(--no-open) visit <url>` instead. CLI-side failures: unreadable `--wasm`/`--input` files exit `64`; a missing or truncated WASM binary (fewer than 8 bytes) prints the rebuild hint and exits `2`.

### The Web Worker protocol

`worker.js` (authored in the `modelhike-blueprints` package's `src/wasm/web/` directory and embedded here) implements the versioned browser protocol: `PROTOCOL_VERSION = 1`, `MAX_INPUT_BYTES` = 256 KiB, `MAX_OUTPUT_BYTES` = 4 MiB, `DEFAULT_BUDGET_MS` = 2000 ms (per-request budgets capped at 10000 ms). Worker methods: `init`, `parse`, `inspect` (aliased to `parse`), `explain`, `verify`, `step`, `replay` (aliased to `step`), `blueprint`, `blueprint-file`, `api`, `cancel`. Responses carry `requestId` and one of `ok` / `error` / `timeout` / `cancelled` statuses; superseded responses are dropped when a newer request arrives, and the module also exports a CommonJS harness for Node smoke testing. `blueprint` returns generated file metadata and the tree; `blueprint-file` fetches one file’s content on demand; `api` runs the generated `playground-mock-backend-js` `app.js` in the worker’s native JavaScript engine with a simulated in-memory store and direct `handle(request)` calls. The full wire-level detail lives in the [modelhike-blueprints WASM guide](/reference/wasm/index.md).

### Asset embedding and overrides

`tools/embed_wasm_web.blood` deterministically regenerates the two `*_embedded.blood` files and `embedded_tests.blood` when run from the package directory with `blood run modelhike_cli.embedding.main`:

- `web_assets_embedded.blood` — `wasm_web_index_html()`, `wasm_web_worker_js()`, and `wasm_web_fixtures()` embedding the three verification fixtures (`leave`, `inventory`, `order_payment`) as `(name, content)` pairs.
- `wasm_assets_embedded.blood` — `wasm_playground_wasm_base64()` (the binary chunked into base64 string pushes) and `wasm_playground_wasm_bytes()`, which decodes it once at startup.
- `embedded_tests.blood` — generated digest/length pins for `index.html`, `worker.js`, the three fixtures, and the embedded base64 WASM string.

Blood string escaping in the generator doubles literal `$` characters (`$$`) so template interpolation syntax survives embedding.

**Build workflow:** build the full playground binary from the `modelhike-blueprints` package (`blood build modelhike_blueprints.blueprints_playground --target wasm32-unknown-unknown --emit cdylib -o modelhike_playground.wasm`), set `MODELHIKE_PLAYGROUND_WASM` to that artifact path, run `blood run modelhike_cli.embedding.main` from this package directory, then rebuild the CLI. The tool reads web assets from `../modelhike-blueprints` by default and verification fixtures from `../modelhike`; set `MODELHIKE_BLUEPRINTS_SRC_DIR` or `MODELHIKE_SRC_DIR` when those source packages are elsewhere. The tool exits with an error when `MODELHIKE_PLAYGROUND_WASM` is missing or does not point at a readable artifact.

**Runtime override precedence** for the binary actually served:

1. `--wasm <path>` — explicit flag, wins over everything;
1. `MODELHIKE_WASM` environment variable — checked inside `wasm_playground_wasm_bytes()`;
1. the embedded copy compiled into the binary.

This makes iterating on the playground core a build-and-serve loop with no re-embedding: `MODELHIKE_WASM=modelhike_playground.wasm modelhike wasm-playground`.

---

## DevTester (`devtester/`)

The local end-to-end smoke runner. It exercises `ModelHikeEngine` exactly the way the CLI subcommands do — `list_blueprints` → `validate` → `explain` → `preflight` → `dry_run` (or `generate` when persisting) — against either `--input` or the built-in inline Registry Management model (`modelhike.CoreDevTester` registry text). Console output only.

### API

```blood
@derive(Copy)
pub struct CliDevReport {
    pub blueprints: u64,
    pub valid: bool,
    pub validate_diagnostics: u64,
    pub explain_containers: u64,
    pub explain_entities: u64,
    pub preflight_ready: bool,
    pub generated_files: u64,
    pub generation_diagnostics: u64,
    pub persisted: bool,
}

pub fn CliDevTester.run(e: ModelHikeEngine, move input: ModelInput, blueprint: str, container: str, output: Option<str>) -> CliDevReport
    needs { std.sys.Env, std.sys.Fs } fails { std.sys.IoError, std.Malformed }

pub fn clidev_run(args: DevtesterArgs) -> u8 needs { std.sys.Env, std.sys.Fs, std.sys.Stdio }

pub fn CliDevReport.format_human(r: CliDevReport) -> str
pub fn CliDevReport.format_json(r: CliDevReport) -> str
```

`DevtesterArgs` derives `cli.Command` and is shared by the `modelhike devtester` subcommand and the standalone entrypoint. `CliDevReport` derives `std.Json`; `format_json` is `std.json.encode(r)` and emits one compact object with keys `blueprints`, `valid`, `validateDiagnostics`, `explainContainers`, `explainEntities`, `preflightReady`, `generatedFiles`, `generationDiagnostics`, `persisted`.

### Flags

`clidev_run` is shared by the `modelhike devtester` subcommand and the standalone `devtester/entry.blood` entrypoint (`blood run modelhike_cli.devtester.main` — the nested namespace exists because runtime entry wiring requires the function name `main`):

| Flag                     | Default                                   | Meaning                                                           |
| ------------------------ | ----------------------------------------- | ----------------------------------------------------------------- |
| `--input <path>`         | built-in inline Registry Management model | model file, or `-` for stdin (read with a 1 MiB cap, lossy UTF-8) |
| `--blueprint <name|all>` | `api-nestjs-monorepo`                     | one blueprint, or `all` to smoke every blueprint the engine lists |
| `--container <name>`     | `APIs`                                    | target container passed to generation                             |
| `--output <dir>`         | unset                                     | persist via `generate` instead of the `dry_run` preview           |
| `--blueprints <dir>`     | unset                                     | local blueprint overlay root                                      |
| `--format <fmt>`         | `human`                                   | `json` switches output to the machine-readable report             |

For `--blueprint all`, each blueprint prints its own `blueprint '<name>'` header followed by the report.

### Exit codes

| Code | Meaning                                                               |
| ---- | --------------------------------------------------------------------- |
| `0`  | clean run — no generation diagnostics                                 |
| `1`  | generation diagnostics were produced (or stdin could not be read)     |
| `2`  | the engine run itself failed (I/O or malformed input inside the flow) |
