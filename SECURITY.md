# Security Policy

## Reporting a vulnerability

Please report suspected vulnerabilities privately to the repository owner
through GitHub (for example via a private security advisory on this
repository, if enabled) rather than opening a public issue with exploit
details. Include the affected file/route, the impact, and minimal steps to
reproduce. Do not include real user data, credentials, or service-account
keys in a report.

## Trust model

- The browser client is untrusted. All authorisation is enforced by
  Firestore Security Rules (`firestore.rules`, deny-by-default) and, for
  administrators, by the Firebase Auth custom claim `admin: true`.
- Administrator claims are granted or revoked only server-side with the
  Firebase Admin SDK (`scripts/bootstrap_admin.ts`). A Firestore field can
  never make a user an admin, and normal users cannot self-select the
  `admin` role at onboarding.
- `firebase-admin` is a devDependency used only by that script; it is never
  bundled into the client.
- Private data is isolated: `privateProfiles/{uid}` (contact PII) is
  owner-only, and `propertyPrivate/{id}` (exact property address) is
  readable only by the property owner or an admin.
- `users/{uid}` profiles are readable only by their owner or an admin.
  (Earlier rules allowed any signed-in user to `get` any user profile; the
  client only ever reads its own profile, so this was tightened.)
- Property listings are publicly readable only when `published`, must be
  created as `draft`, and can be published/rejected only by an admin, with
  a mandatory rejection reason.
- Image URLs must be HTTPS; roles, service categories, and state-machine
  transitions are allowlisted in both `src/utils/validation.ts` and the
  security rules.
- `auditLogs` are admin-readable and cannot be written by clients.

## Secrets and configuration

- `.env.example` contains placeholders only. Real `.env` files are
  git-ignored; never commit service-account keys or other server
  credentials.
- Firebase web configuration values shipped to the browser are project
  identifiers, not authorisation credentials — access control depends on
  Auth plus Security Rules, not on hiding the web config. Still, use your
  own project's values for your own deployment and review
  `firebase-applet-config.json` (the client's fallback config) before
  deploying.

## Known hardening notes

- The Firestore rules tests in `src/tests/security/` include static
  assertions that always run; emulator-backed assertions only exercise the
  rules when a Firestore emulator is reachable. Run them against the
  emulator before changing rules.
- There is no server-side API layer, rate limiting, or App Check
  enforcement in this repository yet; abuse controls rely on Auth,
  Security Rules, and manual moderation.
- Direct image upload is not integrated; listings reference external
  HTTPS image URLs, whose hosts are outside this project's control.
