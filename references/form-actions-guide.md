# Form Actions Guide

Deep reference for how form actions work in current stable SvelteKit and how to
choose between mechanisms. Read this before writing or reviewing action code.
Confirm specifics against https://svelte.dev/docs/kit/form-actions.

## Table of contents
- [Anatomy of an action](#anatomy)
- [Default vs named actions](#default-vs-named)
- [fail, redirect, and error](#fail-redirect-error)
- [Reading the result in the page](#reading-result)
- [Progressive enhancement with use:enhance](#enhance)
- [Choosing the mechanism](#choosing)
- [Cookies and sessions](#cookies)
- [Mutations and transaction boundaries](#transactions)
- [Keeping actions thin](#thin-actions)

## Anatomy

An action lives in `+page.server.ts` and receives a `RequestEvent`. It reads
`FormData`, does work, and returns data or throws a redirect.

```ts
// src/routes/contact/+page.server.ts
import { fail, redirect } from '@sveltejs/kit';
import type { Actions } from './$types';

export const actions: Actions = {
  default: async ({ request, locals }) => {
    const data = await request.formData();
    const email = String(data.get('email') ?? '').trim();
    const message = String(data.get('message') ?? '').trim();

    const errors: Record<string, string> = {};
    if (!email.includes('@')) errors.email = 'Enter a valid email.';
    if (message.length < 10) errors.message = 'Message is too short.';
    if (Object.keys(errors).length > 0) {
      // Return safe values so the user does not retype, and field errors.
      return fail(400, { errors, values: { email, message } });
    }

    await locals.services.contact.submit({ email, message });
    // Redirect after a successful POST so a refresh does not resubmit.
    throw redirect(303, '/contact/thanks');
  }
};
```

Notes that matter in review:
- `FormData` values are strings or `File`s. Coerce and validate; never trust a
  value just because it arrived. Missing fields are `null`.
- Return only safe values. Do not spread the whole `FormData` back if it contains
  a password or token. See `references/validation.md`.
- Use status 303 for the post-success redirect (see redirect below).

## Default vs named

A page with one form uses `default`. A page hosting several forms uses named
actions, targeted from the markup.

```ts
// src/routes/account/+page.server.ts
export const actions: Actions = {
  updateProfile: async (event) => { /* ... */ },
  changePassword: async (event) => { /* ... */ }
};
```

```svelte
<form method="POST" action="?/updateProfile"> ... </form>
<form method="POST" action="?/changePassword"> ... </form>
```

A page cannot have both a `default` action and named actions. When the same page
needs a default and extras, name them all. The `?/name` query string is how
SvelteKit routes the POST to the right handler; it does not change the URL the
user sees after a redirect.

When to use named actions: several logically distinct submissions on one page
(profile plus password, or a list where each row has its own action). When not
to: a single form; a `default` is simpler and reads better.

## fail, redirect, error

These three cover the outcomes of an action. Choosing correctly is a frequent
finding.

- `fail(status, data)`. A recoverable, expected failure (validation, wrong
  password). It sets `form`/`page.form` to `data` and re-renders the same page.
  Use 4xx statuses. This is how field errors and repopulated values reach the UI.
- `redirect(status, location)`. Thrown, not returned. Use after a successful
  mutation (redirect-after-post) so a browser refresh does not replay the POST.
  Use 303 (See Other) for post-action redirects so the follow-up request is a GET.
- `error(status, message)`. Thrown. Renders the nearest `+error.svelte`. Reserve
  for genuinely exceptional conditions (a 500, a 404), not for user-correctable
  input problems, which belong in `fail`.

A common mistake is using `error` for validation (the user loses their input and
sees an error page) or returning a plain object for a failure (the correct
`status` is lost). Prefer `fail` for anything the user can fix.

## Reading result

In the page, the action result is available as the `form` prop (from
`./$types`) and via `page.form` from `$app/state`.

```svelte
<script lang="ts">
  import type { ActionData } from './$types';
  let { form }: { form: ActionData } = $props();
</script>

{#if form?.errors?.email}
  <p id="email-error">{form.errors.email}</p>
{/if}
<input name="email" value={form?.values?.email ?? ''} aria-invalid={!!form?.errors?.email} />
```

`page.form` (from `$app/state`) is useful in layouts or components that are not the
page itself. Note `$app/state` requires runes and supersedes the deprecated
`$app/stores`.

## Enhance

`use:enhance` progressively enhances a working native form. With it, SvelteKit
intercepts submit, posts with `fetch`, and updates `form` without a full reload.
The same action serves both paths.

```svelte
<script lang="ts">
  import { enhance } from '$app/forms';
  let submitting = $state(false);
</script>

<form
  method="POST"
  use:enhance={() => {
    submitting = true;
    return async ({ update }) => {
      await update();       // apply the result (errors or reset), keep default behavior
      submitting = false;
    };
  }}
>
  <button disabled={submitting}>{submitting ? 'Saving...' : 'Save'}</button>
</form>
```

The callback runs before submit; the returned function runs after the response.
Calling `update()` applies SvelteKit's default handling (set `form`, reset the
form on success, invalidate). Use the callback's `result` to branch (for example,
focus the first error). Do not replace the default handling with custom logic that
diverges from the no-JS outcome; the two paths must agree. Details in
`references/progressive-enhancement.md`.

Bare `use:enhance` (no callback) already gives a sensible default: it applies the
result and resets on success. Add a callback only when you need loading state,
focus management, or optimistic updates.

## Choosing

| Mechanism | Works without JS | Use when | Avoid when |
| --- | --- | --- | --- |
| Native action | Yes | The default for page forms | You need inline UX and can add enhance |
| Enhanced action | Yes (baseline) plus JS UX | Inline errors, loading, no reload | You have not verified the no-JS baseline |
| `+server.ts` endpoint | N/A (not a page form) | Non-browser clients, webhooks, public JSON API | It is an ordinary page form |
| External backend call in action | Yes | SvelteKit is a frontend to another service | You are tempted to call the secret API from the browser |
| Client fetch from component | No | Not really a submission (typeahead) | It is a mutation that should be a form |

The through-line: prefer the mechanism that keeps a working server-side submission
and the server as the trust boundary. Reach for an endpoint or client fetch only
when the request is genuinely not a browser form submission.

## Cookies

Use `event.cookies` inside actions and hooks. Set session and auth cookies with
deliberate attributes.

```ts
cookies.set('session', token, {
  path: '/',
  httpOnly: true,   // not readable by document.cookie
  secure: true,     // HTTPS only (allow false only on localhost)
  sameSite: 'lax',  // sent on top-level navigations; blocks most cross-site POSTs
  maxAge: 60 * 60 * 24 * 7
});
```

`httpOnly` keeps the token away from XSS-run scripts. `secure` prevents plaintext
transmission. `sameSite: 'lax'` is a reasonable default for session cookies and
complements SvelteKit's origin check. Scope `path` as narrowly as the cookie needs.
See `references/security-checklist.md` for the full cookie discussion.

## Transactions

When an action performs several writes that must all succeed or all fail (create a
user and their default workspace, deduct stock and record an order), wrap them in a
database transaction. A partial write is a data-integrity bug that surfaces later
as inconsistent state.

```ts
await db.transaction(async (tx) => {
  const user = await tx.users.create({ email });
  await tx.workspaces.create({ ownerId: user.id, name: 'Personal' });
});
```

If the mutation calls an external service that cannot participate in the
transaction (a payment provider), design for it explicitly: make the external call
idempotent, record intent before calling, and reconcile on failure. Do not pretend
a cross-system write is atomic when it is not.

## Thin actions

Keep the action responsible for the request, not the domain. A good action:
validates input, authorizes the caller, calls a service, and maps the result to
`fail` or `redirect`. Domain rules and I/O live in `$lib/server/` services that
are unit-testable without a request. An action that has grown past roughly a
screen of code, or that implements pricing/entitlement/workflow rules inline, is a
refactor candidate. See the "business logic in the action" entry in
`references/anti-patterns.md`.
