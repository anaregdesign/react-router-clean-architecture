# Boundaries and Contracts

## Dependency Edges

- Route UI composes components and client use cases. A route's server exports
  can call a server use case through a server-only composition module.
  Client exports can call browser-safe adapters.
- Feature components receive view-ready props and send user intents back to
  the owner. Shared UI depends only on UI primitives and browser-safe helpers.
- A client use case can call a client adapter for transport or browser APIs.
  A server use case calls injected repositories or gateways. Infrastructure
  implements these contracts and maps external data into owned shapes.
- Domain business rules and repository ports depend only on other domain code.
  Both sides can import deliberately shared transport schemas at their edges.

A directory named `server/` does not protect the browser bundle. Put
server-only dependencies under a Framework Mode `.server/` directory within
the app directory or mark the modules themselves `*.server.ts`. Keep them out
of browser-reachable components, client exports, and mixed barrel files. Route
modules remain ordinary modules and may reference server-only dependencies
from exports that run on the server. Check the production build when changing
this graph. [React Router server modules](https://reactrouter.com/api/framework-conventions/server-modules)

## Contract Ownership

Keep server and client transport shapes with their route or API adapter. When
both sides intentionally share a runtime schema, place it in a narrow,
browser-safe contract module such as `app/lib/contracts/items.ts`. Prefer
generated contract artifacts when an external API already publishes a schema.
Keep HTTP concepts out of domain models and avoid a catch-all contracts file.

| Layer | Validates or maps |
| --- | --- |
| Inbound route or API adapter | Untrusted input, content type, parameters, and transport shape |
| Application use case | Permissions, operation-specific preconditions, and workflow rules |
| Domain | Invariants that hold regardless of entry point |
| Infrastructure | External responses and persistence constraints |

Resolve the principal at the server edge and pass it explicitly. Each
protected operation needs request-time authentication and resource-level
authorization. A parent loader can run in parallel with child loaders and
does not protect them. Use the app's middleware or a shared authentication
helper for protected requests and enforce operation-specific access in the
use case. [React Router data loading](https://reactrouter.com/start/framework/data-loading)

Map application, domain, and infrastructure errors into HTTP outcomes at the
route boundary. Expose expected validation and conflict details through the
transport contract. Keep internal error details and sensitive fields out of
responses.

Map persistence and domain objects to intentionally exposed read models.
React Router can carry supported rich values in route data. Explicit JSON APIs
need JSON-compatible shapes and clear representations for dates, identifiers,
and money. Keep runtime handles and domain class behavior at their source.
