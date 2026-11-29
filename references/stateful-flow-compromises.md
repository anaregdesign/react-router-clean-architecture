# Stateful Client Flows

Use Router loaders, actions, and fetchers for ordinary request lifecycles.
For a multistep wizard, a live session, streaming chat, or playback, keep
additional coordination in the owning
`app/lib/client/usecase/<feature>/`. Choose the smallest mechanism that can
own the full lifecycle.

- Use a reducer when a screen owns transitions across several related states.
- Use a feature controller when a session owns resources such as a stream,
  WebSocket, audio handle, or timer. Define how it starts, stops, replaces
  an active operation, and disposes of its resources.
- Use React state or context for state shared within a React subtree. Use
  `useSyncExternalStore` when subscribing to an external store. Return a
  stable snapshot while its data is unchanged. For SSR or build-time
  rendering, provide matching server and hydration snapshots or defer the
  subscribing view until the client.
  [React external stores](https://react.dev/reference/react/useSyncExternalStore)

Keep durable state such as messages, wizard answers, and playback bookmarks
distinct from active request state and live infrastructure handles. Keep
transport and browser APIs behind their adapters. Model user events and
transport outcomes explicitly, with pure reducer transitions when used.
Dispose of subscriptions and handles when the owner ends.

When new intent supersedes a request, cancel the old work when possible and
check request or session identity before applying results. Verify that a
late response, stream chunk, or retry timer cannot restore an obsolete state.
For server writes, follow the concurrency rules in
[view state](view-state-and-handler-patterns.md).
