# Hotspot Refactoring

Use this for a route, component, or use case that has accumulated unrelated
responsibilities. Prioritize correctness risk, recurring changes, and
boundary violations. File size can help locate candidates.

1. Trace the normal entry point and callers. Identify which responsibilities
   belong to transport, UI, interaction state, application rules, domain, and
   adapters. Record observable behavior such as URL shape, status and error
   data, pending states, write ordering, and cancellation.
2. Choose one seam with a clear owner in the
   [module layout](layout-and-module-placement.md). Use existing tests to
   establish the behavior and add a focused characterization check when a
   regression would otherwise go unnoticed.
3. Move the responsibility while preserving the public entry point and
   contracts. Keep a route's framework exports in place, including their
   generated types and server/browser split. Inject dependencies at the seam
   when it makes lifetimes or coupling clearer.
4. Run the affected checks before moving another seam. Confirm that no new
   cycle or browser import of server-only code appeared. Use the
   [verification gates](verification-gates.md) for the final review.

A route that queries an ORM and applies business rules can delegate its
storage access to a repository and its decision to a server use case while
preserving the response contract. A view that owns search and retry logic can
first use the Router's lifecycle state, then extract any remaining
feature-specific coordination. Keep private helpers local when extraction
would only add a layer of calls.
