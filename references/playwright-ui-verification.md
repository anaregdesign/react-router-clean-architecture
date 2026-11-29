# Playwright UI Verification

Use this workflow for changes to rendered UI, interactions, or responsive
layout. Start the app with its existing start script and use the repository's
Playwright configuration when present. The Playwright browser integration can
provide a targeted check when the app has no Playwright test suite. For changes
to routing, rendering mode, or build behavior, point the relevant checks at
the production output described in [verification gates](verification-gates.md).

1. Open the real route with test data. Exercise the changed user task from
   its normal entry point and verify the visible outcome.
2. Exercise the states relevant to the change, such as validation failure,
   pending submission, empty results, permission limits, or recovery after an
   error. Use existing fixtures to make these states reproducible.
3. For layout changes, inspect desktop and a representative narrow viewport.
   Check for unexpected horizontal scrolling, clipped controls, and obscured
   validation. Check orientation or touch emulation when the interaction
   depends on it.
4. For interaction changes, verify accessible names, focus order and
   visibility, and keyboard operation. Confirm that required guidance, errors,
   and critical chart information are available without hovering.
5. Rerun the affected flow after fixes. Capture a screenshot for material
   visual changes or a trace when it helps diagnose a regression.

Prefer role and label locators and web-first assertions. Wait for a meaningful
condition such as a visible status, URL change, or updated form value. Use the
project's fixtures and supported browser projects. If adding test coverage,
set up and tear down each test's data so tests can run independently.

Report the route, conditions, and viewport or browser that you tested. Preserve
browser or test-runner failures in the verification result.

[Playwright best practices](https://playwright.dev/docs/best-practices) ·
[Playwright web server configuration](https://playwright.dev/docs/test-webserver)
