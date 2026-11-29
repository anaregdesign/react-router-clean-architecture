# Project Bootstrap

Use this guide for a new TypeScript project in React Router Framework Mode. For
an existing app, inspect its package manifest, lockfile, Vite config, router
entry point, and deployment target. Preserve its router mode, package manager,
and route convention unless the task calls for a migration. Data Mode and
Declarative Mode can use the same layer boundaries with their own routing and
build setup.

[React Router modes](https://reactrouter.com/start/modes)

## Scaffold and check compatibility

Start a new project with React Router’s maintained Vite template.

```bash
npx create-react-router@latest my-app
cd my-app
npm install
```

Keep React Router packages, including `@react-router/dev` and
`@react-router/fs-routes`, on the same release line. Use a supported Node.js LTS
release that meets the selected React Router, Vite, and template requirements.
React Router 8.5.3 declares Node.js 22.22.0+ and React 19.2.7+. Its dev package
accepts Vite 7 or 8. Verify the requirements for the versions you install. When
upgrading a v7 app, follow the upstream migration guide. In v8, import router
APIs from `react-router` and DOM-specific APIs from `react-router/dom`.

[Framework installation](https://reactrouter.com/start/framework/installation)
[React Router releases](https://reactrouter.com/changelog)
[Framework data loading in v7](https://reactrouter.com/7.18.7/start/framework/data-loading)
[Upgrade from v7](https://reactrouter.com/upgrading/v7)
[Vite requirements](https://vite.dev/guide/)
[Node.js releases](https://nodejs.org/en/about/previous-releases)

## Choose where runtime data is handled

| Requirement | Stable Framework Mode configuration |
| --- | --- |
| Static host with browser-local data or a browser-callable backend | `ssr: false`. Read and write at runtime with `clientLoader` and `clientAction`, with HTTP calls in `app/lib/client/infrastructure/api/`. |
| React Router owns request-time loaders, actions, resource routes, sessions, or server-only integrations | Keep the default `ssr: true` and deploy the server build with the appropriate runtime adapter. |

Set `ssr` in `react-router.config.ts`. For a static SPA:

```ts
import type { Config } from "@react-router/dev/config";

export default { ssr: false } satisfies Config;
```

The `ssr: false` setting still renders the root at build time. Keep initial
rendering and its module imports safe without browser globals. Read browser
APIs in browser-only handlers, effects, or `clientLoader`/`clientAction`.
A static app still needs the scaffold’s build-time dependencies, including
`@react-router/node` in the default template.
A root `loader` can run at build time. Setting `prerender` also permits loaders
for the matching routes. Omit `action` and `headers` exports from every route
when `ssr` is `false`. Restrict build-time loader data to values safe to publish
in the generated HTML or navigation payloads.

On a static host, serve emitted assets and prerendered files first. For
unmatched app document URLs, serve `build/client/index.html`, or
`build/client/__spa-fallback.html` when `/` is explicitly prerendered. If a
prerendered parent has a loader, cover the applicable child paths with
`prerender` or supply a parent `clientLoader` for client-only child paths.
Verify a deep link by loading and refreshing it directly against the built app.

[Rendering strategies](https://reactrouter.com/start/framework/rendering)
[SPA mode](https://reactrouter.com/how-to/spa)
[Prerendering](https://reactrouter.com/how-to/pre-rendering)

## Enable FlatRoute for a new project

Install `@react-router/fs-routes` at the same version as `@react-router/dev`.
Move the template's index route to `app/routes/_index.tsx` and update its
generated type import to `./+types/_index`. Use the following route
configuration in `app/routes.ts`.

```ts
import type { RouteConfig } from "@react-router/dev/routes";
import { flatRoutes } from "@react-router/fs-routes";

export default flatRoutes() satisfies RouteConfig;
```

Use the generated `./+types/<route-file>` imports in route modules. Keep the
scaffold's TypeScript `rootDirs` and `.react-router/types` configuration. In
clean-checkout verification, run route type generation before TypeScript, for
example `react-router typegen && tsc --noEmit` in the package’s `typecheck`
script. Retain an existing project’s typecheck command when it already covers
route types and any TypeScript project references.

[File-route conventions](https://reactrouter.com/how-to/file-route-conventions)
[Route type generation](https://reactrouter.com/explanation/type-safety)

## Add layers as features need them

- Place database drivers, ORM code, private SDKs, secret-backed configuration,
  under `app/lib/server/infrastructure/`. Assemble adapters and use cases in
  a server-only composition module. Mark
  server-only modules with `.server.ts` or a `.server/` directory inside
  `app/` so the Framework Mode build rejects a client import. `server/` alone
  is an organizational name.
- Keep the project’s UI library and theme if it already has one. Use a shared
  provider when the chosen library needs it. Keep a standard viewport meta tag
  in the root document for responsive layouts.
- Create domain, use-case, and adapter folders when an actual feature needs
  them. Run the project’s typecheck and production build, then smoke-test the
  selected runtime with a direct URL and the first read or mutation it owns.

[Server-only modules](https://reactrouter.com/api/framework-conventions/server-modules)
