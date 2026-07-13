# Progressive Enhancement

The posture: build a form that works with a plain server round trip, then layer
JavaScript on top for a better experience. If JavaScript fails to load, is
disabled, or errors, the form still works. This reference covers the baseline,
`use:enhance`, loading and submission states, and optimistic UI with rollback.

## Table of contents
- [The no-JS baseline](#baseline)
- [Enhancing with use:enhance](#enhance)
- [Keeping the two paths in agreement](#agreement)
- [Loading and submission states](#loading)
- [Optimistic UI and rollback](#optimistic)
- [Draft saving](#drafts)

## Baseline

A native form needs three things to work without JavaScript: a `method`, an
`action` target (implicit for the current route's `default`, or `?/name` for a
named action), and inputs with `name` attributes. The server action reads the
`FormData`, and on success throws a redirect.

```svelte
<form method="POST">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required />
  <button>Sign in</button>
</form>
```

This posts to the page's `default` action, re-renders with `form` data on `fail`,
and follows the redirect on success. No client code is involved. Verify this path
in review by disabling JavaScript and submitting; it must validate, show errors,
and redirect.

Things that quietly break the baseline: handling submit with an `on:click` that
calls `fetch` instead of a real form submission; a `<button type="button">` where a
submit is needed; inputs without `name`; a `preventDefault` with no server action
behind it.

## Enhance

`use:enhance` intercepts the submit and posts with `fetch`, avoiding a full reload
and letting you update UI in place. Bare `use:enhance` already applies the result
and resets the form on success. Add a callback when you need more.

```svelte
<script lang="ts">
  import { enhance } from '$app/forms';
  let submitting = $state(false);
</script>

<form
  method="POST"
  use:enhance={() => {
    submitting = true;
    return async ({ result, update }) => {
      await update();
      submitting = false;
      if (result.type === 'failure') {
        document.querySelector<HTMLElement>('[aria-invalid="true"]')?.focus();
      }
    };
  }}
>
```

The callback receives `{ formElement, formData, action, cancel, submitter }` before
submit and returns a function receiving `{ result, update }` after. `result.type`
is one of `success`, `failure`, `redirect`, or `error`. Call `update()` to apply
SvelteKit's default behavior; override only deliberately.

## Agreement

The enhanced path and the no-JS path must produce the same outcome: same validation
result, same errors, same redirect target. Divergence is a bug and a security risk,
because a reviewer who checks one path may miss a gap in the other. Concretely:

- Do not add validation in the `use:enhance` callback that the server does not also
  enforce.
- Do not skip the redirect on the enhanced path; let `update()` follow it, or
  handle `result.type === 'redirect'` explicitly.
- Do not show success on the client that the server did not actually grant.

## Loading

Communicate that a submit is in flight and prevent duplicates:

- Set a `submitting` state in the callback and disable the submit button while true.
- Change the button label ("Save" to "Saving...") and expose the busy state to
  assistive technology (see `references/accessibility.md`).
- On the no-JS path there is no in-flight UI; the browser shows its own progress and
  the redirect-after-post prevents refresh resubmission. That is acceptable.

## Optimistic

Optimistic UI updates the interface before the server confirms, then reconciles.
It is right for low-stakes, idempotent updates where the likely outcome is success
and a failure is cheap to undo: toggling a like, checking a to-do, reordering a
list. It is wrong for payments, irreversible actions, or anything where showing a
false success misleads the user in a costly way.

The rule: never be optimistic without a rollback. Capture the previous state,
apply the optimistic change, and on `result.type === 'failure'` or `error`, restore
the previous state and surface the error.

```svelte
<script lang="ts">
  let done = $state(item.done);

  function toggle() {
    const previous = done;
    done = !done;                 // optimistic
    return async ({ result }) => {
      if (result.type === 'failure' || result.type === 'error') {
        done = previous;          // rollback
        // surface an error to the user
      }
    };
  }
</script>

<form method="POST" action="?/toggle" use:enhance={toggle}>
  <input type="hidden" name="id" value={item.id} />
  <button aria-pressed={done}>{done ? 'Done' : 'Mark done'}</button>
</form>
```

The action still validates and authorizes on the server; optimism is a UI
technique, not a reason to trust the client. See `examples/optimistic-action.md`.

## Drafts

For long or multi-step forms, saving drafts protects users from losing work. Two
approaches:

- Client-side (localStorage): cheap, no server work, but lost across devices and
  not available on the no-JS baseline. Fine for convenience on a single device.
- Server-side draft action: a separate action (or endpoint) persists partial state
  keyed to the user, so drafts survive across devices and reloads. Costs a schema
  and periodic saves. Trigger saves on step transitions or a debounced change, and
  make the save idempotent so repeated saves are harmless.

Decide based on stakes and the audience. A survey tolerates localStorage; a long
loan application probably wants server drafts. See `examples/multi-step-form.md`.
