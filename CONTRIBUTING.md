# Contributing to Bashar Chabi

Thanks for your interest in improving Bashar Chabi (বাসার চাবি), a bilingual
rental and household-services marketplace for Dhaka.

## Setup

Prerequisites: Node.js 20+ and npm 10+.

```bash
git clone https://github.com/alvi164/bashar-chabi-v2.git
cd bashar-chabi-v2
npm ci
cp .env.example .env   # fill in your own Firebase web config values
npm run dev            # http://localhost:3000
```

Never commit a filled-in `.env`, service-account keys, or other credentials.

## Before opening a pull request

Run the same checks as CI and make sure they pass:

```bash
npm run typecheck
npm test
npm run build
```

## Guidelines

- **Language:** UI copy is Bangla-first with an English switch. Add new
  strings to both dictionaries in `src/localization/` (`bn.ts` and
  `en.ts`); do not hard-code user-facing text in components.
- **Security first:** the client is untrusted. Any data-access change must
  be matched by `firestore.rules`, keeping the deny-by-default posture,
  owner/admin scoping, and allowlisted roles/categories/transitions. Never
  grant privileges from client-editable fields; admin authority is the
  `admin: true` custom claim only.
- **Private data stays private:** contact details belong in
  `privateProfiles`, exact property addresses in `propertyPrivate`. Do not
  copy them into publicly readable documents.
- **Validation:** reuse `src/utils/validation.ts` (HTTPS-only image URLs,
  state machines, input limits) instead of ad-hoc checks, and add or update
  Vitest coverage under `src/tests/`.
- **Analytics:** only allowlisted, non-PII events via
  `src/utils/analytics.ts`. Never send names, phone numbers, addresses, or
  free-text user input to analytics.
- **Dependencies:** prefer the existing stack (React 19, TypeScript, Vite,
  Tailwind CSS v4, Firebase). Explain any new dependency in the PR; keep
  server-only tooling in `devDependencies`.
- **Scope:** keep PRs focused, describe what changed and how you verified
  it, and do not claim a live URL, metric, or user count you have not
  verified.

## Reporting security issues

See [SECURITY.md](SECURITY.md) — please report vulnerabilities privately,
not in a public issue.
