# ModelHike Engine API Reference

Complete reference for the reusable engine library in `src/kit/`, verified against `src/kit/input.blood`, `src/kit/engine.blood`, and `src/kit/results.blood`. The `modelhike` CLI binary is a thin shell over this library — every behavior documented here is exactly what the subcommands produce.

---

## `ModelInput` (`src/kit/input.blood`)

```blood
pub enum ModelInput {
    Content(str),    // in-memory .modelhike DSL text (stdin / programmatic)
    File(str),       // path to a single .modelhike file
    Directory(str),  // path to a directory of .modelhike files
}

pub fn ModelInput.resolve(input: ModelInput) -> modelhike.LoadedInput
    needs { std.sys.Fs } fails { std.sys.IoError, std.Malformed }

pub fn ModelInput.read_stdin() -> ModelInput
    needs { std.sys.Stdio } fails { std.sys.IoError }
```

`resolve` semantics:

- `.Content` — loaded as one inline domain model with identifier `stdin.modelhike`.
- `.File` / `.Directory` — resolved through `modelhike.InputResolver.load_file_or_directory`, which discovers adjacent `common.modelhike` and `main.tconfig` support files; domain-file identifiers are then **rebased to basenames** so diagnostics report `helpdesk.modelhike` rather than absolute paths.
- `read_stdin` drains stdin into `.Content` with a 64 MiB cap (lossy UTF-8 at this layer; the CLI performs its own strict UTF-8 validation before constructing the input).

---

## `ModelHikeEngine` (`src/kit/engine.blood`)

```blood
pub struct ModelHikeEngine {
    pub blueprints_path: Option<str>,
}
pub fn ModelHikeEngine.new(blueprints_path: Option<str>) -> ModelHikeEngine
```

Stateless value type — create one per invocation. `blueprints_path` is the local blueprint overlay root (the CLI passes `--blueprints`).

### Blueprint overlay resolution

Every blueprint-consuming method builds a `modelhike.BlueprintAggregator` the same way:

1. Register the five embedded official bundles from `modelhike_blueprints.OfficialBlueprintFinder`.
1. Add one overlay root, resolved in order: `blueprints_path` (when present and non-empty) → `MODELHIKE_BLUEPRINTS` environment variable (when present and non-empty). The explicit path wins; there is no merging of the two.
1. Roots that do not exist or are not directories are silently ignored. Local blueprint directories shadow embedded blueprints of the same name; `names()` is the sorted union.

### Method reference

All methods take `move input: ModelInput` as their first argument after the engine. Effects and failure clauses are exact.

#### `validate`

```blood
pub fn ModelHikeEngine.validate(e, move input) -> ValidationResult
    needs { std.sys.Fs, std.sys.Env } fails { std.sys.IoError, std.Malformed }
```

Load → parse → hydrate → annotation processing → `ValidateModelsPass`. Returns sorted, deduplicated diagnostics; `valid` is true when no error-severity diagnostic exists. A hydration-level failure (container with no resolvable modules) collapses to a single `pipelineFailed` error diagnostic. A directory input without domain `.modelhike` files yields a single `noModelFiles("<absolute-path>")` error diagnostic.

#### `explain`

```blood
pub fn ModelHikeEngine.explain(e, move input) -> ExplanationResult
    needs { std.sys.Fs, std.sys.Env } fails { std.sys.IoError, std.Malformed }
```

Load → hydrate only. Maps the arena into the `ContainerSummary`/`ModuleSummary`/`EntitySummary` tree — modules resolve per container, submodules recurse, entities and DTOs both become `EntitySummary` objects with their artifact-kind string. Type names use the canonical object-string spellings for object-shaped types (`Ref@Target.field`, `Reference@A,B`, `ExtendedReference@...`, `CodedValue`) and display spellings for primitives (`String`, `Int`, `Id`, ...); API names derive from the API type (`add<Entity>`, `list<Entities>`, `get<Entity>ById`, `update<Entity>`, `delete<Entity>`, or the declared custom name).

