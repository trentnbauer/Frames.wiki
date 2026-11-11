# Signing in

Which methods people see depends on what an administrator turned on under *Settings, Server, Sign-in & access*.

## Methods

- **Emailed code.** A 6-character code, single use, valid 10 minutes; five wrong tries void it. Offered only while SMTP (*Settings, Server, Email*) is set up and passing its health check. An email log keeps 30 days of who was sent what subject, never the bodies.
- **Passkeys.** Each person adds passkeys under *Settings, Profile* and signs in with one from the sign-in screen. The passkey belongs to the address the browser used, so one made on one address does not work on another. Only a public key is stored.
- **Providers.** Google, Microsoft, GitHub, any OpenID Connect server, or Cloudflare Access.
- **The shared password**, for a simple single-person setup.
- A **bot check** (Cloudflare Turnstile) can sit in front of sign-in.

Several methods can belong to the same person: link them in *Settings, Profile*.

## Guest accounts

On a share link a guest can just give a name, or make a free guest account with a provider or an emailed code. A guest account keeps their name and email and a *Shared with you* list of the links they opened. It has no library, and needs no place on the allowed list.

## The emergency login

For when nobody can sign in (a provider broke, a passkey was lost). Each time the server starts, Frames makes one temporary administrator and writes its username and password to the server log, which only someone with access to the container can read:

```sh
docker logs frames | grep "EMERGENCY LOGIN"
```

Open `/auth/emergency` and use them.

- The password works **once**.
- If nobody signs in within **five minutes**, the account is deleted.
- Five wrong tries void it and delete it.
- **Signing out deletes it.** A restart removes any that remain.
- It is not counted when Frames checks that an administrator is left.
- Set `EMERGENCY_LOGIN=false` to never make one (see [Environment variables](Environment-variables)). It is also not made while `AUTH_DISABLE` is on, because there is no sign-in to get past.
