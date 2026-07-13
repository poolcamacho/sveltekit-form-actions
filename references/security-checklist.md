# Security Checklist

Security controls for SvelteKit form workflows. Each item lists what to check, why,
and the fix. Use this in Mode B reviews and when hardening a new form.

## Table of contents
- [Authorization on every mutation](#authz)
- [Never trust client-supplied identity or authority](#trust)
- [CSRF and the origin check](#csrf)
- [Cookies](#cookies)
- [Redirect safety (open redirect)](#redirects)
- [Rate limiting and abuse prevention](#rate-limiting)
- [File uploads](#uploads)
- [Duplicate submission and idempotency](#idempotency)
- [Sensitive data handling](#sensitive)
- [Logging without leaking secrets](#logging)

## Authz

Check: every mutating action verifies the caller is allowed to perform this
specific operation on this specific resource, reading identity from
`event.locals` (populated in `hooks.server.ts`), not from the request body.

Why: authentication (who you are) is not authorization (what you may do). A logged-
in user is not thereby allowed to edit another user's record. Missing per-action
authorization is one of the most common and most serious findings.

Fix:

```ts
updatePost: async ({ request, locals, params }) => {
  const user = locals.user;
  if (!user) throw redirect(303, '/login');
  const post = await locals.services.posts.byId(params.id);
  if (!post || post.authorId !== user.id) throw error(403, 'Not allowed.');
  // ... proceed
}
```

Authorize inside the action (or a guard the action calls) so it holds for both the
no-JS and enhanced paths. A layout guard is not sufficient for a mutation; it
protects rendering, not the POST.

## Trust

Check: the action does not read `userId`, `role`, `price`, `tenantId`, or similar
authority-bearing values from `FormData` or hidden inputs and trust them.

Why: hidden fields and payloads are fully attacker-controlled. Trusting a hidden
`userId` lets any user act as any other; trusting a hidden `price` lets them set it.

Fix: derive identity from `locals`/session and authoritative data (prices,
ownership) from the server. Use the payload only for genuine user input, and
validate that too.

## CSRF

SvelteKit rejects cross-origin form submissions by default. For POST, PUT, PATCH,
and DELETE with a form-like content type, it compares the request `Origin` header
against the server origin and blocks a mismatch. This is why same-origin form
actions typically do not need a hand-built CSRF token.

Understand the edges:
- The protection targets browser form submissions. It relies on the `Origin`
  header the browser sends. Confirm current behavior and configuration in the docs:
  https://svelte.dev/docs/kit/configuration#csrf.
- `+server.ts` endpoints you expose for non-browser clients are a different threat
  model. If an endpoint performs a state change and can be reached cross-origin,
  reason about CSRF and authentication for it explicitly (token, custom header,
  same-site cookie posture).
- Cookie `sameSite` is a complementary control. `lax` or `strict` reduces cross-
  site cookie sending; do not rely on it alone.

The review finding is usually "no reasoning present": the code neither relies on
the built-in check knowingly nor adds protection where the built-in check does not
apply. Make the reasoning explicit.

## Cookies

Check each cookie set by an auth or session action:
- `httpOnly: true` for session/auth tokens, so page scripts cannot read them.
- `secure: true` in production (may be relaxed on localhost only).
- `sameSite`: `lax` is a sensible default for sessions; `strict` for the most
  sensitive; `none` only with `secure` and a real cross-site need.
- `path` scoped as narrowly as the cookie requires.
- A sensible `maxAge`/`expires`, and deletion (`cookies.delete`) on logout.

Why: a session cookie without `httpOnly` is stealable via XSS; without `secure` it
can leak over plaintext; an over-broad `path` sends it more widely than needed.

## Redirects

Check: any `redirect` whose location comes from user input (a `next`/`returnTo`
query param, a form field) is validated.

Why: `throw redirect(303, url.searchParams.get('next'))` is an open redirect. An
attacker crafts `?next=https://evil.example` and uses your domain to bounce victims
to a phishing page, often after login.

Fix: allow only same-site, relative paths. Reject absolute URLs and protocol-
relative (`//host`) values.

```ts
function safeNext(next: string | null): string {
  if (next && next.startsWith('/') && !next.startsWith('//')) return next;
  return '/';
}
throw redirect(303, safeNext(url.searchParams.get('next')));
```

## Rate limiting

Check: authentication, password reset, signup, and other abuse-prone actions have
rate limiting and, where appropriate, lockout or CAPTCHA on repeated failure.

Why: without limits, login is brute-forceable and password reset and signup are
spammable. This is an abuse and cost problem as much as a security one.

Fix: limit by IP and by identifier (email/account), in `hooks.server.ts` or in the
action, backed by a shared store (Redis or the database) so limits hold across
instances. Return a 429 via `fail(429, ...)` with a generic message. Do not reveal
whether an account exists (see sensitive data). Note that IP-only limiting is
weak behind shared NATs and easy to rotate; combine signals.

## Uploads

Check every file input handler:
- A server-enforced size limit, checked against the actual bytes, not a client
  claim. Also consider a body-size limit at the adapter/proxy layer.
- Content-type validation by inspecting the bytes (magic numbers) where it matters,
  not only the client-declared `file.type` or the extension.
- A generated, safe storage name. Never use the client filename as a path; it can
  contain traversal sequences.
- Storage outside the web root (object storage or a non-served directory), not next
  to servable static files.

Why: unrestricted uploads enable denial of service (huge files), content-type
confusion (an HTML/SVG payload served back and executed), and path traversal.

```ts
const file = data.get('avatar');
if (!(file instanceof File)) return fail(400, { errors: { avatar: 'Choose a file.' } });
if (file.size > 2 * 1024 * 1024) return fail(400, { errors: { avatar: 'Max 2 MB.' } });
const bytes = new Uint8Array(await file.arrayBuffer());
if (!isAllowedImage(bytes)) return fail(400, { errors: { avatar: 'PNG or JPEG only.' } });
```

See `examples/file-upload.md`.

## Idempotency

Check: mutations are protected against double submission (double-click, refresh,
retry). See the duplicate-submission and optimistic-UI entries in
`references/anti-patterns.md`.

Fix layers, cheapest first:
- Redirect-after-post so a refresh re-requests a GET.
- Disable the submit button while a request is pending (enhanced path).
- For high-stakes actions (payments, order placement), an idempotency key: the
  form carries a server-issued unique token, the action records it, and a repeat of
  the same token returns the first result instead of acting twice.

## Sensitive

- Do not return passwords, tokens, or secrets in `fail` data (see
  `references/validation.md`).
- Use uniform, non-enumerating messages for auth and reset: "If that email exists,
  we sent a link", and one "Invalid email or password" for login regardless of
  which was wrong. This avoids account enumeration.
- Hash passwords with a strong algorithm (for example Argon2 or bcrypt) in a
  server-only service. Never log or return the plaintext.
- Keep secret-bearing code under `$lib/server/` or `*.server.ts` so it cannot be
  imported into the client bundle.

## Logging

Check: logs around form handling do not contain passwords, tokens, full request
bodies, or session cookies.

Why: logs are widely accessible and long-lived; a secret in a log is a secret
leaked. Dumping `FormData` or the request body for debugging is a common source.

Fix: log an event and safe identifiers (user id, action name, outcome), never the
credential. Redact known-sensitive keys before logging any object. If you log
validation failures, log which fields failed, not their values.