#### `inspect`

```blood
pub fn ModelHikeEngine.inspect(e, move input, entity_name: str) -> InspectionResult
    needs { std.sys.Fs, std.sys.Env } fails { std.sys.IoError, std.Malformed }
```

Entity detail for one name plus snapshot-derived reverse references and `generatedArtifacts` (`<apiType>: <apiName>` per API). Unknown names yield `entity: .None` and an error diagnostic — they are not exceptions.

#### `what_depends_on`

```blood
pub fn ModelHikeEngine.what_depends_on(e, move input, entity_name: str, change: Option<str>, new_name: Option<str>) -> DependencyResult
    needs { std.sys.Fs, std.sys.Env } fails { std.sys.IoError, std.Malformed }
```

Reverse-dependency analysis over the **live** model objects. The walker scopes entities/DTOs by each container's module tree (recursing into submodules — objects unreachable from any container are *not* reported) and detects:

- property types referencing the entity, including `Ref@`, `Reference@A,B` multi-references, `ExtendedReference@`, and field-qualified spellings (`Ref@Order.id` matches `Order`);
- applied constraints (`reference_kind: "appliedConstraint"`) and default expressions (`"defaultExpression"`) on properties;
- method parameter types (`"methodParamType"`) and, in the snapshot path, return types;
- module-level named constraints and expressions, tags, and annotations.

`change: .Some("rename")` or `.Some("remove")` adds one `BreakingChange` per dependent with a concrete fix hint; rename without `new_name` renders `???` in the hint.

#### `list_types`

```blood
pub fn ModelHikeEngine.list_types(e, move input) -> TypeListResult
    needs { std.sys.Fs, std.sys.Env } fails { std.sys.IoError, std.Malformed }
```

Flattens the explain tree into `TypeListItem` rows sorted by `container|module|name`.

#### `fix`

```blood
pub fn ModelHikeEngine.fix(e, move input, codes: Vec<str>) -> FixResult
    needs { std.sys.Fs } fails { std.sys.IoError, std.Malformed }
```

Auto-repair over the original source text. Directory inputs are rejected with an error diagnostic (`fix command requires single file or stdin input, not directory`). `codes` empty = attempt all fixable diagnostics; otherwise only diagnostics whose code is in the list. Fixable today:

| Code   | Repair                                                                                                                                                                                                                                                                         |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `W301` | Replace the unresolved type token with the first `didYouMean` replacement (falling back to a single-option `availableOptions` suggestion). The token is extracted after `@` and cut at `.`, so `Ref@Custmer.id` rewrites to `Ref@Customer.id` with prefix and field untouched. |
| `E618` | Insert a blank line before the reported line when the message asks for one.                                                                                                                                                                                                    |

Edits apply in reverse line order so positions stay stable. `fixed` is true only when at least one fix applied *and* nothing unfixable remained; `model` always carries the (possibly unmodified) source text.

#### `preflight`

```blood
pub fn ModelHikeEngine.preflight(e, move input, blueprint: Option<str>) -> PreflightResult
    needs { std.sys.Fs, std.sys.Env } fails { std.sys.IoError, std.Malformed }
```

Runs `validate` plus blueprint availability checks. Checks in order: `syntax_valid`, `types_resolved` (W301), `references_resolved` (W302), `no_duplicates` (W304/W305/W306 — status `warn` rather than `fail`), `modules_resolved` (W303), `blueprints_available`, `blueprints_assigned`. The last check either validates the `blueprint` override or resolves the input through the same loader used by validation and scans every loaded domain source for inline container-header `#blueprint(name)` tags. The scan uses the DSL metadata parser, so header attributes, quoted names, and inline descriptions do not become part of the container name; `.Content`, `.File`, and `.Directory` inputs are all supported. `ready` is true when no check has status `fail`.

#### `list_blueprints`

