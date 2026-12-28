# ModelHike documentation export

Static export published from the ModelHike documentation site to https://docs.modelhike.com.

Pushes to `main` deploy automatically through Cloudflare Workers Builds. The `modelhike-docs` Worker serves the repository root as static assets using `wrangler.jsonc`. A repository webhook calls the Worker's Cloudflare deploy hook on every push.
