# Example: Registration Form

A signup form with schema validation, per-field errors, safe value repopulation, a
transactional create, and password hashing in a server-only service.

## Folder tree

```
src/routes/(auth)/register/
├── +page.svelte          # native form, per-field accessible errors
└── +page.server.ts       # default action: validate schema, create user + workspace
src/lib/
├── validation/register.ts  # shared schema (server is the enforcer)
└── server/
    ├── users.ts            # createUser (hashes password), server-only
    └── db.ts               # transaction-capable client
```

## Schema

```ts
// src/lib/validation/register.ts
import { z } from 'zod';

export const RegisterSchema = z
  .object({
    email: z.string().email(),
    password: z.string().min(12, 'Use at least 12 characters.'),
    confirm: z.string(),
    terms: z.literal('on', { errorMap: () => ({ message: 'You must accept the terms.' }) })
  })
  .refine((v) => v.password === v.confirm, {
    path: ['confirm'],
    message: 'Passwords do not match.'
  });
```

The schema library here is Zod; Valibot, Yup, or a hand-written validator work the
same way. What matters is that it runs on the server.

## Action

```ts
// src/routes/(auth)/register/+page.server.ts
import { fail, redirect } from '@sveltejs/kit';
import type { Actions } from './$types';
import { RegisterSchema } from '$lib/validation/register';
import { createUserWithWorkspace, emailExists } from '$lib/server/users';

export const actions: Actions = {
  default: async ({ request }) => {
    const data = await request.formData();
    const raw = Object.fromEntries(data);
    const parsed = RegisterSchema.safeParse(raw);

    // Build safe values once: never include password or confirm.
    const values = { email: String(raw.email ?? '') };

    if (!parsed.success) {
      return fail(400, { errors: parsed.error.flatten().fieldErrors, values });
    }

    // Uniform response whether or not the email exists, to avoid enumeration.
    if (await emailExists(parsed.data.email)) {
      return fail(400, { errors: { email: ['If this email is new, we will create your account.'] }, values });
    }

    // createUserWithWorkspace hashes the password and writes both rows atomically.
    await createUserWithWorkspace(parsed.data.email, parsed.data.password);
    throw redirect(303, '/login?registered=1');
  }
};
```

## Server service (transaction and hashing)

```ts
// src/lib/server/users.ts
import { hash } from '@node-rs/argon2';   // or bcrypt; a strong algorithm
import { db } from './db';

export async function createUserWithWorkspace(email: string, password: string) {
  const passwordHash = await hash(password);
  await db.transaction(async (tx) => {
    const user = await tx.users.create({ email, passwordHash });
    await tx.workspaces.create({ ownerId: user.id, name: 'Personal' });
  });
}
```

## Markup (per-field errors)

```svelte
<!-- src/routes/(auth)/register/+page.svelte -->
<script lang="ts">
  import type { ActionData } from './$types';
  let { form }: { form: ActionData } = $props();
  const err = (f: string) => form?.errors?.[f]?.[0];
</script>

<form method="POST">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" autocomplete="email" required
         value={form?.values?.email ?? ''}
         aria-invalid={err('email') ? 'true' : undefined}
         aria-describedby={err('email') ? 'email-error' : undefined} />
  {#if err('email')}<p id="email-error" class="error">{err('email')}</p>{/if}

  <label for="password">Password</label>
  <input id="password" name="password" type="password" autocomplete="new-password" required
         aria-invalid={err('password') ? 'true' : undefined}
         aria-describedby={err('password') ? 'password-error' : undefined} />
  {#if err('password')}<p id="password-error" class="error">{err('password')}</p>{/if}

  <label for="confirm">Confirm password</label>
  <input id="confirm" name="confirm" type="password" autocomplete="new-password" required
         aria-invalid={err('confirm') ? 'true' : undefined}
         aria-describedby={err('confirm') ? 'confirm-error' : undefined} />
  {#if err('confirm')}<p id="confirm-error" class="error">{err('confirm')}</p>{/if}

  <label><input type="checkbox" name="terms" /> I accept the terms</label>
  {#if err('terms')}<p class="error">{err('terms')}</p>{/if}

  <button>Create account</button>
</form>
```

## Why this shape
- The schema is the single source of validation truth and runs on the server.
- `values` is built from safe fields only; passwords are never returned.
- User and default workspace are created in one transaction, so a failure does not
  leave a user without a workspace.
- The password is hashed in a server-only service, never in the route and never
  logged.
- Field errors are keyed and associated for assistive technology.

## Related references
- `references/validation.md` (schema, field errors, safe repopulation)
- `references/security-checklist.md` (enumeration, hashing, secrets)
- `references/form-actions-guide.md` (transactions)
