---
title: "Authentication"
concepts:
  - password-hashing
  - server-side-sessions
  - json-web-tokens
  - token-revocation
  - cookie-security-and-csrf
  - multi-factor-authentication
  - single-sign-on
related:
  - 07-security/02-oauth2.md
  - 07-security/03-authorization.md
  - 02-scalability-and-reliability/07-rate-limiting.md
  - 01-communication/01-client-server.md
---

# Authentication

Authentication answers **who is making this request**. Authorization answers **what that caller is allowed to do**, and is covered in [authorization](./03-authorization.md).

Every system that has users has to solve the same chain of problems: store a secret it can verify without being able to leak it, prove on every later request that the caller is the same person who logged in, and survive attackers who try millions of passwords, steal cookies, or phish users. This note walks that chain from the password database to single sign-on.

## Storing passwords

A password is never encrypted, because anything that can be decrypted can be stolen together with its key. It is **hashed** with a one-way function, and login hashes the submitted password and compares the results.

The hash function matters more than anything else in this section.

- **Fast hashes fail.** SHA-256 is designed to be fast. A single modern GPU computes billions of SHA-256 hashes per second, so a leaked table of SHA-256 password hashes falls to brute force and dictionary attacks in hours
- **Slow, memory-hard hashes hold up.** Argon2id (the current recommendation), scrypt, and bcrypt are deliberately expensive. Each guess costs tens of milliseconds and, for Argon2id and scrypt, a large amount of memory, which removes most of the GPU advantage
- **A work factor is tunable.** Raise it as hardware gets faster, and rehash a user's password with the new parameters the next time they log in successfully

Every hash is combined with a **salt**: a random value generated per user and stored next to the hash. Two users with the same password get different hashes, and precomputed tables (rainbow tables) become useless because each salt needs its own table.

```plaintext
users table

user_id | password_hash
--------+-------------------------------------------------------------------------
42      | $argon2id$v=19$m=65536,t=3,p=4$c2FsdHNhbHRzYWx0$Hk3...base64 hash...
          |          |       |                |                |
          algorithm  version  cost parameters  salt (random)    hash output

the stored string is self-describing: algorithm, parameters, and salt travel with the hash,
so the work factor can be raised later without a schema change
```

A **pepper** is a second secret added to every hash, but unlike the salt it is stored outside the database (in a secrets manager or HSM). A leaked database alone is then not enough to start guessing. It is optional defense in depth.

Two more practices round this out:

- **Check against breached passwords** at signup and password change. Refusing passwords that appear in known breach corpora blocks the most guessable choices far better than complexity rules
- **Never log passwords**, including in request logs, error traces, and analytics events. This is a common way a carefully hashed password leaks in plaintext anyway

## Sessions

After a successful login, the server needs a way to recognize the same user on later requests without asking for the password again. The classic answer is a **server-side session**.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as App server
    participant S as Session store (Redis)
    participant DB as User database

    B->>A: POST /login (email, password)
    A->>DB: load password hash
    A->>A: verify with Argon2id
    A->>S: create session {user_id: 42, expires}
    S-->>A: session_id = random 128-bit value
    A-->>B: Set-Cookie: sid=... HttpOnly Secure SameSite=Lax

    B->>A: GET /orders (Cookie: sid=...)
    A->>S: look up sid
    S-->>A: user_id 42
    A-->>B: 200, orders for user 42
```

- The session ID is an **opaque random value** with no meaning of its own. All state (user, roles, expiry) lives on the server
- Logging out, or revoking a stolen session, is a single delete in the store, and it takes effect on the next request
- Regenerate the session ID on login and on privilege changes, so an attacker who planted a session ID before login (session fixation) cannot ride it afterwards

Keeping sessions in a shared store, rather than in one server's memory, is what keeps the application tier stateless. See [client-server](../01-communication/01-client-server.md) for where session state can live.

## Tokens and JWTs

The alternative to a server-side lookup is a **self-contained token**: the server signs a statement of who the user is, hands it to the client, and later verifies the signature instead of looking anything up. The common format is a **JSON Web Token (JWT)**.

A JWT is three base64url parts separated by dots:

```plaintext
eyJhbGciOiJSUzI1NiIsImtpZCI6ImsxIn0 . eyJzdWIiOiI0MiIsImV4cCI6MTc2...} . SflKxwRJSMeKKF2QT4fwpM...
          header                                payload (claims)                  signature

