# Core concepts

ModelHike turns a plain-text Source Model into validated, deterministic project scaffolds and lets you verify bounded behavior before you run generated code. This page maps the main concepts; each section links to the detailed guide or reference.

[Write a model](/guides/model/index.md)

Define containers, modules, entities, fields, and relationships in a `.modelhike` file.

[Generate code](/quickstart/index.md)

Select a blueprint and generate a React, NestJS, or Spring Boot scaffold.

[Verify behavior](/model-lab/index.md)

Explore reachable states, counterexamples, and diagnostics in the browser model lab.

[Look up syntax](/reference/dsl/index.md)

Read the canonical grammar for models, flows, rules, and templates.

## The source model

A **container** groups modules and selects a **blueprint**, such as `#blueprint(web-react-app)`. A **module** holds the entities and APIs for one part of the application. An **entity** describes a record with fields; a field can be a primary key (`**`), required (`*`), or optional (`-`).

Relationships use references such as `Reference@Requester`. ModelHike resolves those references during hydration and reports unresolved names as diagnostics.

See [Architecture and domain models](/reference/dsl/model/index.md) for the full grammar and [Write your first model](/guides/model/index.md) for a guided example.

## Validate and diagnose

Validation runs the pipeline through load, parse, hydrate, annotation processing, and checks. It returns sorted diagnostics with source locations and suggestions where available. Start with `validate` and `preflight` in the [quickstart](/quickstart/index.md), then use the [CLI reference](/reference/cli/index.md) and [pipeline reference](/reference/pipeline/index.md) for exact behavior and diagnostic codes.

## Generate with blueprints

A blueprint is a folder of templates and scripts that renders model objects into files. The official blueprints target:

- **React**: Vite, React, and TypeScript (`web-react-app`)
- **NestJS**: NestJS, TypeScript, and MongoDB (`api-nestjs-monorepo`)
- **Spring Boot**: reactive Java and GraphQL (`api-springboot-monorepo`)

See [Choose a blueprint](/blueprints/index.md) and the [blueprint catalog](/blueprints/catalog/index.md) for generated paths and supported operations.

## Verify bounded behavior

Flows, guards, field constraints, and supported rules lower into a canonical semantic IR. The explorer checks reachable states within configured bounds and reports counterexamples when an invariant is violated. The [model lab](/model-lab/index.md) runs the same WebAssembly engine locally in your browser; the [verification reference](/reference/verification/index.md) describes what each evidence level covers.

## Where to go next

1. Follow [Write your first model](/guides/model/index.md) to build HelpDesk.
1. Run the [complete HelpDesk example](/guides/helpdesk-example/index.md) for a REST API.
1. Try [the model lab](/model-lab/index.md) to see a counterexample and fix it.
1. Review [FAQ](/faq/index.md) questions or look up a command in the [CLI reference](/reference/cli/index.md).
