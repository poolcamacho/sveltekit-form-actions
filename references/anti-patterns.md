# Anti-patterns: Smells, Detection, and Remediation

Form problems that recur in SvelteKit codebases. Each entry covers what it looks
like, how to detect it, why it hurts, and how to fix it incrementally. Frame these
as tendencies to correct, not failures. Most come from a form growing past the
shape it started with, or from copying a pattern that skipped the server.

## Table of contents
- [Client-only validation](#client-only)
- [Trusting hidden fields](#hidden-fields)
- [Missing server authorization](#missing-authz)
- [Returning sensitive values](#returning-secrets)
- [Unrestricted file uploads](#uploads)
- [Business logic in the action](#logic-in-action)
- [Large action files](#large-actions)
- [Duplicate form handling](#duplicate-handling)
- [Manual JSON API for an ordinary form](#manual-json)
- [Broken progressive enhancement](#broken-pe)
- [Inaccessible error rendering](#inaccessible-errors)
- [Missing duplicate-submission protection](#no-idempotency)
- [Unsafe redirect (open redirect)](#open-redirect)
- [Missing CSRF reasoning](#csrf)
- [Incorrect cookie configuration](#cookies)
- [Deprecated form patterns](#deprecated)
- [Assuming optimistic UI is always safe](#optimistic)

## Client-only

**Looks like.** Validation in the component (`on:input`, a schema run in the
browser) with no matching check in the action.
**Detect.** The action reads `FormData` and acts without validating; the only rules
live in `.svelte` script or native attributes.
**Why it hurts.** Anyone can bypass the browser (curl, a modified page, a no-JS
submit) and send anything. The rule is not enforced.
**Fix.** Move the rules to the server action; keep client checks as UX. See
`references/validation.md`.

## Hidden fields

**Looks like.** `<input type="hidden" name="userId" value={user.id} />` (or
`role`, `price`, `tenantId`) read and trusted by the action.
**Detect.** The action derives identity or authority from `data.get(...)` instead of
`locals`/session.
**Why it hurts.** Hidden inputs are fully editable by the client. Trusting them lets
a user act as another, escalate privilege, or set their own price.
**Fix.** Read identity from `event.locals`, authoritative data from the server. Use
form fields only for genuine user input, validated.

## Missing authz

**Looks like.** A mutating action that checks the user is logged in (or checks
nothing) but not that they may act on this resource.
**Detect.** No ownership/role check between reading input and writing; relies on a
layout guard.
**Why it hurts.** Authentication is not authorization. A logged-in user editing
`/posts/123/edit` may not own post 123.
**Fix.** Authorize per action against `locals` and the resource. A layout guard
protects rendering, not the POST. See `references/security-checklist.md`.

## Returning secrets

**Looks like.** `return fail(400, { values: Object.fromEntries(data) })` where the
form has a password, or echoing a token back.
**Detect.** `fail`/return payloads that spread raw `FormData` or include password/
token keys.
**Why it hurts.** The value travels to the client and often into logs. A leaked
credential is the worst outcome of a form.
**Fix.** Return only safe fields; strip passwords and tokens explicitly. See
`references/validation.md`.

## Uploads

**Looks like.** An upload action that saves whatever arrives under the client
filename, with no size or type check.
**Detect.** No `file.size` check, trust in `file.type` or the extension, filename
used as a storage path.
**Why it hurts.** Denial of service via huge files, content-type confusion, path
traversal.
**Fix.** Enforce size and (byte-level) type on the server, generate safe names,
store outside the web root. See `references/security-checklist.md` and
`examples/file-upload.md`.

## Logic in action

**Looks like.** An action computing pricing, applying entitlement rules, and hitting
several tables inline over many lines.
**Detect.** Domain vocabulary implemented directly in the action, no `$lib/server`
service call.
**Why it hurts.** The logic cannot be reused or unit-tested without a request, and
request concerns tangle with domain concerns.
**Fix.** Keep the action thin (validate, authorize, call service, return). Move
domain logic into a testable service.

## Large actions

**Looks like.** A `+page.server.ts` of several hundred lines with one huge action or
many.
**Detect.** The file dwarfs its route siblings; scrolling to find an action.
**Why it hurts.** Hard to read, review, and test; a change-risk magnet.
**Fix.** Extract services and shared validation; split unrelated forms across the
routes that own them. The action file should read as a thin controller.

## Duplicate handling

**Looks like.** The same validate-then-mutate block copied across several actions or
routes.
**Detect.** Grep finds near-identical validation and service-call sequences.
**Why it hurts.** Fixes and rule changes must be made in many places and drift.
**Fix.** Extract the shared schema and service call once. Extract only genuinely-
identical logic, not merely similar-looking code (see the wrong-abstraction caution
in the structure skill).

## Manual JSON

**Looks like.** A `+server.ts` plus a component `fetch` reimplementing what a form
action does, for an ordinary page form.
**Detect.** A POST endpoint whose only caller is your own page's JavaScript, with no
non-browser client and no native form fallback.
**Why it hurts.** Throws away progressive enhancement, adds client code, and moves
work off the built-in action path for no benefit.
**Fix.** Use a form action. Reserve endpoints for non-browser clients, webhooks, or
a real public API. See `references/form-actions-guide.md`.

## Broken PE

**Looks like.** A form that only works with JavaScript: submit handled by a click
handler and `fetch`, `type="button"`, no `method`/`action`, inputs without `name`.
**Detect.** Disable JavaScript and submit; nothing happens or it errors.
**Why it hurts.** A regression from a plain HTML form. Fails for no-JS users, flaky
networks, and during hydration.
**Fix.** Start from a native form with `method="POST"` and named inputs, then add
`use:enhance`. See `references/progressive-enhancement.md`.

## Inaccessible errors

**Looks like.** Errors shown only in red, not linked to inputs, not announced, focus
left where it was.
**Detect.** No `aria-invalid`/`aria-describedby`, no focus move, no live region.
**Why it hurts.** Screen-reader and low-vision users cannot perceive or locate the
error, so they cannot complete the form.
**Fix.** Associate errors, move focus to the first error or a summary, announce via a
live region, and never signal by color alone. See `references/accessibility.md`.

## No idempotency

**Looks like.** A double-click or refresh replays the mutation (two orders, two
charges).
**Detect.** No redirect-after-post, no disabled submit while pending, no idempotency
key on high-stakes actions.
**Why it hurts.** Duplicate side effects: double charges, duplicate records.
**Fix.** Redirect-after-post, disable the button while pending, and add a server-
issued idempotency key for high-stakes actions. See
`references/security-checklist.md`.

## Open redirect

**Looks like.** `throw redirect(303, url.searchParams.get('next'))` with no
validation.
**Detect.** A redirect location sourced from a query param or form field, unchecked.
**Why it hurts.** Attackers bounce victims through your domain to a phishing site,
often right after login.
**Fix.** Allow only same-site relative paths; reject absolute and `//host` values.
See `references/security-checklist.md`.

## CSRF

**Looks like.** No reasoning present about cross-site request forgery: neither a
knowing reliance on SvelteKit's origin check nor protection where it does not apply.
**Detect.** State-changing `+server.ts` endpoints reachable cross-origin with cookie
auth and no token/header check; or a comment assuming "SvelteKit handles CSRF" for a
case it does not cover.
**Why it hurts.** A gap here lets a third-party site trigger authenticated state
changes.
**Fix.** Understand the built-in origin check (form actions) and add explicit
protection for endpoints outside its scope. See `references/security-checklist.md`.

## Cookies

**Looks like.** A session cookie set without `httpOnly`/`secure`/`sameSite`, or with
an over-broad `path`.
**Detect.** `cookies.set('session', ...)` missing the attributes.
**Why it hurts.** Token theft via XSS (`httpOnly`), plaintext leakage (`secure`),
wider sending than needed (`path`).
**Fix.** Set the attributes deliberately. See `references/security-checklist.md`.

## Deprecated

**Looks like.** Patterns from older SvelteKit/Svelte: `$app/stores` for form/page
state where `$app/state` is expected, pre-actions data-mutation hacks, or Svelte 4
store-based form state in a runes project.
**Detect.** Imports from `$app/stores`, non-rune reactive form state, or guidance
that predates form actions.
**Why it hurts.** Deprecated APIs are removal candidates and mix awkwardly with
current patterns.
**Fix.** Move to current stable equivalents (`$app/state`, form actions, runes).
Verify current status in `references/version-verification.md` and the docs.

## Optimistic

**Looks like.** UI shows success before the server confirms, with no rollback, on a
non-trivial action.
**Detect.** State updated in a `use:enhance` callback before the result, no branch on
`result.type === 'failure'`/`error`.
**Why it hurts.** On failure the user sees a success that did not happen; on a
payment or irreversible action that is harmful.
**Fix.** Reserve optimism for low-stakes idempotent updates, always capture previous
state and roll back on failure. See `references/progressive-enhancement.md`.
