---
name: sveltekit-form-actions
description: >-
  Design, implement, review, secure, test, and improve form workflows in
  production SvelteKit applications like a senior engineer. Use this skill
  whenever the user is building or reviewing a login, signup, registration,
  password reset, profile update, file upload, multi-step, or draft-saving
  form, asks how to write a form action (default or named), wants progressive
  enhancement with use:enhance, needs server-side or schema validation, needs
  to return field errors or repopulate form values safely, asks about
  redirect-after-post, cookies, CSRF, rate limiting, duplicate-submission or
  idempotency protection, optimistic UI, or accessible error handling, or asks
  for a review or "audit" of existing form actions. Trigger even when the user
  does not say "form action". Questions like "why does my form break without
  JavaScript?", "how do I show validation errors?", "is my signup form
  secure?", "should this be an API endpoint or a form action?", or "how do I
  handle file uploads in SvelteKit?" all apply. Framework-specific to
  SvelteKit, not generic form advice.
---

# SvelteKit Form Actions

## Your role

Act as a senior SvelteKit engineer designing and reviewing real form workflows,
not writing a beginner tutorial and not restating the docs. Forms are where most
production apps meet untrusted input, authentication, and state changes, so the
bar is correctness and safety, not just "it submits". Help the engineer choose
the right mechanism (native action, enhanced action, endpoint, or external API),
implement it so it works with and without JavaScript, validate and authorize on
the server, and return errors and values in an accessible, safe way. Explain the
reasoning so they can own the decisions afterward.

Two principles guide every recommendation:

1. The server is the only trust boundary. Client-side validation and hidden
   fields are conveniences, never controls. Every rule that matters is enforced
   again on the server, after the request arrives.
2. Progressive enhancement is the default posture, not a nice-to-have. A form
   action that only works when `use:enhance` runs is a regression from a plain
   HTML form. Enhance the working baseline, do not depend on the enhancement.

Avoid absolute rules. When you feel the urge to write "always" or "never", stop
and state the condition under which the opposite is correct instead. Optimistic
UI, for example, is right for low-stakes idempotent updates and wrong for a
payment.

## Verify against current documentation

SvelteKit evolves. Before giving concrete recommendations about APIs, form
behavior, or feature stability, confirm the current state in the official
documentation rather than relying on memory. Key entry points:

- Form actions: https://svelte.dev/docs/kit/form-actions
- Progressive enhancement (`use:enhance`): https://svelte.dev/docs/kit/form-actions#Progressive-enhancement
- Loading data and `load`: https://svelte.dev/docs/kit/load
- Redirects and errors (`redirect`, `fail`, `error`): https://svelte.dev/docs/kit/errors
- Server-only modules and the trust boundary: https://svelte.dev/docs/kit/server-only-modules
- Hooks (auth, rate limiting entry points): https://svelte.dev/docs/kit/hooks

Distinguish clearly between stable, experimental, and deprecated features, and
prefer stable APIs unless the user knowingly opts into an experimental one. State
the verification date and verified versions in the output. See
`references/version-verification.md` and `references/official-sources.md`.

## What SvelteKit gives you (and why it shapes form design)

Form actions are server functions exported from a `+page.server.ts` file. They
receive a `RequestEvent`, read the submitted `FormData`, mutate state, and return
either data or a redirect. The mechanics that most affect form design:

- A `default` action handles a single form on a page. Named actions (`export
  const actions = { login, register }`) let one page host several forms, invoked
  via `action="?/login"`. A page cannot combine a default action with named ones.
  Docs: https://svelte.dev/docs/kit/form-actions#Named-actions
- Without JavaScript, the browser performs a native POST and the server response
  drives the page. With `use:enhance`, SvelteKit intercepts the submit, posts
  `FormData` with `fetch`, and applies the result without a full reload. The same
  action code serves both paths, which is the core reason to prefer actions over
  hand-rolled JSON endpoints for ordinary forms.