```blood
pub fn ModelHikeEngine.list_blueprints(e) -> BlueprintListResult
    needs { std.sys.Env, std.sys.Fs } fails { std.sys.IoError }
```

Embedded official names plus overlay directory names, deduplicated, sorted alphabetically. Always succeeds when the filesystem is readable.

#### `dsl_schema_markdown`

```blood
pub fn ModelHikeEngine.dsl_schema_markdown(_e) -> DslMarkdownSchemaResult
```

Pure — returns the three bundled canonical DSL documents (`modelhike.DslSchema.bundled()`).

#### `generate_with_persist` / `generate` / `dry_run`

```blood
pub fn ModelHikeEngine.generate_with_persist(e, move input, blueprint: Option<str>, containers: Vec<str>, system_views: Vec<str>, output_path: Option<str>, persist: bool) -> GenerationResult
    needs { std.sys.Env, std.sys.Fs } fails { std.sys.IoError, std.Malformed }
pub fn ModelHikeEngine.generate(e, move input, blueprint, containers, system_views, output_path) -> GenerationResult  // persist: true
pub fn ModelHikeEngine.dry_run(e, move input, blueprint, containers, system_views) -> GenerationResult              // persist: false
```

Target validation order, each producing a single error diagnostic result with no files:

1. `conflictingGenerationTargetKinds` — containers and system views combined.
1. `blueprintOverrideRequiresTarget` — `--blueprint` without any explicit target.
1. `unsupportedGenerationTargetKind("system views")` — any system-view targeting.
1. `noModelFiles("<absolute-path>")` — directory input without domain files.

Then: error-severity validation diagnostics short-circuit before render. Otherwise each selected container (all containers when `containers` is empty; exact, display-name, or normalized matching) renders through `GenerateCodePass.render_container`. Blueprint resolution per container: the override, else the `#blueprint(name)` tag, else `W307`. Unknown blueprint names produce an `E502` lookup-failure diagnostic with available-blueprint suggestions; a bundle without `main.ss` produces `E101`. A `fatal-error` abort in one container stops later containers. When `persist` is true the merged plan is written through `modelhike.Publisher` (atomic, path-validated); publish failure appends `Generation output could not be persisted safely.` and empties the artifact list. Any error-severity diagnostic in the final plan empties `files`/`tree` in the result — matching the CLI's generation exit-code rule.

`output_directory` in the result is the **resolved absolute** output path for `generate` (default `modelhike-output`), `.None` for dry runs.

#### `generate_inline`

```blood
pub fn ModelHikeEngine.generate_inline(e, move input, inline_json: str, containers: Vec<str>, persist: bool, output_path: Option<str>) -> GenerationResult
    needs { std.sys.Fs, std.sys.Env } fails { std.sys.IoError, std.Malformed }
```

Same lifecycle using an `InlineBlueprintSnapshot` parsed from strict JSON instead of a named blueprint. A snapshot missing `main.ss` fails early with `inlineBlueprintMissingMainScript`; unparseable JSON adds `Inline blueprint JSON could not be parsed.` Multi-container renders prefix each container's artifacts with `GenerateCodePass.output_folder_suffix(container)`. In the degenerate no-container case the inline blueprint still renders against `ContainerId.new(0)` so inline smoke tests produce output.

#### `engine_sort_diagnostics`

```blood
pub fn engine_sort_diagnostics(move items: Vec<modelhike.Diagnostic>) -> Vec<modelhike.Diagnostic>
```

The shared deterministic ordering used by every result: dedupe by `severity|code|message|file|line` (first occurrence wins), then sort by severity rank (error, warning, info, hint), then code, then message.

---

## Result-type catalog

The result types are defined in `src/kit/results.blood`.

Every result type derives `std.Json` (`@derive(std.Json)`) and offers `format_human() -> str`. Serialize with `std.json.encode` / `std.json.encode_pretty`; struct fields use camelCase via `@std.Json(rename_all: "camelCase")`. Optional fields serialize as `null` rather than being omitted.

