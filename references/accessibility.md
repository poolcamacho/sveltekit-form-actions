# Accessibility

Forms are where accessibility failures hurt most, because a user who cannot
perceive an error cannot correct it and cannot complete the task. This reference
covers labels, error association, focus management, and announcements for
SvelteKit form actions. The techniques are standard HTML and ARIA; SvelteKit only
determines when the error data is available (after `fail`).

## Table of contents
- [Labels and structure](#labels)
- [Associating errors with inputs](#association)
- [Focus management](#focus)
- [Announcing errors](#announce)
- [Success feedback](#success)
- [Loading and disabled states](#loading)
- [Do not rely on color](#color)

## Labels

Every input has a programmatic label. Use a `<label>` with `for` matching the
input `id`, or wrap the input in the label. Placeholder text is not a label; it
disappears on input and is often too low-contrast. Group related controls
(radio sets, an address block) in a `<fieldset>` with a `<legend>`.

```svelte
<label for="email">Email</label>
<input id="email" name="email" type="email" autocomplete="email" required />
```

Set useful `autocomplete` values (`email`, `current-password`, `new-password`,
`one-time-code`) so password managers and browsers help; this is an accessibility
and a security win.

## Association

When an action returns field errors, link each message to its input with
`aria-describedby`, and mark the field invalid with `aria-invalid`. A screen
reader then reads the error when the input receives focus.

```svelte
<script lang="ts">
  import type { ActionData } from './$types';
  let { form }: { form: ActionData } = $props();
</script>

<label for="password">Password</label>
<input
  id="password"
  name="password"
  type="password"
  autocomplete="new-password"
  aria-invalid={form?.errors?.password ? 'true' : undefined}
  aria-describedby={form?.errors?.password ? 'password-error' : undefined}
/>
{#if form?.errors?.password}
  <p id="password-error" class="error">{form.errors.password}</p>
{/if}
```

Only set `aria-invalid` and `aria-describedby` when there is an error, so you do not
point at a non-existent element.

## Focus

After a failed submit, move focus to the first invalid field (or a summary). On the
no-JS path the page reloads and focus resets, so an error summary at the top of the
form, linked to each bad field, is the accessible baseline. On the enhanced path,
move focus in the `use:enhance` callback.

```svelte
<form
  method="POST"
  use:enhance={() =>
    async ({ update }) => {
      await update();
      const firstError = document.querySelector<HTMLElement>('[aria-invalid="true"]');
      firstError?.focus();
    }}
>
```

An error summary is also good practice with JavaScript: a container at the top of
the form listing each error as a link to the field. It gives an overview and a
quick jump, and it covers the no-JS path where programmatic focus is unavailable.

## Announce

A validation error rendered after submit may not be announced if focus does not
move to it. Two complementary techniques:

- Move focus to the field or summary (above), which causes its associated text to
  be read.
- Render errors in a live region so changes are announced without a focus move. Use
  `role="alert"` (assertive) for the error summary, or an `aria-live="polite"`
  region for less urgent status.

```svelte
{#if hasErrors}
  <div role="alert">
    <p>Please fix the following:</p>
    <ul>
      {#each Object.entries(form.errors) as [field, message]}
        <li><a href={'#' + field}>{message}</a></li>
      {/each}
    </ul>
  </div>
{/if}
```

Keep one live region and update its contents, rather than mounting many, so
announcements are predictable.

## Success

Confirm success in a way assistive technology receives. After a redirect-after-post
to a confirmation page, the new page's heading and content convey success on
navigation. For an inline success (enhanced path, no redirect), put the confirmation
in a live region or move focus to a success heading so it is announced.

## Loading

While a submit is pending, disable the submit button to prevent double submission
and convey progress. Communicate the busy state, for example with `aria-busy` on
the form or a visible and screen-reader-available "Saving..." label, not by spinner
alone. Re-enable and restore the label when the response arrives.

## Color

Do not signal errors by color alone. Pair red with an icon, text, and the
`aria-invalid` state so users with low vision or color blindness perceive the
error. The error message text is the primary signal; color is secondary emphasis.
