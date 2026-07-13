# Example: Profile Update (Named Actions)

One account page hosting two forms, profile details and password change, using named
actions. Shows authorization from `locals`, ignoring client-supplied identity, and
returning per-form errors.

## Folder tree

```
src/routes/(app)/account/
├── +page.server.ts       # load current profile; named actions updateProfile, changePassword
└── +page.svelte          # two forms targeting ?/updateProfile and ?/changePassword
src/lib/server/
├── users.ts              # updateProfile, changePassword (server-only)
└── auth.ts               # verifyPassword
```

## Load and actions

```ts
// src/routes/(app)/account/+page.server.ts
import { fail } from '@sveltejs/kit';
import type { Actions, PageServerLoad } from './$types';
import { getProfile, updateProfile, changePassword } from '$lib/server/users';
import { verifyPassword } from '$lib/server/auth';

export const load: PageServerLoad = async ({ locals }) => {
  // locals.user is set in hooks.server.ts from the session cookie.
  return { profile: await getProfile(locals.user.id) };
};

export const actions: Actions = {
  updateProfile: async ({ request, locals }) => {
    const data = await request.formData();
    const name = String(data.get('name') ?? '').trim();
    const bio = String(data.get('bio') ?? '').trim();

    if (name.length < 1 || name.length > 80) {
      return fail(400, { profile: { errors: { name: 'Enter a name up to 80 characters.' }, values: { name, bio } } });
    }

    // Identity comes from locals, never from a hidden userId field.
    await updateProfile(locals.user.id, { name, bio });
    return { profile: { success: true } };
  },

  changePassword: async ({ request, locals }) => {
    const data = await request.formData();
    const current = String(data.get('current') ?? '');
    const next = String(data.get('next') ?? '');

    if (next.length < 12) {
      return fail(400, { password: { error: 'New password must be at least 12 characters.' } });
    }
    if (!(await verifyPassword(locals.user.id, current))) {
      return fail(400, { password: { error: 'Current password is incorrect.' } });
    }

    await changePassword(locals.user.id, next);
    return { password: { success: true } };
  }
};
```

## Markup (two forms, namespaced results)

```svelte
<!-- src/routes/(app)/account/+page.svelte -->
<script lang="ts">
  import type { PageData, ActionData } from './$types';
  let { data, form }: { data: PageData; form: ActionData } = $props();
</script>

<h2>Profile</h2>
<form method="POST" action="?/updateProfile">
  {#if form?.profile?.success}<p role="status">Profile saved.</p>{/if}
  <label for="name">Name</label>
  <input id="name" name="name"
         value={form?.profile?.values?.name ?? data.profile.name}
         aria-invalid={form?.profile?.errors?.name ? 'true' : undefined}
         aria-describedby={form?.profile?.errors?.name ? 'name-error' : undefined} />
  {#if form?.profile?.errors?.name}<p id="name-error" class="error">{form.profile.errors.name}</p>{/if}

  <label for="bio">Bio</label>
  <textarea id="bio" name="bio">{form?.profile?.values?.bio ?? data.profile.bio}</textarea>
  <button>Save profile</button>
</form>

<h2>Change password</h2>
<form method="POST" action="?/changePassword">
  {#if form?.password?.success}<p role="status">Password changed.</p>{/if}
  {#if form?.password?.error}<p role="alert" class="error">{form.password.error}</p>{/if}
  <label for="current">Current password</label>
  <input id="current" name="current" type="password" autocomplete="current-password" required />
  <label for="next">New password</label>
  <input id="next" name="next" type="password" autocomplete="new-password" required />
  <button>Update password</button>
</form>
```

## Why this shape
- Named actions let two distinct forms share one page. Each form targets its own
  `?/name`, and results are namespaced (`form.profile`, `form.password`) so an error
  in one form does not render on the other.
- `locals.user.id` is the only source of identity. There is no hidden `userId`, so a
  client cannot update another user's profile or password.
- Changing the password requires the current password, a per-action authorization
  step beyond being logged in.
- Both forms work without JavaScript; add `use:enhance` per form if inline UX is
  wanted, keeping the baseline.

## Related references
- `references/form-actions-guide.md` (named actions, thin actions)
- `references/security-checklist.md` (authz, trusting client input)
- `references/accessibility.md` (status and alert roles)
