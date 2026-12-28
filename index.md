# Write a model. Ship verified software.

Describe entities, APIs, flows, and rules in plain text. Generate React, NestJS, or Spring Boot code — then verify its behavior before it ships.

## Learn with HelpDesk

1. [Write your first model](/guides/model/index.md)

   Define a requester and a ticket, link them, and see how that relationship appears in the generated code.

1. [Run the HelpDesk example](/guides/helpdesk-example/index.md)

   Generate the REST API from the complete model, then create and retrieve a ticket in MongoDB.

1. [Verify ticket behavior](/guides/verify/index.md)

   Open the same model in the playground and see which actions move a ticket through its lifecycle.

```modelhike
===
HelpDesk #blueprint(web-react-app)
====
+ Support

=== Support ===

Requester
=========
** id: ID
* email: String
- display Name: String
```

```ts
export interface Requester {
  id: string;
  email: string;
  displayName: string;
}
```

## Evaluate a change

[Run the model lab](/model-lab/index.md)

Edit HelpDesk, reproduce a diagnostic or invariant violation, and inspect the engine's evidence.

[Review a model change](/guides/review-model-changes/index.md)

Find affected references, compare generated code, and capture validation and preview output in CI.

[Core concepts](/concepts/index.md)

Understand models, validation, blueprints, and bounded verification before you start.

## Find a command, syntax rule, or blueprint

[Quickstart](/quickstart/index.md)

Build the CLI and generate the HelpDesk React scaffold with Vite.

[Choose a blueprint](/blueprints/index.md)

Compare the generated React, NestJS, and Spring Boot projects.

[Look up a command](/reference/cli/index.md)

Find usage, options, examples, and exit codes for the ModelHike CLI.

[Look up model syntax](/reference/dsl/index.md)

Find the exact syntax for entities, relationships, flows, rules, and templates.

Questions about a concept or target? Read the [FAQ](/faq/index.md) or start with [Core concepts](/concepts/index.md).
