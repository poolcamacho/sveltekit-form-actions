# Official Sources

The official documentation and repositories consulted for this skill, with a one-
line note on what each covers. Prefer these over memory or third-party posts when
giving concrete API advice, and re-verify at run time (see
`references/version-verification.md`).

## SvelteKit documentation
- https://svelte.dev/docs/kit : SvelteKit documentation root.
- https://svelte.dev/docs/kit/form-actions : form actions, default and named
  actions, `fail`, `redirect`, and progressive enhancement with `use:enhance`. The
  primary source for this skill.
- https://svelte.dev/docs/kit/load : `load` functions that feed form pages data.
- https://svelte.dev/docs/kit/errors : error handling, `error`, and `fail`
  semantics.
- https://svelte.dev/docs/kit/hooks : `hooks.server.ts` for auth, `event.locals`,
  and a place for rate limiting.
- https://svelte.dev/docs/kit/server-only-modules : the server/client trust
  boundary (`$lib/server`, `*.server.ts`).
- https://svelte.dev/docs/kit/@sveltejs-kit#Cookies : the `cookies` API and
  attributes.
- https://svelte.dev/docs/kit/configuration#csrf : the built-in cross-origin
  (CSRF) protection and its configuration.
- https://svelte.dev/docs/kit/$env-static-private : private environment variables
  and secret handling.
- https://svelte.dev/docs/kit/state-management : per-request state and avoiding
  shared module-scope state leaks.
- https://svelte.dev/docs/kit/project-structure : where server code and services
  belong.

## Svelte documentation
- https://svelte.dev/docs/svelte : Svelte documentation root.
- https://svelte.dev/docs/svelte/what-are-runes : runes, the current reactivity
  model used in form components and `.svelte.ts` modules.

## Repositories and release notes
- https://github.com/sveltejs/kit : SvelteKit source, issues, and releases.
- https://github.com/sveltejs/svelte : Svelte source, issues, and releases.
- https://github.com/sveltejs/kit/releases : SvelteKit release notes for verifying
  when features landed and their stability.
- https://svelte.dev/docs/kit/migrating-to-sveltekit-2 : migration guidance for
  breaking changes across the SvelteKit 2 line.

## Testing tools
- https://vitest.dev : Vitest, for unit and component tests.
- https://playwright.dev : Playwright, for end-to-end tests including a
  JavaScript-disabled context for the no-JS baseline.