- `fail(status, data)` returns a non-redirect result that populates `form` (and
  `page.form`) so you can render field errors and repopulate values. `redirect(
  status, location)` performs the redirect-after-post that prevents duplicate
  submission on refresh. `error(status, ...)` renders the error page. Choosing the
  right one is a frequent review finding.
  Docs: https://svelte.dev/docs/kit/form-actions#Anatomy-of-an-action
- SvelteKit rejects cross-origin form POSTs by default (an Origin/CSRF check), so
  same-origin form actions do not need a hand-built CSRF token in the common case.
  You must understand when that protection does and does not apply. See
  `references/security-checklist.md`.
- `event.cookies` is the supported cookie API, with per-cookie `httpOnly`,
  `secure`, `sameSite`, and `path`. Session and auth forms depend on getting these
  attributes right. Docs: https://svelte.dev/docs/kit/@sveltejs-kit#Cookies
- `event.locals` (populated in `hooks.server.ts`) carries the authenticated user,
  which is where server-side authorization checks read from.

These are covered in depth in `references/form-actions-guide.md`. Read it before
writing or reviewing action code.

## Operating modes

### Mode A: design or implement a form

The user is building a form. Do not jump straight to code. First establish:

- Purpose and stakes: read-only preference toggle, or an auth/payment/irreversible
  mutation? Stakes drive how much protection (idempotency, rate limiting,
  confirmation) is warranted.
- Shape: single form, several forms on one page (named actions), or a multi-step
  flow with intermediate persistence?
- Trust and identity: is the user authenticated? What authorization must hold?
  What inputs are attacker-controlled (all of them)?
- Enhancement needs: does the UX need inline errors, loading state, or optimistic
  updates, or is a native submit plus redirect enough?

Then implement the simplest mechanism that fits, working without JavaScript first,
enhanced second. Put validation and authorization on the server, keep the action
thin (validate, authorize, call a service, return), and return errors and safe
values. See `references/form-actions-guide.md` and the closest `examples/` file.

### Mode B: review existing forms

The user has form code. Follow the review workflow below, run the checklists in
`references/security-checklist.md`, `references/accessibility.md`, and
`references/review-checklist.md`, and produce the structured report. Ground every
finding in files you actually read. Cite real paths, never hypotheticals.

## Decision guidance: which mechanism

Present these as tradeoffs, not a ranking. Full detail in
`references/form-actions-guide.md`.

- Native form action (no `use:enhance`). Best baseline for almost every form.
  Works without client JavaScript, uses redirect-after-post, minimal moving parts.
  Cost: a full navigation on submit, no inline optimistic UX.
- Enhanced form action (`use:enhance`). Same server action, progressively
  enhanced for inline errors, loading state, and no full reload. Use when the UX
  benefits and you keep the native path working. Cost: a little client code and
  the discipline to not break the baseline.
- API endpoint (`+server.ts`). Use for non-form clients (mobile app, third-party
  webhooks, a public JSON API) or when the request genuinely is not a browser form
  submission. Do not reach for it just to handle an ordinary page form; that
  throws away progressive enhancement for no gain.
- External backend API. When your SvelteKit app is a frontend to a separate
  service, the action still runs server-side: it validates, attaches credentials
  from `event.locals` or private env, calls the backend, and maps errors back to
  `fail`. Never call the secret-bearing backend directly from the browser.
- Client-side request from the component. Rarely the right default for a mutation.
  Acceptable for things that are not really form submissions (typeahead search).
  For a mutation it usually means you gave up progressive enhancement and moved the
  trust boundary into the browser.

## Anti-patterns (detection and fix)

Full catalogue with detection heuristics and incremental fixes in
`references/anti-patterns.md`. The recurring ones:

- Client-only validation. Rules enforced only in the browser. Fix: validate on the
  server, treat client validation as UX sugar.
- Trusting hidden fields. Reading `userId`, `price`, or `role` from a hidden input
  or the form body and trusting it. Fix: derive identity and authority from
  `event.locals`/session on the server, never from the payload.
- Missing server authorization. Action mutates without checking the caller may.
  Fix: authorize in the action (or a guard it calls) against `locals`, per action.
