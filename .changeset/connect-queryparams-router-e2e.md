---
'@graphql-mesh/transport-connect': minor
---

Adds a Hive Gateway and Apollo Router side-by-side e2e suite for Connect `http.queryParams`. This branch also includes the Connect queryParams object-mapping runtime (`$args`, named fields, null omit, repeated arrays, append-only source/connect merge) so the suite is self-contained until that mapping lands on master via the dedicated queryParams PR; rebase onto master after that PR merges.

### Migration

Same queryParams object-mapping migration as the dedicated Connect queryParams object-mapping change: field-level keys no longer replace earlier source keys, and bare `$args` / `id: $args.ids` / `limit: $(10)` forms are supported. No consumer migration for the e2e harness itself beyond optional `serve({ apolloRouterYamlExtra })` when Router needs extra yaml (for example connectors source `$config`).
