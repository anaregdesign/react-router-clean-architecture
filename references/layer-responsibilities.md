# Layer Responsibilities

Use this alongside [module placement](layout-and-module-placement.md) and
[boundary rules](boundary-and-contract-rules.md).

## Routes

A Framework Mode route module is an edge that can have both browser and server
exports. Browser exports compose screens and coordinate Router primitives.
Server exports parse requests and delegate to application use cases. Keep the
boundary explicit so the Router can split the build. See
[FlatRoute and HTTP](flat-route-rest-api-guidelines.md).

## Client

- Feature components render props and handle presentation details such as
  focus, popovers, or simple local state. Shared components expose
  feature-agnostic props.
- Client use cases own coordinated interaction behavior, view model
  preparation, and client-only orchestration. Start with the Router's data and
  mutation lifecycle. See [view state](view-state-and-handler-patterns.md).
- Client adapters own browser integration and HTTP boundaries. Parse external
  responses and expose typed results. A browser API adapter may use an
  explicitly browser-compatible SDK. Database drivers and privileged SDKs
  belong on the server. Add a client repository abstraction when offline or
  multi-source behavior benefits from the seam.

In an app with its own React Router server, route reads normally use a
loader and call a server use case directly. An external-backend SPA normally
uses a client loader with a browser HTTP adapter. Both can reuse domain
concepts when those concepts are browser-safe.

## Server

- Server use cases coordinate repositories, enforce application permissions,
  invoke domain rules, and choose when side effects happen. They accept
  inputs and return outcomes independent of HTTP and ORM APIs.
- Server infrastructure implements repository ports, talks to external
  systems, maps storage and SDK data, and owns server configuration. Keep
  privileged clients behind the `.server` build boundary.
- Server composition assembles the concrete adapters and passes them to
  use cases with the right lifetime. A request-scoped repository may wrap a
  shared pool or a request-scoped transaction.

A deployed React Router server runs request-time handlers. A static build
can execute server-only code through an allowed build-time loader. Inspect
[bootstrap and runtime choices](project-bootstrap.md) for those cases.

## Domain

Entities enforce behavior and invariants tied to identity. Value objects
represent validated values. Use policies or pure domain services for rules
that span concepts. Keep the repository ports in the domain and describe the
operations the application needs in domain terms. See
[domain modeling](domain-modeling-and-type-rules.md).
