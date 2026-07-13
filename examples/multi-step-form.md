# Example: Multi-step Form (Server-driven Wizard)

A three-step onboarding wizard where each step is its own route and action, state
persists on the server as a draft, and the flow works without JavaScript. Each step
validates its own inputs and redirects to the next.

## Folder tree

```
src/routes/(app)/onboarding/
├── +layout.server.ts     # load the draft, redirect to the correct step if skipped
├── step-1/
│   ├── +page.svelte
│   └── +page.server.ts   # validate step 1, save draft, redirect to step-2
├── step-2/
│   ├── +page.svelte
│   └── +page.server.ts   # validate step 2, save draft, redirect to step-3
└── step-3/
    ├── +page.svelte
    └── +page.server.ts   # validate step 3, finalize, clear draft, redirect out
src/lib/server/
└── onboarding.ts         # loadDraft, saveDraft, finalize (server-only, per user)
```

## Layout guard (resume at the right step)

```ts
// src/routes/(app)/onboarding/+layout.server.ts
import { redirect } from '@sveltejs/kit';
import type { LayoutServerLoad } from './$types';
import { loadDraft } from '$lib/server/onboarding';

export const load: LayoutServerLoad = async ({ locals, url }) => {
  const draft = await loadDraft(locals.user.id);
  // Prevent jumping ahead: if step 1 is incomplete, force step-1.
  if (!draft.step1Complete && !url.pathname.endsWith('/step-1')) {
    throw redirect(303, '/onboarding/step-1');
  }
  return { draft };
};
```

## A step action

```ts
// src/routes/(app)/onboarding/step-2/+page.server.ts
import { fail, redirect } from '@sveltejs/kit';
import type { Actions } from './$types';
import { saveDraft } from '$lib/server/onboarding';

export const actions: Actions = {
  default: async ({ request, locals }) => {
    const data = await request.formData();
    const company = String(data.get('company') ?? '').trim();
    const size = String(data.get('size') ?? '');

    const errors: Record<string, string> = {};
    if (!company) errors.company = 'Enter your company name.';
    if (!['1-10', '11-50', '51-200', '200+'].includes(size)) errors.size = 'Choose a team size.';
    if (Object.keys(errors).length > 0) {
      return fail(400, { errors, values: { company, size } });
    }

    // Idempotent per-user draft save keyed by step.
    await saveDraft(locals.user.id, { step: 2, company, size, step2Complete: true });
    throw redirect(303, '/onboarding/step-3');
  }
};
```

## A step page (prefilled from the draft)

```svelte
<!-- src/routes/(app)/onboarding/step-2/+page.svelte -->
<script lang="ts">
  import type { PageData, ActionData } from './$types';
  let { data, form }: { data: PageData; form: ActionData } = $props();
  const v = (f: string, fallback: string) => form?.values?.[f] ?? fallback;
</script>

<nav aria-label="Progress"><p>Step 2 of 3</p></nav>
<form method="POST">
  <label for="company">Company</label>
  <input id="company" name="company" value={v('company', data.draft.company ?? '')}
         aria-invalid={form?.errors?.company ? 'true' : undefined}
         aria-describedby={form?.errors?.company ? 'company-error' : undefined} />
  {#if form?.errors?.company}<p id="company-error" class="error">{form.errors.company}</p>{/if}

  <label for="size">Team size</label>
  <select id="size" name="size">
    {#each ['1-10', '11-50', '51-200', '200+'] as opt}
      <option value={opt} selected={v('size', data.draft.size ?? '') === opt}>{opt}</option>
    {/each}
  </select>
  {#if form?.errors?.size}<p class="error">{form.errors.size}</p>{/if}

  <a href="/onboarding/step-1">Back</a>
  <button>Continue</button>
</form>
```

## Why this shape
- Each step is a route with its own action, so the flow is a sequence of ordinary
  server-validated forms. It works without JavaScript: submit, validate, redirect.
- State lives in a server-side draft keyed to the user, so progress survives
  reloads and device changes, and the server re-validates every step. A client-only
  wizard (all steps in one component with hidden state) fails the no-JS baseline and
  moves the trust boundary into the browser.
- The layout guard prevents skipping ahead and lets the user resume at the right
  step.
- `saveDraft` is idempotent per step, so a refresh or retry does not corrupt state.
- The final step calls `finalize` (ideally in a transaction) and clears the draft.

## Tradeoffs
- Server drafts cost a schema and writes per step. For a short, low-stakes form,
  client-side state (or a single form) may be enough. Match persistence to stakes;
  see the draft-saving discussion in `references/progressive-enhancement.md`.

## Related references
- `references/progressive-enhancement.md` (draft saving, baseline)
- `references/form-actions-guide.md` (redirect flow, transactions)
