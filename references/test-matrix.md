# Test Matrix

What to test in a form workflow, and with which tool. The goal is to cover the
server as the trust boundary, both submission paths, and the failure modes that
matter, without over-testing trivial markup. Current stable tooling: Vitest for
unit and component tests (component tests via Vitest browser mode with
vitest-browser-svelte), Playwright for end to end. Confirm current tooling in
`references/official-sources.md`.

## What to test where

| Concern | Layer | Tool |
| --- | --- | --- |
| Validation rules (per field, cross-field) | Service/schema unit | Vitest |
| Authorization (allowed vs forbidden caller) | Action or guard unit | Vitest |
| Action maps outcomes to fail/redirect/error | Action unit | Vitest |
| Domain mutation and transaction behavior | Service unit/integration | Vitest |
| No-JS submit works end to end | Browser (JS disabled) | Playwright |
| Enhanced submit works and matches no-JS | Browser | Playwright |
| Accessible errors (focus, association, announce) | Component/e2e | vitest-browser-svelte / Playwright |
| File upload limits (size, type) | Action/service unit | Vitest |
| Rate limiting and idempotency | Integration/e2e | Vitest / Playwright |

## Unit-testing actions

Actions are functions of a `RequestEvent`. Test them by constructing a minimal
event with a `FormData` request and asserting the return (a `fail` payload) or the
thrown `redirect`. Keep domain logic in services so most rules are tested without a
request at all.

```ts
import { describe, it, expect } from 'vitest';
import { actions } from './+page.server';

function makeEvent(fields: Record<string, string>, locals = {}) {
  const body = new FormData();
  for (const [k, v] of Object.entries(fields)) body.append(k, v);
  return { request: new Request('http://localhost', { method: 'POST', body }), locals } as any;
}

it('rejects a short password with a field error', async () => {
  const result = await actions.register(makeEvent({ email: 'a@b.co', password: 'x' }));
  expect(result?.status).toBe(400);
  expect(result?.data?.errors?.password).toBeTruthy();
});

it('does not echo the password back', async () => {
  const result = await actions.register(makeEvent({ email: 'bad', password: 'secret-value' }));
  expect(JSON.stringify(result)).not.toContain('secret-value');
});
```

The second test encodes the "never return secrets" rule as an assertion, which is a
cheap guard against regressions.

For redirects, assert the thrown value:

```ts
await expect(actions.login(makeEvent({ email, password }))).rejects.toMatchObject({ status: 303 });
```

## End-to-end: no-JS path

The no-JS path is the baseline and the easiest to forget. Playwright can run a
context with JavaScript disabled, submit the form, and assert the server response
(errors rendered, or a redirect followed).

```ts
import { test, expect } from '@playwright/test';

test.use({ javaScriptEnabled: false });

test('login works without JavaScript', async ({ page }) => {
  await page.goto('/login');
  await page.fill('#email', 'user@example.com');
  await page.fill('#password', 'correct-horse-battery');
  await page.click('button[type=submit]');
  await expect(page).toHaveURL('/dashboard');
});
```

Add a companion test for the failure path: a bad password re-renders the form with a
visible, associated error and no redirect.

## End-to-end: enhanced path and parity

Run the same scenarios with JavaScript enabled and assert the same outcomes: same
validation, same errors, same redirect. A parity gap between the two paths is a bug.
Also test the enhanced-only behaviors: the submit button disables while pending,
focus moves to the first error on failure, and optimistic updates roll back when the
server returns a failure.

## What not to over-test

Do not assert on markup that carries no behavior, and do not duplicate a service
unit test at the e2e layer. Prefer many fast service/action unit tests for rules and
a smaller set of e2e tests for the two submission paths and the highest-value
scenarios (auth success/failure, upload limits, duplicate submission).