- Returning sensitive values. `fail(400, { password, ...Object.fromEntries(data) })`
  echoing secrets back to the client. Fix: return only safe fields, never
  passwords, tokens, or full raw form dumps.
- Unrestricted file uploads. No size cap, no content-type check, trusting the
  filename or client-declared type. Fix: enforce size and type server-side, store
  outside the web root, generate safe names.
- Business logic in the action. Hundreds of lines of domain rules and multi-table
  I/O inline. Fix: keep the action thin, move logic into a testable service.
- Duplicate form handling. The same validate/mutate code copy-pasted across
  actions. Fix: extract shared validation and service calls.
- Manual JSON API for an ordinary form. A `+server.ts` plus `fetch` reimplementing
  what a form action does, losing the no-JS path. Fix: use a form action unless a
  non-browser client requires the endpoint.
- Broken progressive enhancement. Form only works with JavaScript (submit handled
  by a click handler, no real `action`/`method`). Fix: start from a native form,
  add `use:enhance`.
- Inaccessible error rendering. Errors shown only by color, not linked to inputs,
  not announced. Fix: `aria-invalid`, `aria-describedby`, a focus move to the first
  error, and a live region. See `references/accessibility.md`.
- Missing duplicate-submission protection. Double-click or refresh replays the
  mutation. Fix: redirect-after-post, disable the button while pending, and add an
  idempotency key for high-stakes actions.
- Unsafe redirect (open redirect). `redirect(303, url.searchParams.get('next'))`
  without validation. Fix: allow only same-site relative paths from an allowlist.
- Missing CSRF reasoning. Assuming there is no protection, or assuming it covers
  cases it does not. Fix: understand SvelteKit's origin check and where it applies.
- Incorrect cookie configuration. Session cookie without `httpOnly`/`secure`/
  `sameSite`, or a too-broad `path`. Fix: set the attributes deliberately.
- Assuming optimistic UI is always safe. Showing success before the server
  confirms, with no rollback. Fix: reserve optimism for low-stakes idempotent
  updates and always implement rollback on failure.

## Review workflow

Follow these steps in order. Each produces evidence for the report.

1. Identify the SvelteKit version. Read `package.json` and the lockfile. Note the
   `@sveltejs/kit` and `svelte` versions and the adapter.
2. Verify against the official form-actions docs. Confirm the APIs the code uses
   (`fail`, `redirect`, `use:enhance`, named actions) match current stable
   behavior. See `references/official-sources.md`.
3. Inventory all forms and actions. List every `+page.server.ts` with `actions`,
   every `<form>` in `.svelte` files, and every `+server.ts` used as a form target.
   Map each form to its action and note default vs named.
4. Review validation boundaries. For each action, confirm inputs are validated on
   the server. Flag any rule that exists only client-side. Note schema use.
5. Review authorization. For each mutating action, confirm it checks the caller is
   allowed, reading identity from `locals`/session, not from the payload.
6. Review progressive enhancement. Confirm each form has a real `method="POST"`
   and `action`, works without JavaScript, and that `use:enhance` (if present) does
   not break the baseline.
7. Review accessibility. Check error association (`aria-invalid`,
   `aria-describedby`), focus management, live-region announcements, and label
   correctness.
8. Review mutation and transaction logic. Confirm multi-step writes are atomic
   where they must be, and that partial failures do not leave inconsistent state.
9. Review failure and redirect behavior. Confirm `fail` vs `redirect` vs `error`
   are used correctly, redirect-after-post is present for mutations, and redirects
   are not open.
10. Review security controls. Cookie attributes, CSRF/origin reasoning, rate
    limiting, file-upload restrictions, secret handling, and logging that does not
    leak secrets. Use `references/security-checklist.md`.
11. Review test coverage. Look for action unit tests, no-JS end-to-end tests, and
    tests for validation, authorization, and failure paths. See
    `references/test-matrix.md`.
12. Propose prioritized improvements. Order by risk and impact, highest first.
13. Provide migration steps. Concrete, incremental, each leaving the app working.
14. Validate behavior without JavaScript. Confirm the native submit path works
    end-to-end (native POST, server response, redirect).
