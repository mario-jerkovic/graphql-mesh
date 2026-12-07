# @graphql-mesh/json-selection

## 0.0.1

### Patch Changes

- [#10026](https://github.com/ardatan/graphql-mesh/pull/10026)
  [`1d701b7`](https://github.com/ardatan/graphql-mesh/commit/1d701b79644ef535c4443bd4a80470db77c19b26)
  Thanks [@ardatan](https://github.com/ardatan)! - Add `@graphql-mesh/json-selection` with the
  shared JSONSelection evaluator (`applySelection`, `$args` / `$this` / `$env` / `$batch` vars, and
  `->` methods).

  `@graphql-mesh/transport-connect` depends on the shared package and adds
  `@graphql-mesh/transport-connect/selection` re-exporting `applySelection` /
  `ConnectSelectionExtras`. Deep directive imports of those names also keep working. The package
  root does not export `applySelection`.

  `@graphql-mesh/string-interpolation` depends on the shared package for `splitArrowMethods` /
  `applyArrowMethods` (`{$request.headers.x->first}` and friends).

  ### Before

  Deep / relative import from the Connect directives module (not a package export):

  ```ts
  import { applySelection, type ConnectSelectionExtras } from '../directives/connect.js'
  ```

  ### After

  ```ts
  import { applySelection, type JSONSelectionExtras } from '@graphql-mesh/json-selection'
  ```

  Or via the Connect selection entry:

  ```ts
  import {
    applySelection,
    type ConnectSelectionExtras
  } from '@graphql-mesh/transport-connect/selection'
  ```

  For string-interpolation `->first` / `->last` / `->size` without the full evaluator:

  ```ts
  import { applyArrowMethods, splitArrowMethods } from '@graphql-mesh/json-selection'
  ```

- [#10023](https://github.com/ardatan/graphql-mesh/pull/10023)
  [`5027866`](https://github.com/ardatan/graphql-mesh/commit/50278660605dc8e44375ef7a94dddf4fe6400892)
  Thanks [@ardatan](https://github.com/ardatan)! - `@resolveTo` on the stitch backbone accepts
  JSONSelection on `sourceArgs` / `args` and `additionalArgs`: a string value is evaluated with
  `applySelection` from `@graphql-mesh/json-selection` (`$this`, `$batch`, and related roots).
  Classic object maps (`{ id: "{root.id}" }`) stay supported and are compiled to the same
  JSONSelection path at plan time when every leaf is a safe pure placeholder (nested objects of
  those placeholders included), so execute and dependency inference share one evaluator. Scalar
  literals, mixed interpolator text, modifiers, defaults, JSON pointers, `{info...}`, and
  array-valued args keep the classic `stringInterpolator` path. A separate
  `resultSelection: JSONSelection` arg maps remote payload fields onto the gateway selection.
  Classic `keyField`, `keysArg`, `result`, `resultType`, `valueKeyField`, and `filterBy` still work.

  Preferred short argument names (aliases of the classic forms):

  - `subgraph` for `sourceName`
  - `coordinate` for a plain schema coordinate `Type.field` (replaces `sourceTypeName` +
    `sourceFieldName`; Mesh parses it without depending on graphql-js `parseSchemaCoordinate`, and
    rejects bare types, `Type.field(arg:)`, and `@directive` forms)
  - `args` for `sourceArgs`

  Old names keep working. Setting both an old name and its new counterpart is a planning /
  composition error. `additionalArgs` is unchanged for compatibility and is not part of the new
  naming. Readers (plan, compose validation, legacy additionalResolvers) go through one normalizer
  so old and new forms produce identical configs.

  String `sourceArgs` / `args` that reference `$batch` plan `BatchFetch` hops. Those hops dedupe on
  every mapped `$batch` field (including brace leaves such as `$batch { authorId locale }` and
  `$batch.author { id name }`), pack classic `keysArg` when present, wait on `$batch` and `$this`
  input paths, and reject `$this` inside `resultSelection` (Fetch-only). Plan-time dependency
  inference also walks `$this.<path> { ... }` nested leaves so request-body-style args do not need
  `requiredSelectionSet` for those projections. A join key is inferred from `$batch.path`,
  `$batch.path { singleLeaf }`, or a single-field `$batch { key }`; multi-leaf `$batch { ... }`
  without an unambiguous key requires explicit `keyField`. When `requiredSelectionSet` isolates a
  parent field under an `__mesh_rss_*` alias, JSONSelection `$this` / `$batch` references (including
  nested brace paths) remap onto that alias the same way classic `{root.*}` templates do. JSON
  `resultSelection` rewrites nested client fields into the remote selection (including under
  shorthand parents), injects `valueKeyField` after that rewrite, applies dotted batch
  `resultSelection` per row, and peels `$.rows { ... }` envelopes before keyed matching.

  Composition stamps companion `JSONSelection` / `ResolveToSourceArgs` scalars as needed (using
  `String` for `resultSelection` when `JSONSelection` is already a non-scalar application type),
  validates string JSONSelection args and short-name aliases, and the federation runtime companion
  `@resolveTo` definition includes `subgraph`, `coordinate`, `args`, `resultSelection`, and
  `valueKeyField`.

  In `@graphql-mesh/json-selection`, `->map` / `->filter` arguments bind `@` to the transformed
  element while `$` stays the enclosing payload. The stitch `resultSelection` scanner collects `$`
  paths as outer remote fields and ignores `@` paths.

  Migration: no action required for existing configs. Prefer the short form for new configs:

  ```graphql
  reviews: [Review]
    @resolveTo(
      subgraph: "Reviews"
      coordinate: "Query.reviewsByProduct"
      args: "productId: $this.id first: 10"
    )
  ```

  Prefer string JSONSelection for argument mapping (`id: $this.id`); treat the object form as the
  classic equivalent. Use `$batch` inside string `args` / `sourceArgs` for batch hops, or keep
  `keyField` + `keysArg`. Single-field `$batch { key }` can omit `keyField`; multi-field brace
  `$batch { a b }` needs `keyField` (or a unique `$batch.path`). Nested `$this.path { ... }` /
  `$batch.path { ... }` leaves are fetched automatically. Use `resultSelection` for JSONSelection
  result mapping; keep `result` / `resultType` for dotted paths. String `additionalArgs` on
  non-batch Fetch hops are not carried into the fetch node yet; use an object map or a batch hop.
  Avoid mixing `$this` and `$batch` in the same `args` / `sourceArgs` selection (plan-time error).

- [#10024](https://github.com/ardatan/graphql-mesh/pull/10024)
  [`71327f0`](https://github.com/ardatan/graphql-mesh/commit/71327f094b80e7a0369769ff6cb1b209f3ec2ffa)
  Thanks [@ardatan](https://github.com/ardatan)! - Support `??` and `?!` fallbacks in Mesh braced
  string templates (`{$env.API_HOST ?? "localhost"}`,
  `{$request.headers.x-tenant->first ?? "default"}`), reusing the shared helpers from
  `@graphql-mesh/json-selection`.

  ### What changed
  - **`@graphql-mesh/json-selection`**: exports `splitFallbackOperator`, `needsFallback`,
    `applyFallbackOperator`, and `parseConnectorsLiteralArg`. JSONSelection `$()` bodies use the
    same helpers for `??` / `?!` (`??` replaces `null`/`undefined`; `?!` replaces only `undefined`).
  - **`@graphql-mesh/string-interpolation`**: every braced template site (operationHeaders,
    pubsubTopic, object-form sourceArgs values, Connect HTTP templates, and other interpolator
    consumers) understands `??` / `?!`, including after `->first` / `->last` / `->size`, nested
    fallbacks, and path or literal RHS values (quoted strings, Connectors `$("…")` / `$(n)`
    literals, JSON numbers with exponents, and JSON objects/arrays). Quoted `$("…")` / `$('…')`
    fallback RHS values are scanned brace-aware so braces inside the quoted literal stay one
    expression until evaluation (and are then path-encoded when used in Connect HTTP paths).
    Evaluated `??` / method-chain inserts are not re-parsed as template syntax, so a client value
    like `{env.SECRET}` is sent literally and does not read env. Full method chains such as
    `->split` / `->get` / `->match` evaluate through shared JSONSelection `evalPath`. Mesh-only
    `:default` and `|` modifiers keep working for backward compatibility; a top-level `:default`
    colon before `??` / `?!` stays the legacy default text; `:default` values such as `$(4001)`
    expand to `4001`. `parseInterpolationStrings` / `getInterpolationKeys` also collect selection
    keys from fallback RHS paths. Embedded header-list formatting follows the selected fallback
    branch (`list={$args.x ?? $request.headers.y}` joins as `a, b`).

  ### Migration

  No breaking changes. Existing `{path:default}` and `{path|modifier}` templates continue to work.
  Prefer `??` / `?!` for new templates (including Connect / OpenAPI endpoints that used Mesh
  `:default`):

  ```text
  # Before (still supported)
  http://{$env.API_HOST:localhost}
  http://localhost:{context.headers['x-upstream-port']:4001}
  http://localhost:{$context.headers['x-upstream-port']:$(4001)}
  X-Tenant: {$request.headers.x-tenant->first:default}

  # After (preferred)
  http://{$env.API_HOST ?? "localhost"}
  http://localhost:{$request.headers['x-upstream-port']->first ?? 4001}
  X-Tenant: {$request.headers.x-tenant->first ?? "default"}
  ```

  `??` keeps empty strings, `0`, and `false`; it only falls back for `null` / `undefined`. `?!`
  keeps an explicit `null` and only falls back when the left side is missing (`undefined`).