### Diagnostics

`modelhike.Diagnostic` serializes through its own derived `std.Json`:

| Key           | Value                                                                                                                                             |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `severity`    | `"Error"` / `"Warning"` / `"Info"` / `"Hint"`                                                                                                     |
| `code`        | code string or `null`                                                                                                                             |
| `message`     | message string                                                                                                                                    |
| `source`      | `SourceSpan` object or `null`: `file`, `start_byte`, `end_byte`, `line`, `col`, `line_content`, `level`                                           |
| `suggestions` | array of `{ kind, message, replacement, options }`; `kind` is `"DidYouMean"` / `"AvailableOptions"` / `"Note"`; `replacement` is string or `null` |

Human diagnostics render as `- ERROR [W301] message (file:line)` lines; the u64-max line sentinel renders as `(file:-1)`.

### `DiagnosticCounts`

```blood
pub struct DiagnosticCounts {
    pub errors: u64,
    pub warnings: u64,
    pub infos: u64,
    pub hints: u64,
    pub total: u64,
    pub highest_severity: Option<str>,
}
```

JSON keys: `errors`, `warnings`, `infos`, `hints`, `total`, `highestSeverity` (lowercase severity name or `null` when there are no diagnostics).

### `ValidationResult`

```blood
pub struct ValidationResult {
    pub valid: bool,
    pub diagnostics: Vec<modelhike.Diagnostic>,
    pub summary: DiagnosticCounts,
}
```

JSON keys: `valid`, `diagnostics`, `summary`. Human: `Valid: yes/no` plus counts and diagnostic lines.

### Explain tree

| Struct             | Blood fields                                                                                     | JSON keys                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `ApiSummary`       | `name`, `api_type`                                                                               | `name`, `apiType`                                                                               |
| `PropertySummary`  | `name`, `display_name`, `type_name`, `required`                                                  | `displayName`, `name`, `required` (`yes`/`no`), `typeName`                                      |
| `MethodSummary`    | `name`, `display_name`, `parameters`, `return_type`                                              | `displayName`, `name`, `parameters[]`, `returnType`                                             |
| `EntitySummary`    | `name`, `display_name`, `kind`, `properties`, `methods`, `annotations`, `tags`, `apis`           | `annotations[]`, `apis[]`, `displayName`, `kind`, `methods[]`, `name`, `properties[]`, `tags[]` |
| `ModuleSummary`    | `name`, `display_name`, `objects`, `submodules`                                                  | `displayName`, `name`, `objects[]`, `submodules[]`                                              |
| `ContainerSummary` | `name`, `display_name`, `container_type`, `modules`                                              | `containerType`, `displayName`, `modules[]`, `name`                                             |
| `ModelSummary`     | `container_count`, `module_count`, `entity_count`, `property_count`, `method_count`, `api_count` | `apiCount`, `containerCount`, `entityCount`, `methodCount`, `moduleCount`, `propertyCount`      |

### `ExplanationResult`

```blood
pub struct ExplanationResult { pub containers: Vec<ContainerSummary>, pub diagnostics: Vec<modelhike.Diagnostic>, pub summary: ModelSummary }
```

JSON keys: `containers`, `diagnostics`, `summary`. Human format prints the six counts then a `[Container] ...` / `[Module] ...` / `- Object (kind)` tree.

### `InspectionResult`

```blood
pub struct InspectionResult { pub entity: Option<EntitySummary>, pub references: Vec<ReferenceInfo>, pub generated_artifacts: Vec<str>, pub diagnostics: Vec<modelhike.Diagnostic> }
pub struct ReferenceInfo { pub container_name: str, pub entity_name: str, pub module_name: str, pub property_name: str, pub reference_type: str }
```

JSON keys: `entity` (`EntitySummary` object or `null` when not found), `references[]` with `containerName`/`entityName`/`moduleName`/`propertyName`/`referenceType`, `generatedArtifacts[]`, `diagnostics`.

### `DependencyResult`

