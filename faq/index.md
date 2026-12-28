# FAQ

Short answers to common questions about ModelHike. Each answer links to the guide or reference that covers the details.

## What is ModelHike?

ModelHike is a deterministic model-driven code-generation toolchain. You describe architecture, data models, APIs, workflows, rules, and generation configuration in plain-text `.modelhike` files; blueprints compile those models into project scaffolds and other artifacts. Start with [Core concepts](/concepts/index.md).

## Do I need Blood to use ModelHike?

Yes for building the CLI and the generated examples in this documentation. The [quickstart](/quickstart/index.md) pins Blood **0.0.25** and Clang 16 or newer. Windows users should follow the [Windows setup guide](/windows/index.md).

## What is a blueprint?

A blueprint is a folder of templates and scripts that controls what ModelHike generates for a container. The official blueprints target React, NestJS, and Spring Boot; see [Choose a blueprint](/blueprints/index.md) and [Author a blueprint](/blueprints/authoring/index.md).

## What does verification cover?

Verification lowers supported entities, flows, rules, and constraints into a semantic IR and explores reachable behavior within explicit bounds. It reports violations and counterexamples for the supported fragment; constructs outside that fragment are listed as opaque or unsupported. See the [verification reference](/reference/verification/index.md) and [model lab](/model-lab/index.md) for the evidence shown in the browser.

## How does ModelHike work with AI agents?

Models are plain text with deterministic parsing and validation, so agents can edit and check them without guessing at generated output. The CLI exposes `--format json` results and the site provides Markdown versions of every page plus [llms.txt](https://docs.modelhike.com/llms.txt) and [llms-full.txt](https://docs.modelhike.com/llms-full.txt). See [Review model changes](/guides/review-model-changes/index.md) for a workflow.

## Can I add my own blueprint?

Yes. Put a folder with a `main.ss` entry point and templates in a local blueprint root, or use `--blueprints <path>`. The [authoring guide](/blueprints/authoring/index.md) covers the blueprint contract, embedding, and local overlays.

## Does ModelHike run on Windows?

The documented path is WSL; see [Windows setup](/windows/index.md). Blood also ships an experimental native Windows compiler, but the native ModelHike workspace build is unverified.

## Where is the CLI reference?

The authoritative command list, options, output shapes, and exit codes are in [CLI commands](/reference/cli/index.md). The reusable engine API is in [CLI engine API](/reference/engine/index.md).