header   {"alg": "RS256", "kid": "k1"}                    which algorithm and which key signed it
payload  {"sub": "42", "iss": "https://auth.example.com",
          "aud": "orders-api", "exp": 1767225600,
          "scope": "orders:read"}                         who, issued by whom, for whom, until when
signature  sign(header + "." + payload, private key)      proves the first two parts were not altered
```

The payload is **encoded, not encrypted**. Anyone holding the token can read it, so it must never carry secrets.

There are two ways to sign:

- **HS256 (shared secret)**: The same secret signs and verifies. Simple, but every service that verifies tokens holds a secret that can also mint them
- **RS256 or ES256 (key pair)**: The identity provider signs with a private key, and every service verifies with the public key, fetched from a **JWKS endpoint** and selected by the `kid` header. Verifiers cannot mint tokens, and keys can be rotated by publishing a new one. This is the right default when more than one service verifies tokens

Validating a JWT means checking all of these, every time:

1. The **signature**, with a key from the expected issuer's key set
2. The **algorithm**, pinned to the one you expect. Never let the token's own `alg` header choose, and never accept `alg: none`
3. **`exp`** (and `nbf`), with a small allowance for clock skew
4. **`iss`**, so a token from another issuer is rejected
5. **`aud`**, so a token minted for a different service cannot be replayed against this one

## Sessions vs JWTs

| Aspect                       | Server-side session                       | Self-contained JWT                            |
| ---------------------------- | ----------------------------------------- | --------------------------------------------- |
| Server state                 | A session store lookup on every request   | None, verification is local                   |
| Revocation                   | Immediate (delete the session)            | Hard, the token stays valid until it expires  |
| Size on every request        | A short opaque ID                         | Hundreds of bytes to a few KB                 |
| Verification across services | Every service needs the session store     | Any service with the public key               |
| Data freshness               | Always current                            | Claims are frozen until the token is reissued |
| Typical home                 | Browser apps talking to their own backend | APIs, mobile apps, service-to-service calls   |

The core weakness of a JWT is **revocation**. A stolen token, or one belonging to a user who was just fired, remains valid until `exp`. The standard answers:

- **Short-lived access tokens plus refresh tokens**: Access tokens live for minutes, and a longer-lived refresh token (which the auth server can revoke) obtains new ones. Revocation then takes effect within one access-token lifetime. See [OAuth 2.0](./02-oauth2.md) for refresh token rotation
- **A denylist** of revoked token IDs (`jti`) checked on each request, which brings back a lookup but only for a small set
- **Opaque tokens with introspection**, where the API asks the auth server whether a token is active, which is a session lookup by another name

A common pragmatic split: browser apps use cookie sessions, and APIs consumed by mobile clients and other services use short-lived JWTs.

## Cookies and browser security

When a browser holds the credential, the cookie flags are part of the security design.

- **HttpOnly**: JavaScript cannot read the cookie, so an XSS bug cannot exfiltrate the session
- **Secure**: The cookie is only sent over HTTPS
- **SameSite**: Controls whether the browser sends the cookie on cross-site requests. `Lax` (a common default) withholds it on cross-site subrequests and form posts, and `Strict` withholds it on all cross-site navigation

**CSRF (cross-site request forgery)** is the attack cookies make possible. A malicious page makes the victim's browser send a request to your site, and the browser attaches the session cookie automatically. Defenses:

- **SameSite cookies**, which stop the browser from attaching the cookie to most cross-site requests
- **CSRF tokens**: A random per-session value embedded in forms and required on state-changing requests. A malicious site cannot read it, so it cannot forge a valid request
- **Checking the `Origin` header** on state-changing requests

Storing tokens in `localStorage` avoids CSRF, because nothing is sent automatically, but any XSS bug can then read the token and send it anywhere. An HttpOnly cookie limits the damage of XSS to what the attacker can do from inside the page. For browser apps, an HttpOnly session cookie, possibly behind a [backend for frontend](../06-architecture-patterns/06-backend-for-frontend.md), is usually the safer default.

## Multi-factor authentication

A password alone fails to phishing, reuse, and breaches. A second factor of a different kind (something you have, or something you are) stops most account takeovers.

- **TOTP** (authenticator apps): A six-digit code derived from a shared secret and the current time. Works offline, but the code can still be phished in real time by a proxy site
- **Push approval**: A prompt on the user's phone. Convenient, but vulnerable to "MFA fatigue", where an attacker sends prompts until the user taps approve. Number matching reduces this
- **SMS codes**: Better than nothing, but the weakest option. SIM swapping and interception let attackers receive the code
- **WebAuthn and passkeys**: The device creates a key pair per site, keeps the private key, and signs a server challenge. The browser binds the signature to the real origin, so a look-alike phishing site gets nothing usable. Passkeys are the only common factor that is **phishing resistant**, and they can replace the password entirely

Recovery codes, issued at enrollment, keep a user with a lost device from depending on support staff to get back in.

## Single sign-on

Single sign-on (SSO) lets a user log in once at an **identity provider (IdP)** and access many applications, each a **service provider (SP)** or relying party, without separate passwords. For B2B products, supporting a customer's IdP (Okta, Microsoft Entra ID, Google Workspace) is usually a hard requirement.

```mermaid
sequenceDiagram
    participant U as User browser
    participant App as Application (SP)
    participant IdP as Identity provider

    U->>App: open app, not logged in
    App-->>U: redirect to IdP with an authentication request
    U->>IdP: log in (password, MFA)
    IdP-->>U: redirect back with a signed assertion or ID token
    U->>App: deliver assertion or code
    App->>App: verify signature, issuer, audience, expiry
    App-->>U: create local session
