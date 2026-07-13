# Example: Login Form

A password login that works without JavaScript, validates and authenticates on the
server, sets a secure session cookie, redirects after success, and does not enable
account enumeration.

## Folder tree

```
src/routes/(auth)/login/
├── +page.svelte          # native form, enhanced, accessible errors
└── +page.server.ts       # default action: validate, authenticate, set cookie, redirect
src/lib/server/
├── auth.ts               # verifyCredentials, createSession (server-only)
└── rate-limit.ts         # shared rate limiter
```

## Action

```ts
// src/routes/(auth)/login/+page.server.ts
import { fail, redirect } from '@sveltejs/kit';
import type { Actions } from './$types';
import { verifyCredentials, createSession } from '$lib/server/auth';
import { limit } from '$lib/server/rate-limit';

function safeNext(next: string | null): string {
  return next && next.startsWith('/') && !next.startsWith('//') ? next : '/';
}

export const actions: Actions = {
  default: async ({ request, cookies, url, getClientAddress }) => {
    const data = await request.formData();
    const email = String(data.get('email') ?? '').trim().toLowerCase();
    const password = String(data.get('password') ?? '');

    if (!email || !password) {
      // Do not echo the password back. Do return the email.
      return fail(400, { error: 'Enter your email and password.', values: { email } });
    }

    if (!(await limit(`login:${getClientAddress()}:${email}`))) {
      return fail(429, { error: 'Too many attempts. Try again shortly.', values: { email } });
    }

    const user = await verifyCredentials(email, password);
    if (!user) {
      // One message regardless of which field was wrong: no enumeration.
      return fail(400, { error: 'Invalid email or password.', values: { email } });
    }

    const token = await createSession(user.id);
    cookies.set('session', token, {
      path: '/',
      httpOnly: true,
      secure: true,
      sameSite: 'lax',
      maxAge: 60 * 60 * 24 * 7
    });

    throw redirect(303, safeNext(url.searchParams.get('next')));
  }
};
```

## Markup

```svelte
<!-- src/routes/(auth)/login/+page.svelte -->
<script lang="ts">
  import { enhance } from '$app/forms';
  import type { ActionData } from './$types';
  let { form }: { form: ActionData } = $props();
  let submitting = $state(false);
</script>

<form
  method="POST"
  use:enhance={() => {
    submitting = true;
    return async ({ update }) => {
      await update();
      submitting = false;
    };
  }}
>
  {#if form?.error}
    <p role="alert" class="error">{form.error}</p>
  {/if}

  <label for="email">Email</label>
  <input id="email" name="email" type="email" autocomplete="email" required
         value={form?.values?.email ?? ''} />

  <label for="password">Password</label>
  <input id="password" name="password" type="password" autocomplete="current-password" required />

  <button disabled={submitting}>{submitting ? 'Signing in...' : 'Sign in'}</button>
</form>
```

## Why this shape
- Native `method="POST"` form: works without JavaScript. `use:enhance` only adds a
  loading state and avoids a full reload.
- All validation and authentication run in the action. The password never returns
  to the client and is not in `values`.
- One generic failure message avoids revealing whether the email exists.
- Rate limiting by client address and email blunts brute force.
- The session cookie is `httpOnly`, `secure`, `sameSite: 'lax'`, path-scoped.
- Redirect-after-post (303) prevents a refresh from re-submitting, and `safeNext`
  blocks open redirects via `?next=`.

## Related references
- `references/security-checklist.md` (authz, cookies, rate limiting, redirects,
  enumeration)
- `references/accessibility.md` (error announcement, autocomplete)
- `references/progressive-enhancement.md` (baseline plus enhance)
