---
name: react-router-clean-architecture
description: Apply clean architecture to React Router Framework Mode apps built with Vite. Use for route modules, loader and action wiring, client interaction state, server use cases, persistence boundaries, and app-structure refactors.
---

# React Router App Architecture

## Start With the App

Inspect the installed React Router major, route configuration, rendering mode,
existing conventions, and repository checks. Preserve those choices when
changing a feature. For a new Framework Mode app, use the official React Router
scaffold and default to `flatRoutes()`. For an existing Data Mode or Declarative
Mode app, apply the layer boundaries using that mode's APIs. Framework Mode
route exports and generated route types require Framework Mode.

Identify the user operation and the owner of each new or moved module. Add
layers and files as the feature needs them. Keep cloud provisioning, identity
setup, database selection, and deployment configuration with the project.

## Canonical Layout

This is the default for new code. Follow equivalent owners in established
projects and introduce structure incrementally when refactoring.

```text
app/
  root.tsx
  routes.ts
  routes/
  components/
    <feature>/
    shared/
  styles/
  lib/
    client/
      usecase/<feature>/
      infrastructure/
        api/
        browser/
    server/
      composition.server.ts
      usecase/
      infrastructure/
        config/
        repositories/
        gateways/
    domain/
      entities/
      value-objects/
      policies/
      services/
      repositories/
    contracts/
```

Create `styles/` for app-wide styles and `contracts/` only for intentionally
shared, browser-safe transport schemas. Keep feature-local contracts next to
their existing owner whenever possible.

- **Routes** parse transport input, call the appropriate use case or adapter,
  map responses, and compose screens. Keep typed Framework Mode exports in the
  route module. Keep business decisions and direct ORM queries out of it.
- **Components** render view-ready data and handle local presentation state.
  Use one primary component per standalone component file, named
  `PascalCase.tsx`. Route modules and `root.tsx` follow framework naming and
  export conventions, including `Layout`, `ErrorBoundary`, and
  `HydrateFallback` where relevant. Follow the existing styling system. For
  component-owned CSS, default to a sibling `<ComponentName>.module.css`.
- **Client use cases** own non-trivial interaction state and orchestration.
  Place HTTP transport and browser APIs behind client adapters when the
  boundary adds value. Keep URL state, route data, and Router request lifecycle
  in React Router.
- **Server use cases** enforce application authorization, coordinate business
  operations, and accept dependencies explicitly by function parameter or
  constructor. Compose concrete adapters at server entry points or in a
  server-only factory, with request and transaction lifetimes explicit.
- **Domain** owns framework-independent invariants and repository ports.
  **Server infrastructure** implements the ports and owns persistence, SDKs,
  environment configuration, and external integrations. Use cases depend on
  the ports. Domain code has no dependency on React Router or infrastructure.

Use `.server.ts` or a `.server/` directory under the app directory for
server-only modules. A directory named `server/` is an organizational
convention. Keep server-only runtime imports reachable only through server
exports or entry points. Allow the framework's route modules to remain
reachable from both builds.

## Route Data and Runtime

- Use a deployed React Router server for request-time `loader`, `action`,
  and server resource routes. Route UI submits with `Form` or
  `fetcher.Form` and reads typed loader data. Use an explicit resource route
  when an HTTP consumer needs its own endpoint.
- With `ssr: false`, use `clientLoader`/`clientAction` for browser runtime
  reads and writes against an external backend when needed. A root loader or
  a loader matched by a prerendered path can run at build time. Server
  `action` and `headers` exports are prohibited. Keep initial render safe
  outside the browser and verify static deep links and hydration.
- Validate untrusted input at the transport boundary, enforce application
  permissions for the specific operation, and keep invariants in the domain.
  Map domain and persistence objects to intentionally exposed read models.
  Framework route data and public JSON endpoints use different serialization
  contracts.

## Verify the Change

Run the repository's relevant typecheck, lint, and tests. For Framework Mode,
generate route types before a standalone TypeScript check. For changes to
runtime boundaries or routing, build and exercise the applicable server or
static output, including direct navigation. Use Playwright for affected UI
flows and check errors, pending states, and a narrow viewport when relevant.

## References

Read the references relevant to the current change.

- Bootstrap, version compatibility, rendering and runtime choices — [Project bootstrap](references/project-bootstrap.md)
- File naming, route types, forms, and resource endpoints — [FlatRoute and HTTP](references/flat-route-rest-api-guidelines.md)
- Ownership and dependency rules — [Module placement](references/layout-and-module-placement.md), [layer responsibilities](references/layer-responsibilities.md), and [contracts](references/boundary-and-contract-rules.md)
- Domain concepts and application wiring — [Domain modeling](references/domain-modeling-and-type-rules.md) and [dependency injection](references/dependency-injection-lifetime-and-side-effects.md)
- Router state, view models, and long-lived state — [View state](references/view-state-and-handler-patterns.md) and [stateful flows](references/stateful-flow-compromises.md)
- Components, layout, and charts — [Component files and CSS](references/component-file-and-css-module-rules.md) and [UI presentation](references/ui-presentation-guidance.md)
- Incremental extraction — [Hotspot refactoring](references/hotspot-refactor-workflow.md)
- Build and browser checks — [Verification gates](references/verification-gates.md) and [Playwright](references/playwright-ui-verification.md)
