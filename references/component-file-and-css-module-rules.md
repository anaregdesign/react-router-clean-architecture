# Component Files and Styling

## Component and Route Files

Export one named React component per component file under `app/components/`.
Match the file name to the export, such as `ProfileEditorForm.tsx` and
`ProfileEditorForm`. Keep its props type nearby and move a meaningful private
subview into its own file when it needs independent state, effects, or reuse.
Keep feature-specific components in their feature directory and share
components only once their API is feature-agnostic.

Framework files use React Router naming and exports. A FlatRoute module such
as `settings.profile.tsx` can export a default route component alongside
`ErrorBoundary` and `HydrateFallback`. `app/root.tsx` can also
export `Layout`. Keep these exports as thin adapters and extract reusable
rendering into `app/components/`. Follow the framework conventions for
`entry.client.tsx` and `entry.server.tsx`. Resource routes without JSX can
use `.ts`.

[React Router route module exports](https://reactrouter.com/start/framework/route-module) ·
[React Router root route](https://reactrouter.com/api/framework-conventions/root.tsx)

## Component Libraries

Use the project's established component library, icon set, theme, and styling
conventions. When a new project needs a library, choose one that covers its
controls and accessibility requirements. Compose the library's form, status,
dialog, and menu primitives first. Install a theme provider where the library
requires one. Use its tokens or styling API for theme-aware variants.

Keep labels, instructions, validation, and critical status available during
keyboard and touch interaction. Use tooltips for optional information.

## Component-Owned CSS

In projects using CSS Modules, put custom layout or presentation rules in
one sibling file such as `ProfileEditorForm.module.css`. Import the module as
`styles` and apply its classes through that object. Components styled entirely
with library primitives or tokens need no CSS Module. Follow established project
styling, including an existing utility framework, when editing an app.

Keep styles scoped to the owning component. Use role-based class names and
the project's casing convention. Put responsive layout rules in the owning
style module and choose breakpoints based on the content. Use inline styles
for runtime values such as a width derived from measurement.

Load project-wide resets, fonts, and base styles at the documented root or
entry point. Keep feature rules scoped and use documented theme APIs for
component-library customization.

Use [verification gates](verification-gates.md) to check the component shape
and relevant rendered behavior.
