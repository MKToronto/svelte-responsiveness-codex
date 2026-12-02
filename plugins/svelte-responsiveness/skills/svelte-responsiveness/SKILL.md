---
name: svelte-responsiveness
description: Audit or improve Svelte and SvelteKit interactions that wait on data or rebuild previously visited views. Use for slow tab switches, browser Back or Forward, reopening panels, dashboard return, excessive invalidation, and UI stalls during background refresh.
---

# Svelte Responsiveness

Show the last useful state immediately, preserve the user's place, and reconcile with the authoritative backend in the background. This is a cache-first view with stale-while-revalidate behavior. It works with existing Svelte stores, Svelte 5 shared state, or a route-scoped data cache. Follow the official Svelte skills and docs, when available, for compiler, reactivity, routing, and accessibility details.

## Trace the interaction

- Find the actual event and follow it to the first usable frame. Identify the history entry, the component's lifetime, the lifetime of its data and UI state, and the point at which the user can interact.
- Distinguish a same-page tab, a full SvelteKit route transition, a browser history traversal, a modal reopen, and a tab-visibility return. Measure cold and warm paths separately. A detached request can still coincide with expensive list creation, layout, or synchronous reconciliation.
- Check what already exists before adding a cache. A component may have the rows and still destroy its DOM on close. A store may retain the rows while a blocking route load still delays navigation. Look for remounts, broad invalidation, duplicate requests, and hidden views updating on every tick.

## Choose the smallest effective change

- Preserve display data, UI state, and in-progress work with lifetimes suited to each. Keep filters, selected items, scroll, and small unsaved drafts where the relevant view or history entry can restore them. Reuse the existing store or owner where possible. Create per-session or layout-scoped state and keep per-user data out of server-side module singletons.
- On a warm return, reveal the last successful data and usable controls first. Keep content on refresh failure and show a local retry or stale indicator when freshness matters. Cold entry can use a truthful loading or empty state with an appropriate critical data path.
- Revalidate independently. Coalesce identical reads by key, reconcile changed entities by stable ID, and leave unchanged row references alone. Drop late results that belong to an old view, session, filter, authoritative revision, or pre-edit state. If an update lands during a read, preserve the edit and schedule a follow-up when needed.
- For same-page substates that should participate in history, use the installed SvelteKit version's shallow history APIs and preserve deep-link and reload behavior. For actual route returns, check the common layout lifetime and the awaited route-load path. Use snapshots or URL state for small view details when appropriate.
- Retain an expensive mounted subtree only when profiling shows remounting matters. Keep hidden UI inert and pause view-only polling, observers, or heavy derivations where appropriate. Let intentional work and authoritative updates continue in their existing owner.
- Preserve the backend's authorization, write validation, and job ownership. UI feedback may be immediate. Mark saves and irreversible actions as confirmed only after the authoritative response. Avoid weakening submit gates to make the view feel faster.

## Verify

Artificially slow the read and exercise repeated Back and Forward, tab switches, or panel reopens. Check the first usable frame, retained scroll and draft state, updated data after the reply, and request counts. Exercise an error, rapid changes of scope, and an edit during a read where applicable. Confirm that view-only work stops when hidden while intended jobs keep running. Report what remains on the cold path and any memory or history trade-off.

Read [implementation patterns](references/patterns.md) when choosing a state boundary, translating the pattern to SvelteKit, or testing the result.
