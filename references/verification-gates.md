# Verification Gates

Use the repository's package manager and quality scripts. Run the changed
behavior's targeted tests, typecheck, lint, and the affected project checks.
For React Router Framework Mode, run route type generation before the
TypeScript check when the project script handles these separately.

## Architecture Checks

Review the changed files and their dependencies for the boundaries that apply.

- Keep route modules focused on HTTP and route composition, client use cases
  on interaction flow, server use cases on orchestration, and domain code on
  business behavior. Keep persistence and third-party server clients inside
  server infrastructure.
- Trace runtime imports from route UI exports, components, client use cases,
  and browser adapters through aliases, re-exports, and dynamic imports. Mark
  server-only app modules with a `.server.ts` suffix or put them under a
  `.server/` directory. Route modules keep their ordinary filenames and may
  reach server-only code through server exports such as `loader` and `action`.
  Run the production build to exercise the framework's client-module graph
  check. [React Router server modules](https://reactrouter.com/api/framework-conventions/server-modules)
- Use the repository's import-boundary or cycle check if it has one. A targeted
  `rg` search can locate candidate imports or styles for review. Use the
  project resolver or build to establish what those imports reach and surface
  errors from the configured check.
- Check validation with invalid input, authorization with disallowed access,
  and DTO mapping with the edge cases relevant to the changed behavior.
  Request and transaction state belongs to the current operation.
- Check filenames and component styling in `app/components/` with
  [component file and styling rules](component-file-and-css-module-rules.md).
  Preserve the framework's route, root, and entry filename conventions.

## Production Smoke Checks

When routing, server/client imports, rendering mode, or build behavior changes,
build and verify the relevant production output using local or test data.

- **Server runtime.** Start the built app with the project's runtime adapter
  or start script. Load a touched route directly, then verify the relevant
  loader, action, resource response, or navigation. Check status and response
  shape for resource routes and verify failure paths when they changed.
- **Static SPA or prerendered output.** Serve the built client directory with
  the target fallback behavior. Open or refresh a deep link and verify the
  expected content, assets, and client loader or action. When prerendering
  selects only some paths, exercise a prerendered path and a fallback path.
  Use the emitted fallback file for unmatched app document paths. It can be
  `index.html` or `__spa-fallback.html` depending on whether `/` is prerendered.
  [React Router prerendering](https://reactrouter.com/how-to/pre-rendering)

## UI Checks

For a user-facing change, exercise the affected rendered flow using
[Playwright UI verification](playwright-ui-verification.md).
Record what passed, what was blocked, and which runtime and paths were
exercised. Mark an unavailable check as unverified.
