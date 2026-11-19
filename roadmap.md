# Current scope

- [x] Prevent student self-approval and moderation-status spoofing in lesson comments; actual student, admin and temporary moderator database writes passed.
- [x] Hide prayer author identifiers from public readers while preserving anonymous display and owner deletion; direct reads and signed-in/public browser flows passed.
- P3, prayer-counter hardening and audit atomicity remain outside this approved correction.
- [ ] Complete account-dependent authentication validation: valid login, registration submission, email confirmation and delivery, recovery email/link, password change and sign-in with the new password, plus a genuinely expired session. Blocked: no owned email domain is configured, and no disposable inbox or valid test credentials are available; no accounts or existing data were changed.
- [x] Revalidated authentication error presentation without account changes: typecheck passed; invalid-login and invalid/expired-link messages were generic in Portuguese; recovery returned an account-enumeration-safe response; login, recovery, reset-link and registration screens fit a 390px mobile viewport. No technical error details or browser runtime errors appeared.