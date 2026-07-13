# Example: Form Calling an External Backend

The SvelteKit app is a frontend to a separate API service. The form action runs
server-side: it validates input, attaches a credential from private env or the
session, calls the backend, and maps backend errors to `fail`. The browser never
sees the backend credential and never calls the backend directly.

## Folder tree

```
src/routes/(app)/tickets/new/
├── +page.svelte          # native form, enhanced
└── +page.server.ts       # default action: validate, call backend, map result
src/lib/server/
└── backend.ts            # typed client for the external API (server-only, holds key)
```

## Server client (holds the secret)

```ts
// src/lib/server/backend.ts
import { env } from '$env/dynamic/private';   // BACKEND_URL, BACKEND_API_KEY

export async function createTicket(
  userToken: string,
  input: { subject: string; body: string }
): Promise<{ ok: true; id: string } | { ok: false; status: number; message: string }> {
  const res = await fetch(`${env.BACKEND_URL}/tickets`, {
    method: 'POST',
    headers: {
      'content-type': 'application/json',
      // Service credential from private env, plus the acting user's token.
      authorization: `Bearer ${env.BACKEND_API_KEY}`,
      'x-user-token': userToken
    },
    body: JSON.stringify(input)
  });

  if (res.ok) {
    const { id } = await res.json();
    return { ok: true, id };
  }
  // Map upstream failure to something safe to show. Do not forward raw upstream bodies.
  if (res.status === 422) return { ok: false, status: 400, message: 'The ticket was rejected. Check your input.' };
  return { ok: false, status: 502, message: 'The ticketing service is unavailable. Try again shortly.' };
}
```

## Action

```ts
// src/routes/(app)/tickets/new/+page.server.ts
import { fail, redirect } from '@sveltejs/kit';
import type { Actions } from './$types';
import { createTicket } from '$lib/server/backend';

export const actions: Actions = {
  default: async ({ request, locals }) => {
    const data = await request.formData();
    const subject = String(data.get('subject') ?? '').trim();
    const body = String(data.get('body') ?? '').trim();

    const errors: Record<string, string> = {};
    if (subject.length < 3) errors.subject = 'Subject is too short.';
    if (body.length < 10) errors.body = 'Describe the issue in a bit more detail.';
    if (Object.keys(errors).length > 0) {
      return fail(400, { errors, values: { subject, body } });
    }

    // locals.session.backendToken is set in hooks from the user's session.
    const result = await createTicket(locals.session.backendToken, { subject, body });
    if (!result.ok) {
      return fail(result.status, { error: result.message, values: { subject, body } });
    }

    throw redirect(303, `/tickets/${result.id}`);
  }
};
```

## Markup

```svelte
<!-- src/routes/(app)/tickets/new/+page.svelte -->
<script lang="ts">
  import { enhance } from '$app/forms';
  import type { ActionData } from './$types';
  let { form }: { form: ActionData } = $props();
  let submitting = $state(false);
</script>

<form method="POST" use:enhance={() => { submitting = true; return async ({ update }) => { await update(); submitting = false; }; }}>
  {#if form?.error}<p role="alert" class="error">{form.error}</p>{/if}
  <label for="subject">Subject</label>
  <input id="subject" name="subject" value={form?.values?.subject ?? ''} required />
  {#if form?.errors?.subject}<p class="error">{form.errors.subject}</p>{/if}

  <label for="body">Details</label>
  <textarea id="body" name="body" required>{form?.values?.body ?? ''}</textarea>
  {#if form?.errors?.body}<p class="error">{form.errors.body}</p>{/if}

  <button disabled={submitting}>{submitting ? 'Submitting...' : 'Create ticket'}</button>
</form>
```

## Why this shape
- The backend credential lives in `$env/dynamic/private` and in a server-only
  module. It is never exposed to the browser. Calling the backend from client code
  would leak it or force a public, weaker auth model.
- The action still validates input on the server before the network call, so the
  backend is not the only line of defense and errors are cheap.
- Upstream failures are mapped to safe messages and appropriate statuses (a 422
  becomes a 400 the user can act on; a 5xx becomes a 502 with a retry hint). Raw
  upstream error bodies are not forwarded, since they can leak internal detail.
- Progressive enhancement holds: the form works without JavaScript, and `use:enhance`
  only adds the loading state.

## Tradeoffs
- Proxying through the action adds a hop and couples the app to the backend's shape.
  That is the correct cost for keeping the credential server-side and preserving the
  form-action model. A direct browser-to-backend call is only appropriate when the
  backend is designed for public, per-user auth (for example a short-lived scoped
  token) and the request is genuinely not a page form submission.

## Related references
- `references/form-actions-guide.md` (mechanism choice, external backend)
- `references/security-checklist.md` (secrets, logging, sensitive data)
