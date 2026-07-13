# Review Checklist

The full audit checklist for SvelteKit form workflows. Each item has a detection
heuristic and a remediation pointer. Work top to bottom, cite real paths, and feed
the findings into the output format in `SKILL.md`.

## Inventory
- [ ] List every `+page.server.ts` exporting `actions`. Note default vs named.
- [ ] List every `<form>` in `.svelte` files and map it to an action (implicit
  default or `?/name`).
- [ ] List every `+server.ts` used as a form or mutation target, and identify its
  clients (browser only, or external).
- [ ] Note the `@sveltejs/kit` and `svelte` versions and adapter from
  `package.json`/lockfile.

## Validation (references/validation.md)
- [ ] Every action validates the inputs it uses, on the server, before acting.
- [ ] No rule exists only client-side. Native/JS validation is UX, not control.
- [ ] Field errors are returned keyed by field for accessible rendering.
- [ ] Returned `values` exclude passwords, tokens, and secrets (no blanket
  `Object.fromEntries(data)` with sensitive fields).
- [ ] Coercion is explicit (numbers, booleans, checkboxes, multi-value fields).

## Authorization and trust (references/security-checklist.md)
- [ ] Every mutating action authorizes the caller for the specific resource.
- [ ] Identity comes from `event.locals`/session, never from the payload.
- [ ] No hidden field (`userId`, `role`, `price`, `tenantId`) is trusted.
- [ ] Layout guards are not the only protection for mutations.

## Progressive enhancement (references/progressive-enhancement.md)
- [ ] Each form has `method="POST"` and a real action target.
- [ ] Inputs have `name` attributes; submit is a real submit, not a click handler.
- [ ] The form works with JavaScript disabled (validation, errors, redirect).
- [ ] `use:enhance`, if present, preserves the baseline and follows redirects.
- [ ] The no-JS and enhanced paths produce the same outcome.

## Accessibility (references/accessibility.md)
- [ ] Every input has a programmatic label; groups use fieldset/legend.
- [ ] Errors use `aria-invalid` and `aria-describedby`.
- [ ] Focus moves to the first error (or a summary) after a failed submit.
- [ ] Errors are announced (live region or focus move); an error summary exists for
  the no-JS path.
- [ ] Errors are not signaled by color alone.
- [ ] Useful `autocomplete` values are set (email, current/new-password, one-time-
  code).

## Failure and redirect behavior (references/form-actions-guide.md)
- [ ] `fail` is used for user-correctable errors; `error` only for exceptional
  conditions; `redirect` for post-success.
- [ ] Redirect-after-post is present for mutations (303).
- [ ] Redirects sourced from user input are validated (no open redirect).

## Mutations and transactions
- [ ] Multi-write operations that must be atomic use a transaction.
- [ ] Cross-system writes (external payment/email) are designed for partial failure
  (idempotency, reconciliation), not assumed atomic.

## Security controls (references/security-checklist.md)
- [ ] Session/auth cookies set `httpOnly`, `secure`, `sameSite`, scoped `path`.
- [ ] CSRF reasoning is explicit; endpoints outside the origin check are protected.
- [ ] Abuse-prone actions (login, reset, signup) have rate limiting.
- [ ] File uploads enforce size, byte-level type, safe names, and safe storage.
- [ ] Duplicate submission is prevented (redirect-after-post, disabled submit,
  idempotency key for high-stakes actions).
- [ ] Auth/reset messages do not enable account enumeration.
- [ ] Passwords are hashed in a server-only service; secrets stay under
  `$lib/server`.
- [ ] Logs do not contain passwords, tokens, session cookies, or raw bodies.

## Structure and maintainability (references/anti-patterns.md)
- [ ] Actions are thin (validate, authorize, call service, return).
- [ ] No large action files carrying domain logic inline.
- [ ] No duplicated validate/mutate blocks across actions.
- [ ] No manual JSON endpoint reimplementing an ordinary form.
- [ ] No deprecated patterns (`$app/stores` where `$app/state` is expected, pre-
  actions hacks, Svelte 4 store form state in a runes project).

## Testing (references/test-matrix.md)
- [ ] Server actions have unit tests (validation, authorization, failure paths).
- [ ] End-to-end tests cover the no-JS submit path.
- [ ] End-to-end tests cover the enhanced path and confirm parity with no-JS.
