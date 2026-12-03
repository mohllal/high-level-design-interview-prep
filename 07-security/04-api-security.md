---
title: "API security"
concepts:
  - api-threat-model
  - broken-object-level-authorization
  - api-keys
  - hmac-request-signing
  - service-to-service-identity
  - edge-protection
related:
  - 07-security/01-authentication.md
  - 07-security/03-authorization.md
  - 02-scalability-and-reliability/07-rate-limiting.md
  - 01-communication/06-rest-api.md
---

# API security

An API is the front door to your data, and unlike a web page it is designed to be called by programs. Anyone can script thousands of requests a second, change any field in a request, and try every ID in sequence. Security for an API is therefore less about hiding endpoints and more about checking, on every single request, who is calling, what they are allowed to touch, and how much they are allowed to consume.

This note covers the threat model, the risks that cause most real API breaches, the credential schemes APIs use (API keys, signed requests, service identity), and the layers in front of the API that absorb abuse. How users log in is covered in [authentication](./01-authentication.md), delegated access in [OAuth 2.0](./02-oauth2.md), and permission models in [authorization](./03-authorization.md).

## Threat model

Before choosing controls, name who you are defending against and what they want.

- **Who calls the API**: Your own web and mobile clients, partner integrations, internal services, and anyone on the internet who has read your client's network traffic
- **What they can try**: Replay or modify any request, call endpoints your UI never exposes, enumerate IDs, send huge or malformed payloads, steal credentials from a leaked repository or a compromised device, and flood you with traffic
- **What is worth stealing**: Other customers' data, account takeover, free use of paid resources, and access to your internal network through the API server itself

The key assumption: **the client is not trusted**. Anything the client enforces (hidden buttons, disabled fields, client-side validation) is a convenience, not a control. Every check that matters runs on the server.

## The most common API risks

The OWASP API Security Top 10 lists the failures that cause most API breaches. The ones below come up in almost every design review.

### Broken object level authorization (BOLA)

The API checks that the caller is logged in, but not that the object they asked for belongs to them.

```plaintext
GET /api/invoices/1001    Authorization: Bearer <alice's token>   -> Alice's invoice (correct)
GET /api/invoices/1002    Authorization: Bearer <alice's token>   -> Bob's invoice   (BOLA)
```

This is the most common serious API vulnerability, because it is invisible in normal testing. Every user only clicks on their own objects. An attacker just changes the number.

The fix is an ownership or permission check on every object access, in the data layer, not in the controller: `SELECT ... WHERE id = :id AND tenant_id = :caller_tenant`. Random, non-sequential IDs make enumeration harder, but they are not a fix on their own. See [authorization](./03-authorization.md) for permission models and where checks belong.

### Broken authentication

Weak or missing checks on who the caller is: tokens that are never validated for signature or expiry, long-lived credentials with no rotation, login endpoints with no brute-force protection, or password reset flows that leak whether an account exists.

The fix is to validate every token fully (signature, issuer, audience, expiry), keep access tokens short-lived, and rate limit login and reset endpoints per account and per IP. Details are in [authentication](./01-authentication.md) and [OAuth 2.0](./02-oauth2.md).

### Excessive data exposure and mass assignment

Two mirror-image mistakes that both come from binding database objects directly to the API.

