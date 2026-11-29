# Layout and Module Placement

Use the [canonical layout](../SKILL.md#canonical-layout) for new code. In an
established app, find the equivalent owners first. Move existing code when the
change warrants it and avoid creating a parallel structure for the same role.

Decide which module owns each addition or move before writing it. Keep
feature-specific code with the feature. Introduce a directory when there is a
clear responsibility for it, and keep generic utilities and constants with
their closest owner.

| Need | Default owner under `app/` |
| --- | --- |
| Root document and providers | `root.tsx` |
| Framework Mode route configuration and modules | `routes.ts` and `routes/` |
| Feature UI, reusable UI primitives | `components/<feature>/` and `components/shared/` |
| Reset, fonts, and app-wide theme CSS | `styles/` |
| Feature-wide interaction state, handlers, and view models | `lib/client/usecase/<feature>/` |
| Browser or HTTP adapters | `lib/client/infrastructure/browser/` or `api/` |
| Request-time dependency assembly | `lib/server/composition.server.ts` or a feature-specific server-only factory |
| Server orchestration | `lib/server/usecase/` |
| Storage, configuration, and external services | `lib/server/infrastructure/` |
| Entities, values, policies, and repository ports | `lib/domain/` |
| Transport schemas deliberately shared by client and server | `lib/contracts/` when warranted |

Use the app's routing convention for route modules, including `root.tsx`.
Standalone components use names such as `ProfileSummaryCard.tsx` with a
matching primary export. In a CSS Modules project, use a sibling module for
component-owned CSS. Name ordinary TypeScript modules for the responsibility they
represent, such as `ordering-policy.ts` or `order-repository.server.ts`.
See [component conventions](component-file-and-css-module-rules.md).

A single Hook or function is enough for many interactions. For larger
features, colocate `state.ts`, `reducer.ts`, `selectors.ts`, or `handlers.ts`
only as responsibilities emerge. Expose one deliberate feature entry point and
keep other features out of its internals. Promote a component to `shared/`
when its props and behavior are feature-agnostic.

Resolve import cycles by moving genuinely shared pure behavior to its owner,
injecting a dependency, or merging an artificial split. See
[boundary and contract rules](boundary-and-contract-rules.md) for allowed
edges.