```blood
pub struct DependencyResult { pub entity: str, pub dependents: Vec<DependentInfo>, pub breaking_changes: Vec<BreakingChange>, pub diagnostics: Vec<modelhike.Diagnostic> }
pub struct DependentInfo { pub entity_name: str, pub location: str, pub reference_kind: str, pub raw_value: str }
pub struct BreakingChange { pub current_value: str, pub entity_name: str, pub fix_hint: str, pub location: str }
```

JSON keys: `entity`, `dependents[]` (`entityName`, `location`, `referenceKind`, `rawValue`), `breakingChanges[]` (`currentValue`, `entityName`, `fixHint`, `location`), `diagnostics`.

### `TypeListResult`

```blood
pub struct TypeListResult { pub types: Vec<TypeListItem>, pub diagnostics: Vec<modelhike.Diagnostic>, pub containers: Vec<ContainerSummary> }
pub struct TypeListItem { pub name: str, pub kind: str, pub module: str, pub container: str }
```

JSON keys: `types[]` (`container`, `kind`, `module`, `name`), `diagnostics`, `containers[]` (full explain tree).

### `FixResult`

```blood
pub struct FixResult { pub fixed: bool, pub model: Option<str>, pub applied: Vec<FixAction>, pub remaining: Vec<modelhike.Diagnostic>, pub diagnostics: Vec<modelhike.Diagnostic> }
pub struct FixAction { pub action: str, pub code: str, pub line: u64, pub message: str }
```

JSON keys: `fixed`, `model` (corrected model string or `null`), `applied[]` (`action`, `code`, `line`, `message`), `remaining`, `diagnostics`.

### `PreflightResult`

```blood
pub struct PreflightResult { pub ready: bool, pub checks: Vec<PreflightCheck>, pub recommendation: str, pub diagnostics: Vec<modelhike.Diagnostic> }
pub struct PreflightCheck { pub name: str, pub status: str, pub detail: str, pub fix_hint: str }
```

JSON keys: `ready`, `checks[]` (`detail`, `fixHint`, `name`, `status` — `pass`/`warn`/`fail`), `recommendation`, `diagnostics`. Human output uses `✓` / `⚠` / `✗` markers per status.

### `BlueprintListResult`

```blood
pub struct BlueprintListResult { pub blueprints: Vec<BlueprintInfo>, pub diagnostics: Vec<modelhike.Diagnostic> }
pub struct BlueprintInfo { pub name: str, pub capabilities: Option<modelhike.BlueprintCapabilities> }
```

JSON keys: `blueprints[]` (objects with `name` and `capabilities` from `blueprint.json`, or `null` for local blueprints without a manifest), `diagnostics`.

### `DslMarkdownSchemaResult`

```blood
pub struct DslMarkdownSchemaResult { pub model_hike_dsl: str, pub code_logic_dsl: str, pub template_soup_dsl: str }
```

JSON keys: `modelHikeDsl`, `codeLogicDsl`, `templateSoupDsl` — the full markdown text of the three canonical specifications. Human format concatenates them with banner headings.

### `GenerationResult`

```blood
pub struct GenerationResult { pub files: Vec<GeneratedFile>, pub tree: str, pub diagnostics: Vec<modelhike.Diagnostic>, pub persisted: bool, pub output_directory: Option<str> }
pub struct GeneratedFile { pub path: str, pub content: str, pub template_name: Option<str>, pub object_name: Option<str> }
```

JSON keys: `files[]`, `tree`, `diagnostics`, `persisted`, `outputDirectory` (resolved path string or `null`). Per file: `path`, `content` (binary artifacts are base64-encoded), `templateName` (string or `null`), `objectName` (string or `null`). Files sort by path through `ArtifactPlan.sorted_artifacts`, and `tree` is the artifact plan's ASCII tree.

Human format: `Preview files: N` / `Generated files: N`, `Persisted: yes/no`, optional output directory, the tree, then diagnostics.
