# Changelog

All notable changes to `@metaengine/graphql-react` will be documented in this file.

## [2.0.0]

Generated clients preserve nested list nullability and let the server apply omitted defaults. Nullable positional query keys distinguish omitted variables from null.

**Migration** Handle nullable rows and elements independently. Use `undefined` for a server default and `null` to clear a nullable variable. Update exact TanStack keys to use a variables object in the second position for nullable positional queries. Clear old persisted keys.

[Generator 2.0.0](https://www.nuget.org/packages/MetaEngine.TypeScript.GraphQL.React/2.0.0)

## [1.0.1] - 2026-12-01

Maintenance release. Updated package publishing metadata. No changes to the CLI or generated output.

### Changes

- The npm README links the package guide and shows how to pin the MetaEngine CLI in a project.
- The package homepage points to the package guide on metaengine.eu.

## [1.0.0] - 2026-06-09

Initial public release.

### Features

- **React 18+** — generated async API functions plus optional TanStack Query hooks
- **Queries, mutations & subscriptions** — typed operations generated directly from a GraphQL schema (SDL), each collapsing to a one-line call to a shared `executeGraphQL<T>` helper
- **Native Fetch API** — no runtime dependencies in the generated client
- **Tree-shakeable** — separate file per model and per operation type
- **Production-ready** — smart HTTP-status error handling and exponential-backoff retries, available via CLI flags

### CLI Flags

#### GraphQL

- `--fragments` — emit reusable named fragments for object-type selections; operations reference fragment spreads (`...UserFields`)

  ```bash
  npx @metaengine/graphql-react schema.graphql ./src/api --fragments
  ```

- `--one-of-inputs` — render `@oneOf` input types as idiomatic TypeScript discriminated unions (exactly one member set)

  ```bash
  npx @metaengine/graphql-react schema.graphql ./src/api --one-of-inputs
  ```

- `--custom-scalar <Scalar=target>` — override the TS type emitted for a custom scalar. Repeatable. Unsupported targets are hard errors — no silent fallbacks.

  | Target | Emitted TS type |
  |--------|-----------------|
  | `string` | `string` |
  | `number` | `number` |
  | `boolean` | `boolean` |
  | `Date` | `Date` |

  ```bash
  npx @metaengine/graphql-react schema.graphql ./src/api \
    --custom-scalar DateTime=string \
    --custom-scalar UUID=string
  ```

  Well-known scalars (`DateTime`, `Decimal`, `Long`, `UUID`, ...) are mapped to idiomatic TS types out of the box; any unmapped custom scalar defaults to `string`. Integer-like scalars map to `number` so values in request `variables` survive `JSON.stringify`.

#### React

- `--tanstack-query` — generate TanStack Query hooks (`useQuery`/`useMutation`) alongside the plain API functions. Requires `@tanstack/react-query`.

  ```bash
  npx @metaengine/graphql-react schema.graphql ./src/api --tanstack-query
  ```

- `--base-url-env <name>` — environment variable name for base URL (default: `REACT_APP_API_BASE_URL`)

#### Core

- `--service-suffix <suffix>` — service naming suffix (default: `Api`)
- `--options-threshold <n>` — parameter count threshold for options object (default: `4`)
- `--documentation` — render SDL type/field descriptions as JSDoc comments
- `--date-transformation` — convert Date-typed scalar fields (e.g. `DateTime`) in responses to `Date` objects
- `--types-barrel` — emit an `index.ts` barrel per folder plus a root `index.ts` re-exporting everything
- `--clean` — clean output directory (remove files no longer in generation)
- `--verbose` — verbose logging

#### Reliability

- `--error-handling` — smart error handling via a `ClientConfig.errorHandling` config: `403` / `404` → null, `400` / `409` / `422` → error body, `401` / `500` / `502` / `503` → throw

  ```bash
  npx @metaengine/graphql-react schema.graphql ./src/api --error-handling
  ```

- `--retries <max-attempts>` — retry retryable responses (429, 503) with exponential backoff, configured on `ClientConfig.retry`

  ```bash
  npx @metaengine/graphql-react schema.graphql ./src/api --retries 3
  ```
