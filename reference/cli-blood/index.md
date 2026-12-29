# Using modelhike-cli with Blood

This guide collects the Blood-specific integration and development workflow for `modelhike-cli`. If you only need the command-line interface, start with the [README](https://github.com/modelhike/modelhike-cli/blob/main/README.md) and the [CLI reference](/reference/cli/index.md).

## Package setup

`modelhike-cli` depends on the canonical `modelhike` and `modelhike-blueprints` repositories. Add it with:

```sh
blood pkg add github:modelhike/modelhike-cli@v0.5.1 --name modelhike_cli --caps=Env,Fs,Process,Stdio --allow-ffi
```

Or declare it directly in `package.blood`:

```text
Package {
    name: "your_app"
    deps: [
        Dep { name: "modelhike_cli", source: .Git { url: "https://github.com/modelhike/modelhike-cli.git", tag: "v0.5.1" }, caps: [.Env, .Fs, .Process, .Stdio], allow_ffi: true }
    ]
    grants: [
        Grant { via: ["modelhike_cli", "modelhike"], caps: [.Env, .Fs, .Process], allow_ffi: true }
        Grant { via: ["modelhike_cli", "modelhike_blueprints"], caps: [.Env, .Fs, .Process], allow_ffi: true, allow_callbacks: ["pg_api_version", "pg_run"] }
    ]
}
```

Then run `blood pkg lock`. The package's own manifest consumes `modelhike` from its canonical Git repository at `v0.5.0` and `modelhike_blueprints` at `v0.5.1`. Blood requires `.Env`, `.Fs`, `.Process`, and `.Stdio` on the direct edge because the CLI reads files and environment variables, launches browser/process operations, and writes structured output. It also requires explicit FFI authority because the CLI and playground server use native OS services. The transitive grants approve the dependency-chain capabilities, FFI use, and the `modelhike_blueprints` `pg_api_version`/`pg_run` playground callback exports; `modelhike v0.5.0` no longer exports the old playground ABI. The repository name uses hyphens while the Blood package name uses an underscore, so `blood pkg add` needs `--name modelhike_cli`; the transitive `Grant` entries must already be present in the root manifest when using the add command.

## Embed `ModelHikeEngine` in Blood code

Run this example from the CLI package root, or copy the bundled [HelpDesk model](https://github.com/modelhike/modelhike-cli/blob/main/examples/helpdesk/helpdesk.modelhike) into the same relative path in your project.

```blood
let engine = modelhike_cli.ModelHikeEngine.new(.None)

let validation = engine.validate(modelhike_cli.ModelInput.File("examples/helpdesk/helpdesk.modelhike"))?
assert validation.valid

let preview = engine.dry_run(
    modelhike_cli.ModelInput.File("examples/helpdesk/helpdesk.modelhike"),
    .None,                       // blueprint override
    ["HelpDesk"].to_vec(),        // containers (empty = all)
    Vec.new<str>(),              // system views
)?
for file in preview.files {
    std.sys.Stdio.eprintln("${file.path} (${file.content.len()} bytes)")
}
```

`ModelInput.Content(text)` accepts in-memory model text directly — no filesystem touchpoints beyond resolution. The full library surface is documented in the [Engine API reference](/reference/engine/index.md).

## Build & verification

```sh
blood check
blood lint modelhike_cli
BLOOD_NO_VERDICT_CACHE=1 blood test

# refresh the embedded package version from package.blood after a version change
blood run modelhike_cli.versioning.main

blood build modelhike_cli.main -o bin/modelhike

# after rebuilding the modelhike_blueprints WASM artifact or editing web assets
# (from this package directory; point at the built artifact; web assets come
# from ../modelhike-blueprints and fixtures from ../modelhike):
MODELHIKE_PLAYGROUND_WASM=<path-to-modelhike_playground.wasm> blood run modelhike_cli.embedding.main
```

`src/cli/cli_tests.blood` exercises argument parsing, help output, usage errors, and exit codes through the `cli_dispatch` surface; `src/kit/kit_tests.blood` covers engine behavior end-to-end in memory; `src/wasm_playground/wasm_playground_tests.blood` tests the HTTP codec and every route without a live socket; `src/wasm_playground/embedded_tests.blood` (generated) pins the embedded asset digests and lengths.