- **Excessive data exposure**: The API returns the whole user record (password hash, internal flags, other users' emails in a nested object) and relies on the client to show only some fields. Anyone reading the raw response sees everything
- **Mass assignment**: The API copies every field of the request body onto the object. A client that adds `"role": "admin"` or `"balance": 1000000` to a profile update gets it saved

The fix for both is explicit response and request schemas. Return only the fields a response model lists, and accept only the fields a request model allows, rejecting or ignoring the rest.

### Unrestricted resource consumption

Requests that are cheap to send and expensive to serve: no rate limits, unbounded page sizes, uploads with no size cap, a search that can scan the whole table, or an endpoint that sends an SMS (which costs real money) on every call.

The fix is limits everywhere: per-client [rate limits](../02-scalability-and-reliability/07-rate-limiting.md) and quotas, maximum page and batch sizes, body size limits, query timeouts, and tighter limits on expensive or costly operations.

### Server-side request forgery (SSRF)

Any feature that makes the server fetch a URL the client supplies (link previews, webhook registration, "import from URL", image fetching) can be pointed at addresses only the server can reach.

```plaintext
POST /api/preview   {"url": "http://169.254.169.254/latest/meta-data/iam/security-credentials/"}

the API server fetches the URL from inside the cloud network
-> reads the instance metadata service
-> returns temporary cloud credentials to the attacker
```

Cloud instance metadata endpoints are the classic target, along with internal admin panels and databases that trust the internal network.

The fix:

- **Allowlist** the destinations when you can (only specific domains or schemes)
- **Resolve, then check** the IP after DNS resolution and block private, loopback, and link-local ranges, so a public hostname that resolves to an internal address is caught
- **Disable redirects** or re-check every hop
- **Fetch from an isolated egress proxy** with no access to internal networks
- **Require hardened metadata access** (for example session-token-based metadata access on cloud instances)

### Injection

User input ends up interpreted as code: SQL, shell commands, LDAP or NoSQL queries, or templates. The fix has not changed in decades. Use parameterized queries and safe APIs that keep data and code separate, never build commands by string concatenation, and validate input against a schema at the boundary.

## API keys

An API key is a long random string that identifies a **calling application or integration**, not a user. It is the simplest credential for server-to-server access to a public API.

```plaintext
sk_live_7Hq2mN...  (shown to the developer once)
|_____| |______________________|
 prefix        random secret (at least 128 bits of entropy)

stored server side: prefix + hash(secret), never the secret itself
```

How to handle them well:

- **Generate with a secure random source**, with enough entropy that guessing is impossible
- **Show the key once** at creation time, then store only a hash of it. A database leak then exposes no usable keys. Because the key is high-entropy, a fast hash such as SHA-256 is enough (unlike passwords, which need a slow hash)
- **Use a visible prefix** such as `sk_live_` that says what the key is and which environment it belongs to. It lets support identify keys, and lets secret scanners in code hosting platforms detect leaked keys automatically
- **Scope each key** to the minimum permissions and, where possible, to specific IP ranges
- **Support rotation**: Allow two active keys at once so a client can switch without downtime, then revoke the old one
- **Revoke instantly** when a key leaks, and make the lookup fast enough (cached by prefix) to check on every request

An API key in a request header proves only that the caller has the key. If it leaks, the attacker is the caller. For anything sensitive, pair keys with request signing or move to short-lived tokens.

## Request signing with HMAC

With a bearer credential, the secret itself travels on every request. With **request signing**, the secret never leaves either side. The client computes a signature over the request using a shared secret, and the server recomputes it to verify.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C: canonical = method + path + timestamp + nonce + sha256(body)
    Note over C: signature = HMAC-SHA256(secret, canonical)
    C->>S: POST /orders, X-Timestamp, X-Nonce, X-Signature, body
    Note over S: reject if timestamp is older than 5 minutes
    Note over S: reject if nonce was already seen in that window
    Note over S: recompute HMAC with the stored secret
    Note over S: compare with constant-time equality
    S-->>C: 201 Created (or 401 if any check fails)
```

The parts that make it safe:

- **Canonical request**: Both sides build exactly the same string from the request (method, path, sorted query parameters, chosen headers, body hash). Any difference in formatting breaks verification, so the format must be specified precisely
- **Integrity**: Because the body hash is signed, an attacker cannot change the amount in a payment request without invalidating the signature
- **Timestamp and nonce for replay protection**: A captured request is valid only within a short window, and a nonce cache rejects exact duplicates inside that window
- **Constant-time comparison**: Comparing signatures byte by byte and returning early on the first mismatch leaks timing information. Use the language's constant-time compare function

The most common place you will meet this is **webhook signatures**. The sender signs each webhook payload with a secret shared at registration time, and the receiver verifies the signature and timestamp before trusting the event. See [webhooks](../01-communication/05-communication-patterns.md#webhooks). Cloud provider APIs use the same idea for every request.

## Service-to-service identity

Inside a system, services call each other constantly. Long-lived shared secrets (a static API key in every service's config) are the weak point: they leak through logs and repositories, nobody rotates them, and one leak grants access everywhere.

The modern approach:

- **Mutual TLS (mTLS)**: Both sides of every connection present a certificate. The server knows which service is calling, not just that the traffic is encrypted. A service mesh usually handles this transparently with sidecar proxies
- **Workload identity**: Each workload gets a cryptographic identity from the platform based on where it runs (SPIFFE IDs such as `spiffe://example.org/payments` are a common standard, and cloud providers issue similar identities to instances and pods)
- **Short-lived credentials**: Certificates and tokens that expire in minutes or hours and are renewed automatically. A stolen credential is useless soon after it is stolen, and rotation happens by default instead of by heroic effort
- **Authorize per service**: Identity alone is not enough. A policy such as "only `orders` may call `payments` on `POST /charges`" limits the blast radius of a compromised service

See [service infrastructure patterns](../06-architecture-patterns/05-service-infrastructure-patterns.md) for meshes and secret distribution.

## Edge protection

Several layers in front of the API absorb abuse before it reaches your servers.

```plaintext
internet --> CDN / DDoS absorption --> WAF --> API gateway --> services
             absorbs volumetric       blocks       auth, rate      business logic,
             floods at the edge       known        limits,         object-level
                                      attack       quotas          authorization
                                      patterns
```

- **DDoS absorption**: Large volumetric attacks are absorbed by a [CDN](../02-scalability-and-reliability/06-cdn.md) or a dedicated DDoS service with far more bandwidth than your origin. Keep the origin reachable only through it
- **Web application firewall (WAF)**: Rules that block known attack patterns (injection payloads, malformed requests, known bad paths). Useful as a filter, never a substitute for fixing the application
- **Bot detection**: Behavioral signals, device fingerprinting, and challenges for endpoints that attract automation such as login, signup, and checkout
- **IP reputation**: Block or challenge traffic from known abusive ranges, with care, since shared IPs (carrier networks, corporate proxies) carry legitimate users too

## Input handling

- **Validate at the boundary against a schema** (OpenAPI, JSON Schema, or typed request models): types, formats, lengths, ranges, and allowed values
- **Limit sizes**: Maximum body size, maximum array length, maximum nesting depth, and maximum string length. A 2 GB JSON body or a deeply nested document can exhaust memory before validation even runs
- **Reject unknown fields** in requests that change state, which also blocks mass assignment
- **Encode output for its context** (HTML, SQL, shell, logs) instead of trying to sanitize input for every possible destination
- **Treat files as hostile**: Check type by content rather than by extension, store uploads outside the web root, and scan them

## Browser-facing concerns

**CORS** (Cross-Origin Resource Sharing) controls which other websites may read your API's responses from a user's browser. It protects users from a malicious site reading their data through their logged-in session.

What CORS does **not** do: it does not stop anyone from calling your API directly. Scripts, servers, and tools like curl ignore it completely. It is a browser policy, not an access control. Never use `Access-Control-Allow-Origin: *` together with credentials, and do not reflect the request's `Origin` header back without checking it against an allowlist.

If the API uses cookies for authentication, it also needs CSRF protection, covered in [authentication](./01-authentication.md).

Security headers worth setting on browser-facing responses:

- `Strict-Transport-Security` to force HTTPS
- `Content-Security-Policy` to restrict where scripts and resources can load from
- `X-Content-Type-Options: nosniff` to stop the browser guessing content types
- `Frame-ancestors` in the CSP (or `X-Frame-Options`) to prevent clickjacking

## Logging and detection

Prevention is never complete, so you need to notice attacks in progress and reconstruct incidents afterwards.

- **Audit trails**: Record who did what to which object and when, for every sensitive action (permission changes, data exports, payouts). Store them where the application cannot quietly edit them
- **Never log secrets**: Tokens, API keys, passwords, full card numbers, and session cookies must be redacted before logs are written. Logs are copied to many systems and kept for a long time
- **Alert on the patterns attacks produce**: Spikes in 401 and 403 responses, many 404s on sequential IDs (enumeration), a single key or IP calling far more endpoints than usual, and sudden growth in data exported by one account
- **Correlate with request IDs** so a suspicious event can be traced across services, as described in [observability](../02-scalability-and-reliability/12-observability.md)

## Design guidelines

- Authorize every object access on the server, scoped by owner or tenant, in a layer every query passes through
- Use explicit request and response schemas so the API never accepts or returns fields by accident
- Put limits on everything that can be big or expensive: rate, page size, body size, query time
- Prefer short-lived, scoped credentials over long-lived shared secrets, and make rotation routine
- Store only hashes of API keys, show them once, and give them a scannable prefix
- Sign requests or webhooks where integrity and replay protection matter
- Treat any server-side fetch of a user-supplied URL as an SSRF risk
- Layer edge protection (CDN, WAF, gateway) in front, but never rely on it in place of fixing the API

## Interview talking points

- Start from the threat model: the client is untrusted, so every check that matters runs on the server
- Name BOLA as the top API risk and the fix: an ownership or tenant check on every object access, not just "is logged in"
- Avoid excessive data exposure and mass assignment with explicit request and response schemas
- API keys identify applications. Store only a hash, show the key once, scope it, and support rotation with two active keys
- HMAC request signing protects integrity and, with a timestamp and nonce, prevents replay. Webhooks are the everyday example
- Inside the system, use mTLS and short-lived workload identities instead of static shared secrets
- CORS is a browser policy, not access control. It does not stop direct API calls
- Mention SSRF whenever the design fetches a user-supplied URL

## Reference materials

- [OWASP API Security Project](https://owasp.org/www-project-api-security/)
- [SPIFFE](https://spiffe.io/)
