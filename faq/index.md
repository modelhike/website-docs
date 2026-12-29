# FAQ

Short answers to common questions about ModelHike. Each answer links to the guide or reference that covers the details.

## What is ModelHike?

ModelHike is a deterministic model-driven code-generation toolchain. You describe architecture, data models, APIs, workflows, rules, and generation configuration in plain-text `.modelhike` files; blueprints compile those models into project scaffolds and other artifacts. Start with [Core concepts](/concepts/index.md).

## Do I need Blood to use ModelHike?

For Homebrew installation, Blood is used to build the CLI (the build selects the toolchain pinned by the release); the installed executable does not need Blood at runtime. Source builds also need Blood, Clang 16 or newer, and `just`. See [Quickstart](/quickstart/index.md) for installation and supported platforms.

## How do I install ModelHike?

The recommended path is Homebrew: install Blood, then run `brew install modelhike/tap/modelhike`. Follow the [Quickstart](/quickstart/index.md#install-the-cli) for setup details. Windows users can install through Homebrew on Linux inside [WSL](/windows/index.md).

## What is a blueprint?

A blueprint is a folder of templates and scripts that controls what ModelHike generates for a container. The three public project blueprints are React frontend, NestJS API, and Spring Boot API. Live Lab's WASM runtime embeds additional internal targets that are not standalone project blueprints; see [Choose a blueprint](/blueprints/index.md) and [Author a blueprint](/blueprints/authoring/index.md).

## What does verification cover?

Verification lowers supported entities, flows, rules, and constraints into a semantic IR and explores reachable behavior within explicit bounds. It reports violations and counterexamples for the supported fragment; constructs outside that fragment are listed as opaque or unsupported. See the [verification reference](/reference/verification/index.md) and [Live Lab](/lab/index.md) for the evidence shown in the browser.

## How does ModelHike work with AI agents?

Models are plain text with deterministic parsing and validation, so agents can edit and check them without guessing at generated output. The CLI exposes `--format json` results and the site provides Markdown versions of every page plus [llms.txt](https://docs.modelhike.com/llms.txt) and [llms-full.txt](https://docs.modelhike.com/llms-full.txt). See [Review model changes](/guides/review-model-changes/index.md) for a workflow.

## Can I add my own blueprint?

Yes. Put a folder with a `main.ss` entry point and templates in a local blueprint root, or use `--blueprints <path>`. The [authoring guide](/blueprints/authoring/index.md) covers the blueprint contract, embedding, and local overlays.

## Does ModelHike run on Windows?

The documented path is WSL with Homebrew on Linux; see [Windows setup](/windows/index.md). The CLI is not supported as a native Windows installation.

## Where is the CLI reference?

The authoritative command list, options, output shapes, and exit codes are in [CLI commands](/reference/cli/index.md). The reusable engine API is in [CLI engine API](/reference/engine/index.md).
