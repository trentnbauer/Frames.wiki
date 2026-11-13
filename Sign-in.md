# Signing in

Administrators choose primary sign-in methods under **Settings → Server → Sign-in & access**. A provider's Configure button opens only that provider's configuration. Each person manages their own linked methods, passkeys, session history and two-factor setup under **Your library → Password & security**.

## Primary methods

- **Email code:** a six-character, single-use code valid for ten minutes. Offered while SMTP is configured and its health check passes.
- **Passkeys:** the server stores a public key, not your fingerprint or device PIN. A passkey belongs to the site's relying-party address; changing hostnames can require a different passkey. WebAuthn requires HTTPS or localhost.
- **Providers:** Google, Microsoft, GitHub, supported OpenID Connect/OAuth providers, or Cloudflare Access, as configured by the administrator. Link additional methods to the same account under Password & security.
- **Shared password:** for a simple owner-only setup. It does not create a named personal session and cannot satisfy enforced two-factor authentication.

Guest accounts keep a Shared with you list without receiving a library. A guest can still use a share link without creating an account, according to that link's permissions.

## Two-factor authentication

Under **Password & security → Authenticator app and verification → Manage**, scan the locally generated **QR code** with an authenticator on your phone, then enter its six-digit code. A manual setup key is also available. The QR code is generated in your browser: the secret is never sent to an external QR service. Setup becomes active only after confirmation. Save the **eight recovery codes** shown once; each works once.

Passkeys count as two-factor authentication only when the server verifies a fingerprint, face or device PIN. Existing passkey sign-ins without device verification still work when enforcement is off, but cannot satisfy 2FA. An authenticator you enable voluntarily protects later personal sign-ins even when the server policy is Not enforced.

Server → Sign-in & access offers **Not enforced**, **Enforced for Admins**, and **Enforced for All Members** (including admins, excluding guests). Personal sign-in must be enabled and the administrator must enrol and verify a factor before enabling enforcement. Covered existing sessions must enrol or verify before using private APIs. An unverified primary session cannot replace an existing factor or remove the last required one.

If every factor/recovery code is lost, a verified administrator can use **Server → Members → Manage people → Manage the person → Reset two-factor authentication**, after confirming their identity. This signs out their sessions and removes their authenticator, recovery codes and passkeys, while retaining their library. The policy will require enrolment again after their next primary sign-in.

## Sessions

Password & security lists active personal sessions and the latest 100 successful sign-in events. Sign out one browser without ending the others. History includes the server-observed IP and browser user-agent; older events may not have those details. Shared-password/automatic access has no personal session history.

## Emergency administrator

Each server start can create a temporary administrator for recovery. Read its username and password from the **Docker/server console logs**, then open `/auth/emergency`:

```sh
docker logs frames | grep 'EMERGENCY LOGIN'
```

These credentials are **not retained in the app log**. The in-app viewer, plain-text downloads and ZIP downloads also redact older credential lines. They remain in Docker logs even with application logging set to Errors only.

- The temporary account is **always exempt from 2FA**, including enrolment, under every enforcement policy.
- Its password works once. Five wrong attempts void it.
- It is deleted if unused for five minutes, when signed out, or on the next restart.
- It can reset a locked-out account's security factors and does not count toward the minimum number of regular administrators.
- `EMERGENCY_LOGIN=false` prevents creation. No emergency login is created while `AUTH_DISABLE=true`, because that operator override bypasses Frames authentication and 2FA already. Restore normal protection after recovery.

Try your real provider, passkey device and authenticator on a test account before enforcing 2FA for everyone. Automated coverage uses stand-in identity providers and virtual WebAuthn devices.
