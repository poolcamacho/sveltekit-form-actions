# Example: Optimistic Action with Safe Rollback

A to-do item toggle that updates the UI immediately, then reconciles with the
server. It is optimistic because the change is low-stakes and idempotent, and it
always rolls back on failure. The server still validates and authorizes; optimism is
a UI technique, not a reason to trust the client.

## When this is appropriate
- Low-stakes, idempotent updates where success is the common case and a failure is
  cheap to undo: toggling done, liking, reordering.
- Not for payments, irreversible actions, or anything where a false success misleads
  the user in a costly way. For those, wait for the server and show a real result.

## Folder tree

```
src/routes/(app)/todos/
├── +page.server.ts       # named action: toggle (validate, authorize, update)
└── +page.svelte          # per-item form, optimistic toggle with rollback
src/lib/server/
└── todos.ts              # setDone (server-only, checks ownership)
```

## Action

```ts
// src/routes/(app)/todos/+page.server.ts
import { fail } from '@sveltejs/kit';
import type { Actions } from './$types';
import { setDone } from '$lib/server/todos';

export const actions: Actions = {
  toggle: async ({ request, locals }) => {
    const data = await request.formData();
    const id = String(data.get('id') ?? '');
    const done = data.get('done') === 'true';

    if (!id) return fail(400, { error: 'Missing item.' });

    // setDone checks the item belongs to locals.user before writing.
    const ok = await setDone(locals.user.id, id, done);
    if (!ok) return fail(403, { error: 'Not allowed.' });

    return { success: true };
  }
};
```

The action authorizes ownership on the server. The optimistic UI does not change
that; the client cannot toggle an item it does not own even though the UI updated
instantly.

## Markup (optimistic toggle, rollback on failure)

```svelte
<!-- src/routes/(app)/todos/+page.svelte -->
<script lang="ts">
  import { enhance } from '$app/forms';
  import type { PageData } from './$types';
  let { data }: { data: PageData } = $props();

  // Local reactive copy so we can update optimistically and roll back.
  let items = $state(data.todos.map((t) => ({ ...t })));
  let notice = $state('');

  function toggle(item: { id: string; done: boolean }) {
    const previous = item.done;
    item.done = !item.done;          // optimistic update
    notice = '';
    return async ({ result }) => {
      if (result.type === 'failure' || result.type === 'error') {
        item.done = previous;        // rollback
        notice = 'Could not save the change. Please try again.';
      }
    };
  }
</script>

{#if notice}<p role="alert" class="error">{notice}</p>{/if}

<ul>
  {#each items as item (item.id)}
    <li>
      <form method="POST" action="?/toggle" use:enhance={() => toggle(item)}>
        <input type="hidden" name="id" value={item.id} />
        <!-- send the intended next state; the closure captured the previous one -->
        <input type="hidden" name="done" value={String(!item.done)} />
        <button aria-pressed={item.done}>
          {item.done ? 'Done' : 'Mark done'}: {item.title}
        </button>
      </form>
    </li>
  {/each}
</ul>
```

## Why this shape
- The UI flips immediately for a responsive feel, then the `use:enhance` callback
  reconciles with the server result.
- Rollback is mandatory: on `result.type === 'failure'` or `error`, the previous
  state is restored and the user is told. Without rollback, a failed request leaves
  the UI lying about server state.
- The server validates and authorizes every toggle. Ownership is checked in
  `setDone`, so optimism does not weaken the trust boundary.
- The form still has `method="POST"` and an action target, so without JavaScript the
  toggle performs a normal submit and re-render (no optimism, but it works).
- `aria-pressed` communicates the toggle state to assistive technology.

## Related references
- `references/progressive-enhancement.md` (optimistic UI and rollback)
- `references/anti-patterns.md` (assuming optimistic UI is always safe)
- `references/security-checklist.md` (authorization on every mutation)
