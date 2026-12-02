# Implementation patterns

## Separate state by lifetime

| State | Usual owner | Revisit behavior |
| --- | --- | --- |
| Selected tab or public filter | URL or SvelteKit history state when it should travel with a link or history entry | Restore from the destination URL or entry |
| Scroll, disclosure, small drafts | Mounted view or entry-level snapshot when appropriate | Restore the same place. Avoid sensitive content in persisted snapshots |
| Last successful read | Existing feature controller, shared state or common layout | Render immediately and revalidate |
| Pending mutation | Entity or feature controller | Preserve pending UI across navigation and reconcile the authoritative result |
| Long-running work | Backend job owner with a small client status read | Reattach by job ID and keep navigation independent |

For example, a results view can keep rows and selection in a feature store and fetch fresh rows in the background. If a long-running export starts from that view, its backend job ID and progress can outlive the results component. Group related fields into cohesive feature state and distinguish retained browser state from confirmed server state. Schedule the next poll after the previous read settles if faster ticks would create overlap.

## Follow the delay

| Observation | Inspect first |
| --- | --- |
| Back waits for a data response | SvelteKit route loads, URL dependencies, and invalidation. Cached child state cannot bypass a blocking load |
| Back leaves the dashboard or skips the previous tab | Tab actions that only change a component variable. Add shallow history only if tabs should be navigable history entries |
| Modal opens after a long main-thread task with no pending read | Conditional teardown, list creation, focus or layout work. Retain the useful view if that fits its lifetime |
| Returning after a hidden tab uses a burst of requests | Visibility listeners, reconnects, interval overlap, and blanket invalidations |
| Controls flash empty even on a warm return | Refresh code that clears data, throws away the last result, or swaps a populated subtree for a loading branch |
| Cached rows are present and the view still stalls | Whole-list sorting, grouping, payload normalization, unchanged keys with wholesale object replacement, or hidden subscribers |

## Revalidate and reconcile

1. Key the data by every input that changes its meaning, including account and query scope when applicable. Seed the last successful value from existing route data if suitable.
2. On entry, restore the last view state and show the snapshot. Begin revalidation as a separate operation. Associate the response with the key and generation that started it. If commits are expensive, make room for the retained view to paint before applying them.
3. Reuse the keyed in-flight read for duplicate triggers. When a concurrent write or change event makes the current read insufficient, coalesce a follow-up instead of silently dropping that event.
4. Merge valid results by ID or revision, preserving unchanged objects. Keep pending local changes until their write settles or explicitly wins reconciliation. Handle newly added and deleted entities as well as edits.
5. Keep the last successful value through failures and clearing a request's pending status. Remove access to cached data on logout or scope changes where authorization requires it.

Prefer a cheap version, changed-ID, or job-status read when the server already has a reliable source for it. Keep an authoritative fallback for missed events. Version the snapshot against the backend so reconnect and browser return can share the same catch-up logic.

## Keep route loads out of a warm return

An awaited server load delays any navigation that needs its result. A browser cache cannot satisfy that server read. If the list and detail share a layout, keep the list's last successful read in an owner under that layout and let the detail load its own critical data. For routes that must remain separate, keep a session-scoped client snapshot and move noncritical freshness work behind a client revalidation call. Keep load functions free of store writes and preserve essential cold-entry, authentication, and deep-link behavior. Capture only compact entry state in a history snapshot.

## Choose how to keep the view

- Keep results warm in the shared owner if rebuilding the DOM is cheap. Keep a heavily revisited, expensive board mounted when benchmarks justify its memory cost and inactive work can be paused. Use stable keys for lists. For replace-only API arrays in Svelte 5, consider `$state.raw` if deep proxies add measurable work.
- Keep backend work independent of view mount and unmount. For long jobs, start once and read progress separately. Use one owner for the subscription, poll, or stream, and reconnect to existing work by ID.
- Give small per-row or per-feature data its own refresh boundary where the UI can load it independently. Keep full reloads for cases where the current snapshot cannot be reconciled safely.

## Verify the fix against real interactions

Use normal entry points. Delay or fail read requests in a fixture or safe test environment. Capture the interaction-to-usable-view time and request completion independently. Compare first entry and repeated visits with realistic list sizes. Verify focus and interaction with keyboard and mouse, restored scroll and drafts, background completion, and protection against stale replies. Check that a display-only path cannot launch a duplicate write or job.

Use the installed SvelteKit version's documentation for [state management](https://svelte.dev/docs/kit/state-management), [data loading](https://svelte.dev/docs/kit/load), [shallow routing](https://svelte.dev/docs/kit/shallow-routing), and [snapshots](https://svelte.dev/docs/kit/snapshots).
