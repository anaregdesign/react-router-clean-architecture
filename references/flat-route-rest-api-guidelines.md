# FlatRoute and Resource Routes

Use this guide for React Router Framework Mode route modules. FlatRoute is
this skill’s default for new Framework Mode apps. Extend the configured
convention in an existing project. See [project bootstrap](project-bootstrap.md)
for installing FlatRoute and choosing a runtime.

## Map filenames to routes

| Route module | URL pattern | Purpose |
| --- | --- | --- |
| `app/routes/_index.tsx` | `/` | Root index page |
| `app/routes/items.tsx` | `/items` | Items layout with `<Outlet />` when nested |
| `app/routes/items._index.tsx` | `/items` | Collection page inside the items layout |
| `app/routes/items.$itemId.tsx` | `/items/:itemId` | Item page inside the items layout |
| `app/routes/items_.$itemId.tsx` | `/items/:itemId` | Alternative item page outside the items layout |
| `app/routes/api.items.$itemId.ts` | `/api/items/:itemId` | Optional HTTP resource route |

Dots map to URL segments and can create layout nesting when an ancestor module
exists. `$itemId` names a dynamic parameter in the filename, while `:itemId`
denotes it in a URL pattern. A trailing underscore opts out of the matching
layout, and a leading underscore creates a pathless layout. Use the configured
route-folder convention (`route.tsx`) if the project already follows it. Keep
ordinary components, helpers, and tests outside autodiscovered route paths or
explicitly exclude them with `ignoredRouteFiles`.

[FlatRoute naming and nesting](https://reactrouter.com/how-to/file-route-conventions)

## Wire UI routes to use cases

- Keep route modules focused on parsing and validating input, passing request
  context to a use case, mapping results and status, and composing the view.
  Put reusable UI in `app/components/`. Keep the route module filename and its
  framework exports, including a default component and optional
  `ErrorBoundary` or `HydrateFallback`.
- In a server-backed app, have the route `loader` and `action` call the server
  use case directly. Import `.server` modules only from server-side code or
  server-only route exports. Keep the mixed route module itself unmarked so
  React Router can split its server and client exports. With `ssr: false`, use
  browser-side `clientLoader` and `clientAction` for request-time data.
- Read generated `loaderData` in the route and pass it to the view. Return a
  typed serializable read model directly, or `data(payload, init)` when a
  status or headers are needed for a UI response. Treat outgoing data as
  visible to the browser. Keep secrets, ORM records, and behavior-bearing
  entities on the server side of the boundary.
- Use `<Form>` when a mutation should navigate, and `<fetcher.Form>` or
  `fetcher.submit` when the user should stay on the page. Use navigation or
  fetcher state for pending UI and let the router revalidate after successful
  actions. Return field errors with their status for the form to render. Use
  the nearest `ErrorBoundary` for a route that cannot render, such as a 404.

A server-backed `app/routes/items.$itemId.tsx` can wire the feature’s existing
server entry point and view directly.

```tsx
import { data } from "react-router";
import type { Route } from "./+types/items.$itemId";
import { ItemDetail } from "../components/items/ItemDetail";
import { readItem } from "../lib/server/usecase/read-item.server";

export async function loader({ params, request }: Route.LoaderArgs) {
  const item = await readItem(params.itemId, request.signal);
  if (!item) throw data({ message: "Item not found" }, { status: 404 });
  return { title: item.title };
}

export default function ItemRoute({ loaderData }: Route.ComponentProps) {
  return <ItemDetail title={loaderData.title} />;
}
```

The example assumes a public read. For a protected route, resolve the actor
in the handler or server middleware and pass the actor to the use case for
resource-level authorization. Matched loaders can run in parallel or be
requested independently, so authorization must cover each protected handler.
In React Router v8 use the typed route `url` for application path and query
parameters and `request.url` for the raw inbound URL, which can include router
details such as `.data`.

[Data loading](https://reactrouter.com/start/framework/data-loading)
[Actions](https://reactrouter.com/start/framework/actions)
[Route module types](https://reactrouter.com/explanation/type-safety)
[Server-only modules](https://reactrouter.com/api/framework-conventions/server-modules)
[v8 request URL and context changes](https://reactrouter.com/upgrading/v7)

## Add an HTTP resource route when an HTTP consumer needs one

A resource route exports a `loader` or `action` without a default component.
Use it for JSON clients, webhooks, or downloads. When UI loaders and actions
share a server use case with the resource route, call that use case directly
from each server entry point.

- Use resource-shaped URLs such as `/api/items/:itemId`. Handle `GET` in a
  `loader` and supported `POST`, `PUT`, `PATCH`, or `DELETE` methods in one
  `action` for the resource. Branch on `request.method` in the action and
  return `405` with an `Allow` header for unsupported methods it receives.
  Treat `HEAD`, `OPTIONS`, and CORS according to the endpoint contract and
  runtime adapter.
- Validate the request and map application outcomes at the HTTP boundary. Use
  `Response.json(payload, init)` for JSON responses to HTTP consumers and
  `new Response(null, { status: 204 })` for a successful empty response.
  A UI form or fetcher targeting a resource route can use `data()` for its
  React Router response.
- Keep raw browser `fetch` calls in the calling adapter. Trigger revalidation
  explicitly after raw `fetch` mutations that change router-owned data. For a
  link to a file or other resource, use a normal anchor or `<Link reloadDocument>`.
- Verify the actual HTTP status, headers, and body with a direct request. Use a
  router-driven navigation or submission to verify the page flow separately.

[Resource routes](https://reactrouter.com/how-to/resource-routes)
