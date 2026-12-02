# Svelte Responsiveness Codex

Responsive navigation and background refresh for Svelte 5 and SvelteKit.

A Codex plugin for Svelte apps that feel slow when you switch views, press Back, or reopen a dashboard panel. The skill shows how to restore the last useful view immediately while requests update it in the background.

Use it alongside the official Svelte skills. The official tooling covers Svelte and SvelteKit APIs, compiler diagnostics, and reactivity. This plugin focuses on the architecture of a fast return, from state ownership and browser history to refreshing only the data that changed. [Official Svelte AI tooling](https://svelte.dev/docs/ai/overview)

For example, a results page can keep its rows, filters, and selection in an existing Svelte store or in Svelte 5 shared state. When someone returns from a detail page, it shows the last successful results and refreshes them in the background.

## Install in Codex

From the repository root, using a Codex CLI with plugin commands installed, run the following.

```sh
codex plugin marketplace add .
codex plugin add svelte-responsiveness@svelte-responsiveness-local
```

Start a new Codex session. Open the Svelte project you want to review and invoke the skill by name or describe the slow interaction.

> Use Svelte Responsiveness to trace what happens when I press Back from the detail view. Keep the list, filters, and scroll position, and refresh the data in the background. Verify it with a delayed server response.

The repository includes a local marketplace and a skills-only plugin. [Codex plugin packaging and local marketplaces](https://developers.openai.com/plugins/build/plugins#install-a-local-plugin-manually)

## What the skill checks

- Whether the delay comes from route loading, rebuilding the UI, or applying updates to a large view.
- Which state should follow the browser history entry and which should outlive an individual view.
- How to preserve the last successful data while handling slow responses, errors, and edits in flight.
- Whether hidden views can pause their own refresh work while active backend jobs continue.

[Read the skill](plugins/svelte-responsiveness/skills/svelte-responsiveness/SKILL.md) or see its [implementation patterns](plugins/svelte-responsiveness/skills/svelte-responsiveness/references/patterns.md).
