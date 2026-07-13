# Version Verification

## Verification date and method

- Verification date: 2026-07-13 (current calendar year 2026).
- Method: official Svelte and SvelteKit documentation and repositories checked via
  web on the date above. See `references/official-sources.md` for the exact pages.

If documentation access is unavailable at run time, the agent must re-verify and
must not claim current-year verification. State clearly in the review output when
live docs were not reachable, and fall back to conservative, version-neutral
guidance until they can be confirmed.

## Verified stable versions

- Svelte: 5.56.4
- SvelteKit (`@sveltejs/kit`): 2.69.2
- Build tooling: Vite 8 (SvelteKit requires vite ^8.0.12)

Do not hardcode these version numbers inside prose recommendations. Prefer phrasing
such as "in the current stable SvelteKit". These pinned numbers exist here (and, if
useful, in README badges) as the record of what was verified.

## Classification relevant to form workflows

### Stable (recommend by default)
- Form actions in `+page.server.ts`: `default` and named actions.
- `fail`, `redirect`, and `error` from `@sveltejs/kit`.
- Progressive enhancement via `use:enhance` from `$app/forms`.
- `event.cookies` for reading and setting cookies with attributes.
- `event.locals` populated in `hooks.server.ts` for auth/session.
- Server-only modules (`$lib/server/`, `*.server.ts`) as the trust boundary.
- The `$env` modules (`$env/static/private`, `$env/dynamic/private`, and the
  `PUBLIC_`-prefixed public variants) for configuration and secrets.
- `$app/state` for `page.form` and related reactive page data (requires runes).
- Runes (`$state`, `$derived`, `$effect`, `$props`, `$bindable`) as the reactivity
  model, usable in `.svelte` and `.svelte.ts` files.
- The built-in cross-origin (Origin/CSRF) check for form submissions.
- Testing: Vitest (unit and component, the latter via Vitest browser mode with
  vitest-browser-svelte) and Playwright (end to end).

### Experimental (opt-in; do not recommend as a production default)
- Remote functions (`query`, `form`, `command`, `prerender` in `.remote.ts`),
  available behind a config flag since SvelteKit 2.27. They offer an alternative
  way to express data and mutations, including a `form` primitive. Present them as
  an experimental option, clearly labeled, not as the default for production forms.
  A separate skill covers them in depth.

### Deprecated (flag, do not recommend)
- `$app/stores`: superseded by `$app/state` (which requires runes) and subject to
  removal in a future major. When reviewing, flag `$app/stores` usage for form/page
  state and suggest `$app/state`.

## Re-verification guidance

Before giving concrete API advice, confirm the current state of these features in
the official docs, because stability classifications and APIs change between
versions. Treat this file as the record of one point-in-time verification, not a
permanent source of truth.
