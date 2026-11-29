# Dependency Injection, Lifetime, and Side Effects

Use explicit function parameters or constructor injection for use-case
dependencies. Assemble concrete adapters in a `.server` composition module
or an existing server entry point. Adopt a DI container when the app's
existing wiring or complexity benefits from one.

- Share concurrency-safe, expensive clients such as connection pools if the
  runtime supports reuse.
- Scope principal, tenant, correlation data, and request caches to the
  request. Pass those values explicitly to the use case. Use the installed
  version's Router middleware context at the edge when the app already uses
  it.
- Create transaction-bound adapters for the active transaction and keep them
  inside its lifetime. Make transaction ownership explicit when a use case
  coordinates multiple writes.

Use cases decide when a notification, job, or indexing update is needed.
Adapters perform the side effect. Where a durable write and a follow-up
effect must survive retries together, use an established transactional
outbox or equivalent mechanism. Keep schema migration and seeding in the
project's explicit operational commands.

For architecture migrations, update the relevant callers and checks in
working increments. Preserve compatibility where real consumers need a
transition. See [incremental refactoring](hotspot-refactor-workflow.md).
