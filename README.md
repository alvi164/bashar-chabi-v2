# Bashar Chabi (বাসার চাবি)

> “বাসার চাবি, এখন আপনার হাতে” — *Find your home. Take care of it.*

Bashar Chabi is a mobile-first, bilingual (Bangla-first, with an English
switch) rental-property and household-services marketplace for Dhaka,
Bangladesh. It is a React 19 + TypeScript progressive web app (PWA) backed by
Firebase Authentication and Cloud Firestore.

## Status

- **Version:** 1.0.0 (see `package.json`)
- **Stage:** MVP pilot. Core flows are implemented in the client: public
  property discovery, tenant favourites and visit requests, landlord listing
  drafts with admin moderation, household-service requests with admin
  assignment, role dashboards, and admin review screens.
- **Deployment:** Firebase Hosting is configured (`firebase.json`, plus the
  auto-generated hosting workflows in `.github/workflows/`) for the Firebase
  project named in `.firebaserc` (`bashar-chabi`). **Confirm the live
  deployment URL before publishing it** — this README deliberately does not
  claim a production URL, user count, or usage metric that has not been
  verified.

## Who it serves

| Role | What they can do |
| --- | --- |
| Tenant | Browse published homes, filter by rent/area, save favourites, request inspections |
| Landlord / authorised agent | Draft listings, keep the exact address private, submit for moderation |
| Service customer | Request household services in the launch categories |
| Service provider | Work on jobs assigned by an administrator |
| Administrator | Moderate listings, assign providers, review reports and audit logs |

Launch service categories: moving, cleaning, plumbing, electrical, AC
service, and appliance repair.

## Technology

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, `lucide-react`
- **Routing:** React Router DOM v7
- **PWA:** `vite-plugin-pwa`, web app manifest, install prompt, offline banner
- **Backend:** Firebase Authentication, Cloud Firestore, Firestore Security
  Rules (`firestore.rules`), composite indexes (`firestore.indexes.json`)
- **Localisation:** dictionary-based Bangla/English context with
  `localStorage` persistence (`src/localization/`)
- **Testing:** Vitest unit tests; Firestore rules tests under
  `src/tests/security/` (emulator-backed assertions run when a Firestore
  emulator is reachable, static rule assertions always run)

## Architecture

```
src/
├── components/    common UI, navigation, property/service cards
├── firebase/      app config, auth context, error mapping
├── hooks/         online status, PWA install
├── layouts/       responsive root shell
├── localization/  bn/en dictionaries + language context
├── pages/         public, dashboard (role-based), admin
├── repositories/  Firestore data access (properties, users)
├── tests/         unit/ and security/ Vitest suites
├── types/         domain interfaces and allowed enums
└── utils/         currency (৳, Bangla digits), date (Asia/Dhaka),
                   validation/state machines, privacy-conscious analytics
scripts/
└── bootstrap_admin.ts   server-side admin-claim bootstrap (Admin SDK)
```

Data model highlights (enforced in `firestore.rules`, deny-by-default):

- `users/{uid}` — public profile; readable only by its owner or an admin.
  Normal users can never self-select the `admin` role.
- `privateProfiles/{uid}` — isolated PII (e.g. phone); owner-only.
- `properties/{id}` — publicly readable only when `published`; creation must
  start as `draft` and pass moderation (`pending_review` → `published` /
  `rejected`, admin-only, rejection reason mandatory).
- `propertyPrivate/{id}` — exact address; owner/admin only, never public.
- `visits`, `serviceRequests`, `reports`, `favourites`, `serviceProviders` —
  participant-scoped access with explicit state-transition rules.
- `auditLogs` — admin-readable, client write-protected.

Administrator authority comes only from the Firebase Auth custom claim
`admin: true`, granted server-side (see below), never from a client-editable
Firestore field.

## Getting started

Prerequisites: Node.js 20+ and npm 10+.

```bash
git clone https://github.com/alvi164/bashar-chabi-v2.git
cd bashar-chabi-v2
npm ci
cp .env.example .env   # then fill in your own Firebase web config values
npm run dev            # http://localhost:3000
```

Notes:

- `.env.example` contains placeholders only. Firebase web config values are
  not secrets in the usual sense, but use your own project's values for your
  own deployment, and never commit service-account keys or other server
  credentials. `.env*` files are git-ignored except `.env.example`.
- Without `VITE_FIREBASE_*` values the app falls back to
  `firebase-applet-config.json`. Review that file before deploying anywhere
  new.
- For local backend work, set `VITE_USE_FIREBASE_EMULATOR=true` and run the
  Firebase emulators (Auth on 9099, Firestore on 8080, UI on 4000 — see
  `firebase.json`). The Firebase CLI is not a project dependency; install it
  separately if you need it.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Vite dev server on port 3000 |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Vitest suite (`vitest run`) |
| `npm run bootstrap:admin` | Grant/revoke the admin claim (server-side, see below) |

CI (`.github/workflows/ci.yml`) runs `npm ci`, typecheck, tests, and build
on pushes and pull requests to `main`. The Firebase Hosting workflows deploy
on merge to `main` and create preview channels for same-repository PRs.

## Administrator bootstrap

Admin claims are granted only with the Firebase Admin SDK in a privileged
environment with Application Default Credentials for the target project:

```bash
npm run bootstrap:admin -- <email-or-uid>           # grant
npm run bootstrap:admin -- <email-or-uid> --revoke  # revoke
```

`firebase-admin` is therefore a devDependency: it is used by this script
only and is never bundled into the client. Review the script before running
it — it can create the target Auth user if none exists.

## Security

See [SECURITY.md](SECURITY.md) for the reporting policy, the trust model,
and known hardening notes. Highlights: deny-by-default Firestore rules,
owner/admin-only user profiles, isolated private profiles and property
addresses, HTTPS-only image URLs, allowlisted roles/categories, and
state-machine validation shared between the client and the rules.

## Known limitations

- No online payments: rent, deposits, and provider payouts are settled
  directly between the parties.
- Moderation and provider assignment are manual (admin-driven).
- Pilot geography is Dhaka only.
- Property images are up to 8 HTTPS URLs; direct binary upload
  (Firebase Storage or similar) is not integrated yet.
- Analytics (`src/utils/analytics.ts`) is an allowlisted, non-PII
  abstraction that currently only logs in development; no analytics
  provider is wired up.
- End-to-end (browser) tests are not in place yet; coverage is unit tests
  plus Firestore rules tests.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
