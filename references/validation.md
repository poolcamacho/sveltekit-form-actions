# Validation

How to validate form input in SvelteKit, return field errors, and repopulate
values without leaking anything. Validation library choice is yours; the
principles below are library-neutral.

## Table of contents
- [The trust boundary](#trust-boundary)
- [Server-side validation is the control](#server-validation)
- [Client-side validation is UX only](#client-validation)
- [Schema validation libraries](#schema)
- [Returning field errors](#field-errors)
- [Repopulating values safely](#repopulate)
- [Coercion and normalization](#coercion)

## Trust boundary

Every value in `FormData` is attacker-controlled, including hidden inputs, select
options, disabled fields the client re-enabled, and the declared type of an upload.
The browser is not a place you can enforce anything. Treat client-side checks as
help for honest users and validate again on the server for everyone.

## Server validation

The action must validate every field it uses, on the server, before acting. This
holds whether or not client validation exists and whether or not JavaScript ran.
A minimal hand-written example:

```ts
const email = String(data.get('email') ?? '').trim();
const age = Number(data.get('age'));

const errors: Record<string, string> = {};
if (!/^[^@\s]+@[^@\s]+$/.test(email)) errors.email = 'Enter a valid email.';
if (!Number.isInteger(age) || age < 13) errors.age = 'You must be 13 or older.';

if (Object.keys(errors).length > 0) {
  return fail(400, { errors, values: { email, age: data.get('age') } });
}
```

Validate types, ranges, formats, required-ness, and cross-field rules (password
matches confirmation). Enforce authorization separately (see
`references/security-checklist.md`); a value being well-formed does not mean the
caller is allowed to use it.

## Client validation

Native HTML validation (`required`, `type="email"`, `minlength`, `pattern`) and
JavaScript checks improve the experience: instant feedback, fewer round trips.
They are not controls. Keep them, but never rely on them for correctness or
security. Do not disable the native path to force JavaScript validation; that
breaks progressive enhancement.

## Schema

A schema library (for example Zod, but Valibot, Yup, Arktype, or a hand-rolled
validator are all valid) centralizes the rules, produces typed output, and yields
structured errors you can map to fields. It is worth adopting when forms have more
than a few fields, when the same shape is validated in multiple places, or when you
want one source of truth for client and server rules.

```ts
import { z } from 'zod';

const RegisterSchema = z.object({
  email: z.string().email(),
  password: z.string().min(12),
  terms: z.literal('on', { errorMap: () => ({ message: 'You must accept the terms.' }) })
});

const parsed = RegisterSchema.safeParse(Object.fromEntries(data));
if (!parsed.success) {
  const errors = parsed.error.flatten().fieldErrors;
  const { password, ...safe } = Object.fromEntries(data);
  return fail(400, { errors, values: safe });   // note: password stripped
}
const { email, password } = parsed.data;
```

Tradeoffs: a schema library adds a dependency and a small amount of ceremony for
tiny forms, where hand-written checks are clearer. For anything non-trivial the
single-source-of-truth and typing benefits usually win. Whatever you pick, the
schema runs on the server; running it on the client too is a nice-to-have for
matching messages, not a substitute.

Libraries such as sveltekit-superforms build on this pattern (schema plus
`use:enhance` plus typed errors) and can remove boilerplate. Evaluate them on their
merits; the underlying principles here still apply.

## Field errors

Return errors keyed by field so the UI can place each message next to its input and
associate it for assistive technology.

```svelte
<label for="email">Email</label>
<input
  id="email"
  name="email"
  value={form?.values?.email ?? ''}
  aria-invalid={form?.errors?.email ? 'true' : undefined}
  aria-describedby={form?.errors?.email ? 'email-error' : undefined}
/>
{#if form?.errors?.email}
  <p id="email-error" class="error">{form.errors.email}</p>
{/if}
```

See `references/accessibility.md` for the full accessible error pattern, including
focus movement and announcements.

## Repopulate

Return the user's input so a failed submit does not wipe the form. This is a
courtesy for the no-JS path especially, where there is no client state to fall back
on. The rule: return safe fields only.

- Never return passwords, current or new.
- Never return tokens, secrets, or one-time codes.
- Be cautious returning anything you would not want in a browser-side variable or a
  log.

A blanket `values: Object.fromEntries(data)` is the usual source of leaks because
it sweeps up password and token fields. Strip sensitive keys explicitly, or build
the `values` object from the specific safe fields.

## Coercion

`FormData` gives strings (and `File`s). Normalize before validating: trim strings,
lower-case emails if that is your policy, coerce numbers and booleans explicitly,
and decide how to treat empty strings versus missing (`null`). Checkbox inputs send
their value only when checked and are absent otherwise, so test presence, not a
truthy string. Multi-value fields use `data.getAll(name)`. Getting coercion wrong
produces validation that passes on malformed input or rejects valid input.
