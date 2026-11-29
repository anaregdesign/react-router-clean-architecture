# View State and Handler Patterns

## State Ownership

| State | Owner |
| --- | --- |
| Shareable filters, sorting, pagination, and selections | URL search parameters or route params |
| Route data and mutation results | `loader`/`action` or `clientLoader`/`clientAction` |
| Navigation and inline submission state | `useNavigation` and `useFetcher` |
| A view-local toggle or unshared draft | The owning component |
| Coordinated draft, interaction transitions, or client-only effects | The owning client use case |

Use `Form` when the submission should navigate or change history. Use
`fetcher.Form` when it should stay on the same page. Read pending and
optimistic state from the relevant navigation or fetcher, including submitted
form data when appropriate. Let React Router revalidate after its mutations.
When an existing cache owns a resource, define how it invalidates before
adding another cache or mirroring loader data in local state.
[React Router state management](https://reactrouter.com/explanation/state-management)

Compute view data from current props, route data, and local state. Reserve
Effects for external synchronization and clean up subscriptions. Route an
event-triggered side effect through its handler.
[React guidance on Effects](https://react.dev/learn/you-might-not-need-an-effect)

## Nontrivial Interactions

Add a feature-local Hook or controller when multiple transitions share state,
when async operations require coordination beyond the Router lifecycle, or
when preparing view models needs substantial logic. Start with one module.
Extract `state.ts`, `reducer.ts`, `selectors.ts`, or `handlers.ts` when each
has a meaningful responsibility.

Name reducer events after intent or outcome, such as `draftEdited` or
`submitFailed`. Keep selectors and reducers pure. Give handlers explicit
access to the dependencies they coordinate. Call Hooks statically and inject
plain data or adapters into them for testing. Let the component render
view-ready props and emit intents. See
[component conventions](component-file-and-css-module-rules.md) and
[stateful flows](stateful-flow-compromises.md).
[React rules for Hooks](https://react.dev/reference/rules/react-calls-components-and-hooks)

React Router handles common navigation and fetcher races. For independent
async reads, propagate cancellation to adapters and keep stale completions
from updating current state. A canceled browser request can still execute on
the server. Use idempotency, transactions, or version checks where the
operation's write semantics require them.
[React Router race conditions](https://reactrouter.com/explanation/race-conditions)