```

- **SAML**: XML-based, signed assertions passed through the browser. Older, common in enterprise
- **OpenID Connect (OIDC)**: An identity layer on top of OAuth 2.0 that returns a signed ID token (a JWT). Simpler to implement and the default for new systems. See [OAuth 2.0](./02-oauth2.md) for the flows underneath

In both cases the application still creates its own local session after verifying the IdP's response, and the IdP becomes a critical dependency for login availability.

## Protecting the login

The login endpoint is the most attacked endpoint in most systems.

- **Credential stuffing**: Attackers replay username and password pairs leaked from other sites. Rate limiting per account and per IP, breached-password checks, bot detection, and MFA all help. See [rate limiting](../02-scalability-and-reliability/07-rate-limiting.md)
- **Lockout trade-offs**: Locking an account after N failures stops guessing but lets an attacker lock out any user they choose. Prefer progressive delays, CAPTCHA challenges, or step-up verification over hard lockouts
- **Generic errors**: Respond to failed logins and password resets the same way whether or not the account exists, so the endpoint cannot be used to enumerate users
- **Account recovery is the weakest link**: A reset flow that emails a link is only as strong as the user's mailbox, and a support desk that resets MFA over the phone undoes the second factor. Use short-lived, single-use reset tokens, notify the user on every reset, and treat recovery with the same care as login

## Common pitfalls

- Hashing passwords with SHA-256 or MD5, with or without a salt
- Putting sensitive data in a JWT payload, assuming it is encrypted
- Accepting the algorithm named in the token header, or `alg: none`
- Long-lived JWTs with no revocation path
- Session cookies without `HttpOnly`, `Secure`, and a `SameSite` policy
- Not rotating the session ID after login
- Error messages that reveal whether an account exists
- A strong login protected by MFA next to a weak, unverified recovery flow

## Interview talking points

- Store passwords with a salted, slow, memory-hard hash (Argon2id, bcrypt, scrypt), never encrypted and never with a fast hash
- Sessions give instant revocation at the cost of a lookup. JWTs give local verification at the cost of revocation. Say which you pick and why
- For JWTs, name the validation steps: signature with a pinned algorithm, `exp`, `iss`, and `aud`. Prefer asymmetric signing with a JWKS endpoint when many services verify
- Handle revocation with short-lived access tokens plus revocable refresh tokens
- In browsers, prefer HttpOnly, Secure, SameSite cookies, and explain how that interacts with CSRF and XSS
- Offer MFA, and name passkeys as the phishing-resistant option
- For B2B, support SSO through OIDC or SAML, and remember the IdP becomes a login dependency
- Protect the login and recovery flows against credential stuffing and enumeration

## Reference materials

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [RFC 7519 - JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
