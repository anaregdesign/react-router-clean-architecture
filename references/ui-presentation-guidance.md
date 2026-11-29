# UI Presentation

Use the project's [component and styling conventions](component-file-and-css-module-rules.md)
and verify the affected flow with [Playwright](playwright-ui-verification.md).

## Charts

Choose marks that fit the question. Use lines for trends and bars for discrete
comparisons. Show units, time range, and series labels where users can read
them. Avoid encoding meaning by color alone. Provide a text summary and an
accessible route to exact values when the task requires them. Use tooltip
content for supplemental detail and make interactive controls usable by
keyboard and touch. Respect reduced-motion preferences for animation.

Keep analytical transformations such as grouping and drill-down in the
owning use case when they encode feature behavior. Keep visual formatting and
layout in the chart component. Share a chart wrapper when it has a stable,
feature-agnostic purpose.

## Responsive Layout

Use fluid grid or flex layouts and let content drive breakpoints. Keep
viewport-dependent layout in scoped styles. Use a browser adapter or client
use case when viewport state changes feature behavior or data loading.

Verify that ordinary vertical-scrolling content reflows at 320 CSS pixels
without loss of information or functionality. If a dense table or chart needs
two-dimensional layout, scope scrolling to that surface and retain nearby
labels and controls. Check that persistent headers, footers, and dialogs
leave primary actions and validation visible.
[WCAG reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)

Provide visible focus and reachable controls. Aim for pointer targets at
least 24 by 24 CSS pixels. For smaller controls, check the applicable
spacing or other exceptions in WCAG 2.2 SC 2.5.8, with larger targets where
practical for important actions.
[WCAG target size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