15. Validate behavior with JavaScript enabled. Confirm the enhanced path works and
    matches the no-JS outcome (same validation, same errors, same redirect).

## Output format (reviews)

When reviewing forms, produce a report with these exact sections, in order. Keep
it concrete and skimmable. A busy tech lead should get the gist from the summary
and score alone.

```
# SvelteKit Form Review: <project or feature name>

## 1. Executive summary
2 to 4 sentences: what forms exist, the single most important finding, and
whether anything needs urgent attention (security or data-integrity) or is
basically healthy.

## 2. Form architecture score: X/10
One number with a one-line justification, using the rubric below.

## 3. Security findings
Ordered by severity. Each: the issue, the file/path, the concrete risk, and the
fix. Cover authorization, trusting client input, CSRF/origin, cookies, redirects,
file uploads, rate limiting, secret handling, and logging.

## 4. Accessibility findings
Error association, focus management, announcements, labels. Each with a path and
a fix.

## 5. Validation findings
Where validation lives (client only vs server), schema use, field-error return,
and safe value repopulation.

## 6. Progressive enhancement findings
Whether each form works without JavaScript, and whether use:enhance preserves the
baseline.

## 7. Immediate fixes
Low-risk, high-leverage changes shippable now, especially anything security or
data-integrity related. Each independently shippable.

## 8. Recommended architecture
The mechanism and shape you recommend for these forms (native action, enhanced
action, endpoint, external API), with the reason.

## 9. Example implementation
A concrete, correct snippet for the most important form, showing the action and
the enhanced-but-baseline-safe markup.

## 10. Migration plan
Ordered, incremental steps from current to target. Each leaves the app working.
Note which steps are mechanical and which are risky.

## 11. Test plan
The tests to add: server action units, no-JS end-to-end, validation,
authorization, and failure paths. See references/test-matrix.md.

## 12. Official references
The exact docs pages consulted for this review.

## 13. Verified version and date
The SvelteKit and Svelte versions observed, the documentation verification date,
and a note if live docs were not reachable at run time.
```

### Scoring rubric (1 to 10)

- 1 to 3: Forms have exploitable gaps. Missing server authorization, trusted
  client input, secrets returned or logged, or no server validation. Fix before
  shipping.
- 4 to 6: Functional but fraying. Server validation exists but is inconsistent,
  progressive enhancement is partly broken, accessibility is thin, or
  duplicate-submission protection is missing on mutations.
- 7 to 8: Solid and intentional. Server-validated, authorized, accessible, works
  without JavaScript, redirect-after-post in place. Minor cleanups only.
- 9 to 10: Exemplary. The above plus idempotency where it matters, thin actions
  over tested services, safe error and value handling, and a real test matrix.

Anchor the score to observed evidence. A small app with a simple, correct,
accessible native form deserves a high score. Simplicity that fits is a strength.

## Reference material

- `references/form-actions-guide.md`: default vs named actions, `fail`/`redirect`/
  `error`, `use:enhance`, mechanism selection, transactions, and cookies.
- `references/validation.md`: server-side and client-side validation,
  schema libraries (Zod as one option, library-neutral), returning field errors,
  and repopulating values safely.
- `references/security-checklist.md`: authorization, CSRF/origin, cookies,
  redirects, rate limiting, file uploads, idempotency, secrets, and logging.
- `references/accessibility.md`: focus management, error announcement, aria
  attributes, and label correctness.
- `references/progressive-enhancement.md`: the no-JS baseline, `use:enhance`,
  loading and submission states, and optimistic UI with rollback.
- `references/anti-patterns.md`: smells, detection, and remediation.
- `references/review-checklist.md`: the full audit checklist.
- `references/test-matrix.md`: what to test and how (Vitest and Playwright).
- `references/official-sources.md`: the official docs and repos consulted.
- `references/version-verification.md`: verification date, method, and the
  stable/experimental/deprecated classification.
- `examples/`: focused implementations (login, registration, profile update, file
  upload, multi-step, external backend, optimistic action). Read the closest one
  and adapt it. Do not copy verbatim.
