# SvelteKit Form Actions Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Install with skills](https://img.shields.io/badge/install-npx%20skills%20add-black)](https://skills.sh)
[![Built for Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-6f42c1)](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)

A reusable [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
that turns Claude into a senior SvelteKit engineer for form workflows. It helps
design, implement, review, secure, test, and improve login, registration, profile,
upload, multi-step, and other forms using current stable SvelteKit conventions, with
a focus on progressive enhancement, accessibility, validation, security, and
maintainability.

It is not a beginner tutorial. It is opinionated where correctness and safety
demand it (the server is the trust boundary, forms work without JavaScript) and
non-dogmatic everywhere else. Every recommendation comes with why it exists, when to
apply it, when not to, and the alternatives.

## What it does

- Design and implement. Recommends the right mechanism (native action, enhanced
  action, endpoint, or external-API proxy) for a given form and its stakes, then
  implements it working without JavaScript first and enhanced second.
- Review existing forms. Runs a structured audit and emits a report: executive
  summary, a form architecture score (1 to 10), security findings, accessibility
  findings, validation findings, progressive-enhancement findings, immediate fixes,
  a recommended architecture, an example implementation, a migration plan, a test
  plan, references, and the verified version and date.
- Detect problems. Client-only validation, trusting hidden fields, missing server
  authorization, returning secrets, unrestricted uploads, business logic in actions,
  broken progressive enhancement, inaccessible errors, missing duplicate-submission
  protection, open redirects, weak CSRF reasoning, bad cookie configuration, and
  unsafe optimistic UI, each with a detection heuristic and a fix.
- Explain tradeoffs. Native vs enhanced actions vs endpoints vs external APIs,
  optimistic vs confirmed updates, client vs server drafts, schema vs hand-written
  validation.

## When it triggers

Building or reviewing a login, signup, registration, password reset, profile update,
file upload, multi-step, or draft-saving form; asking how to write a form action
(default or named); wanting progressive enhancement with `use:enhance`; needing
server-side or schema validation, field errors, or safe value repopulation; asking
about redirect-after-post, cookies, CSRF, rate limiting, idempotency, optimistic UI,
or accessible error handling; or asking for a review or audit of existing form
actions. It triggers even when the phrase "form action" is not used, for questions
like "why does my form break without JavaScript?" or "is my signup form secure?".

## Contents

```
sveltekit-form-actions/
├── SKILL.md                          # entry point: role, workflow, output format
├── README.md                         # this file
├── references/
│   ├── form-actions-guide.md         # default vs named, fail/redirect/error, enhance
│   ├── validation.md                 # server + client validation, schemas, field errors
│   ├── security-checklist.md         # authz, CSRF, cookies, uploads, rate limiting, secrets
│   ├── accessibility.md              # focus, error association, announcements, labels
│   ├── progressive-enhancement.md    # no-JS baseline, use:enhance, optimistic UI
│   ├── anti-patterns.md              # smells, detection, remediation
│   ├── review-checklist.md           # the full audit checklist
│   ├── test-matrix.md                # what to test and with which tool
│   ├── official-sources.md           # official docs and repos consulted
│   └── version-verification.md       # verification date, method, stability classification
└── examples/
│   ├── login-form.md                 # auth, secure cookie, no enumeration
│   ├── registration-form.md          # schema validation, transactional create
│   ├── profile-update.md             # named actions, authz from locals
│   ├── file-upload.md                # size + magic-byte checks, safe storage
│   ├── multi-step-form.md            # server-driven wizard with drafts
│   ├── external-backend.md           # action proxying a secret-bearing API
│   └── optimistic-action.md          # optimistic update with safe rollback
```

Claude loads `SKILL.md` when the skill triggers, then pulls in the specific
reference or example it needs, so the deep material stays out of context until it is
relevant.

## Design principles

1. The server is the only trust boundary. Client validation and hidden fields are
   conveniences, never controls. Every rule that matters is enforced on the server.
2. Progressive enhancement is the default posture. A form that only works with
   JavaScript is a regression from a plain HTML form.
3. Framework-specific. Advice is grounded in SvelteKit mechanics (actions,
   `use:enhance`, `fail`/`redirect`, cookies, `locals`, the origin check), not
   generic form platitudes.
4. Evidence-based reviews. Findings cite real paths, are ordered by risk, and the
   score is anchored to a rubric.
5. Current and verifiable. The skill instructs Claude to confirm API details and
   feature stability against the official docs, and labels features as stable,
   experimental (remote functions), or deprecated (`$app/stores`).

## Official documentation

- Form actions: https://svelte.dev/docs/kit/form-actions
- SvelteKit: https://svelte.dev/docs/kit
- Svelte: https://svelte.dev/docs/svelte

See `references/official-sources.md` for the full list.

## Installation

Install with the [skills](https://skills.sh) CLI, which works across Claude Code
and other agents:

```bash
npx skills add poolcamacho/sveltekit-form-actions
```

The command clones this repo, detects the skill from `SKILL.md`, and lets you choose
which agents to install it into. You can also install manually by copying the
`sveltekit-form-actions` folder into your agent's skills directory (for Claude Code,
`.claude/skills/`).

## Usage

Once installed, ask naturally, for example "review my SvelteKit auth forms",
"implement a registration form with server validation", "why does my form break
without JavaScript?", or "is it safe to make this update optimistic?". The agent
consults this skill and responds as an engineer, using the report format for reviews.

## License

Released under the [MIT License](LICENSE). Free to use, adapt, and redistribute with
attribution.
