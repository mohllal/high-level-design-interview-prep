---
title: "Encryption and key management"
concepts:
  - hashing-vs-encryption-vs-signing
  - symmetric-vs-asymmetric-encryption
  - encryption-in-transit-and-at-rest
  - envelope-encryption
  - key-management-service
  - key-rotation
  - secrets-management
  - tokenization
  - crypto-shredding
related:
  - 07-security/01-authentication.md
  - 07-security/04-api-security.md
  - 01-communication/02-networking-fundamentals.md
  - 03-data-storage/11-object-storage.md
---

# Encryption and key management

Encryption turns readable data into something useless without a key. That moves the problem rather than solving it: the security of every encrypted byte now depends on who can reach the key.

This is why interviews rarely stop at "we encrypt the data". The follow-up questions are always about the key. Where does it live? Who can use it? What happens when it leaks? How do you rotate it without re-encrypting a petabyte?

This note covers which cryptographic tool fits which job, encryption in transit and at rest, envelope encryption with a KMS, rotation, secrets, tokenization, and crypto-shredding. The goal is to reason about designs, not to implement cryptography.

## Four tools that get confused

Hashing, encryption, signing, and MACs all turn bytes into other bytes, but they answer different questions.

| Tool       | Reversible?       | Key                                    | Answers                                               | Typical use                                      |
| ---------- | ----------------- | -------------------------------------- | ----------------------------------------------------- | ------------------------------------------------ |
| Hash       | No                | None                                   | Did these bytes change?                               | Checksums, content addressing, password storage  |
| Encryption | Yes, with the key | Symmetric key or key pair              | Who can read this?                                    | Protecting data in transit and at rest           |
| MAC (HMAC) | No                | One shared secret key                  | Did someone holding the key send this, intact?        | Webhook signatures, signed cookies, API requests |
| Signature  | No                | Private key signs, public key verifies | Did the holder of this private key send this, intact? | JWTs, TLS certificates, software releases        |

The distinctions that matter in a design:

- **A hash has no secret.** Anyone can compute it, so it proves integrity only against accidents, not against an attacker who can recompute it. See [checksums](../03-data-storage/10-checksums.md)
- **Passwords need a special kind of hash.** A deliberately slow, salted function such as Argon2id or bcrypt, never a fast hash and never encryption. See [authentication](./01-authentication.md)
- **A MAC needs a shared secret.** Both sides hold the same key, so either side could have produced the tag. That is fine between two parties who trust each other
- **A signature separates signing from verifying.** Only the private key holder can sign, and anyone with the public key can check. That is what lets many services verify tokens issued by one identity provider without being able to mint them

Encryption alone does not prove integrity. Modern authenticated encryption modes (AES-GCM, ChaCha20-Poly1305) add a built-in integrity tag, which is why they are the default.

## Symmetric and asymmetric encryption

**Symmetric encryption** uses one key to encrypt and decrypt. AES-GCM is the standard choice. It is very fast (hardware support makes it run at gigabytes per second) but both sides must already share the key.

**Asymmetric encryption** uses a key pair. Anything encrypted with the public key can only be decrypted with the private key, and anything signed with the private key can be verified with the public key. RSA and elliptic-curve schemes are the common families. It solves key distribution, because the public key can be shared openly, but it is orders of magnitude slower and limited in message size.

Real systems combine them. Asymmetric cryptography is used to agree on or protect a symmetric key, and the symmetric key does the bulk work.

```plaintext
TLS handshake                                         bulk data

client <---- certificate (public key, signed) ----   server
client ----- key exchange (ECDHE) --------------->   server
            both sides derive the same session key
client <============ AES-GCM with session key ===========> server
            asymmetric: a few messages                symmetric: every byte after that
```

The same split shows up in envelope encryption below, where an asymmetric or KMS-held key protects small data keys and the data keys encrypt everything else.

## Encryption in transit

Data crossing a network should be encrypted with TLS, and that includes traffic inside your own network.

- **Public traffic**: TLS terminates at the edge or load balancer. See [where TLS terminates](../01-communication/02-networking-fundamentals.md#where-tls-terminates)
- **Internal traffic**: "It is inside the VPC" is not a security boundary. One compromised host can read everything sent in plaintext on the same network. Re-encrypt behind the load balancer
- **Mutual TLS between services**: Both sides present certificates, so each service proves its identity as well as encrypting the connection. A service mesh usually issues and rotates these certificates automatically
- **Database and cache connections**: Enable TLS on these too. They are often left in plaintext because they are "internal", and they carry the most sensitive data

## Encryption at rest

Encryption at rest comes in layers, and each one protects against a different attacker. The question to ask is not "is it encrypted" but "who still sees plaintext".

```plaintext
layer                          encrypts                     still sees plaintext
-----------------------------  ---------------------------  ----------------------------------------
full disk / volume             the whole disk               the OS, the database, anyone with a login
database or storage level      table files, objects         the database engine, any DB account
(transparent encryption)
application or field level     chosen fields, in the app    only code that holds the field key
```

- **Full disk or volume encryption**: Protects against a stolen disk or a decommissioned drive. Almost free, and cloud providers enable it by default. It does nothing against an attacker who logs into the running machine
- **Database or storage-level encryption**: The engine or service encrypts files and objects transparently (for example server-side encryption on object storage). It protects backups and snapshots that leave the system, and it can use a KMS key with its own access policy. Anyone with a valid database account still reads plaintext
- **Application-level or field-level encryption**: The application encrypts sensitive fields (a national ID, a bank account number) before writing them. The database only ever stores ciphertext, so a leaked database dump, a compromised DB account, or an operator running ad hoc queries sees nothing useful

Field-level encryption has real costs. You cannot index, sort, or range-query encrypted fields in the normal way. Equality lookups need a separate keyed hash (a blind index) stored next to the ciphertext. Use it for the few fields where exposure is serious, not for whole tables.

## Envelope encryption

Encrypting terabytes directly with one master key does not scale. Every byte would have to travel to wherever the master key lives, and rotating the master key would mean re-encrypting everything. Envelope encryption solves both problems with two levels of keys.

- **Data encryption key (DEK)**: A fresh symmetric key generated per object, file, or record. It encrypts the actual data, locally and fast
- **Key encryption key (KEK)**: A master key held in a KMS that never leaves it. It only ever encrypts and decrypts DEKs, which are tiny
- **Stored together**: The ciphertext is stored next to the encrypted DEK. The plaintext DEK is thrown away after use

```plaintext
encrypt
  app --- "give me a data key" ------------------------------> KMS (holds KEK)
  app <-- plaintext DEK + DEK encrypted under KEK ------------  KMS
  app: ciphertext = AES-GCM(DEK, data)
  app: store [ encrypted DEK | ciphertext ], then erase the plaintext DEK from memory

decrypt
  app: read [ encrypted DEK | ciphertext ]
  app --- "decrypt this DEK" (encrypted DEK) ----------------> KMS
  app <-- plaintext DEK (only if policy allows this caller) --  KMS
  app: data = AES-GCM-decrypt(DEK, ciphertext)
```

Why this is the standard design:

- **The KMS never sees bulk data.** Only 32-byte keys cross the network, so encrypting a 10 GB file costs one small KMS call
- **Access control lives in one place.** Reading the data requires both the stored ciphertext and permission to call the KMS for that KEK. A stolen copy of the storage is useless without the second
- **Blast radius is small.** Each object has its own DEK, so one leaked DEK exposes one object
- **Rotation is cheap.** Rotating the KEK only means re-wrapping DEKs, not re-encrypting data (see below)

Object stores and managed databases use exactly this pattern for server-side encryption with customer-managed keys. See [object storage](../03-data-storage/11-object-storage.md).

## KMS and HSMs

A key management service holds master keys and performs cryptographic operations with them on request, so application code never holds the KEK itself.

- **Keys do not leave**: The KMS encrypts, decrypts, and signs on your behalf. Its keys are typically backed by a hardware security module (HSM), tamper-resistant hardware designed so the key material cannot be exported
- **Access policies per key**: Which services, roles, and environments may use which key, for which operations. Production data keys should not be usable from a developer laptop
- **Audit log of every use**: Each decrypt call is recorded with the caller and time. After a breach, this log answers "what was read", which plaintext storage can never answer
- **Separation of duties**: The people who administer keys need not be the people who can read data, and the reverse

Cloud KMS services (AWS KMS, Google Cloud KMS, Azure Key Vault) cover most needs. A dedicated HSM is for strict compliance requirements or for keys you must control exclusively.

The KMS becomes a dependency on the read path. Cache plaintext DEKs in memory for a short time for hot objects, and plan for KMS rate limits and regional outages like any other dependency.

## Key rotation

Keys should change on a schedule, and immediately when compromise is suspected. The two cases are very different in cost.

**Routine rotation of the KEK** is cheap with envelope encryption and versioned keys:

```plaintext
KEK v1  -> wraps DEKs written before the rotation
KEK v2  -> wraps DEKs written after the rotation      (new writes use v2)

reads:   the encrypted DEK records which KEK version wrapped it,
         and the KMS keeps old versions available for decryption
optional background job: re-wrap old DEKs under v2 (tiny, no data re-encrypted)
```

Old key versions stay available for decryption, and only new encryptions use the new version. Nothing has to be re-encrypted for rotation to be effective going forward.

**Rotation after a compromise** is expensive. If a DEK or a KEK may have leaked, data encrypted under it must be re-encrypted with new keys, and the old key retired. This is a backfill job across the affected data. It is far smaller when keys are scoped tightly (a DEK per object, a KEK per tenant or per dataset) than when one key protects everything.

Rotation also applies to everything else with a secret in it: TLS certificates (automated and short-lived), signing keys (publish the new public key before signing with it, so verifiers accept both during the overlap), and service credentials.

## Secrets management

Database passwords, API keys for third parties, and signing keys are secrets. Leaking them is often worse than leaking data, because they open the door to everything else.

- **Never in code or plain config**: Secrets committed to a repository stay in its history forever, and they are a common source of breaches. Run secret scanning on every commit
- **A secret manager is the source of truth**: HashiCorp Vault or a cloud secret manager stores secrets encrypted, controls access per service identity, and logs every read
- **Inject at runtime**: The service authenticates with its workload identity and fetches its secrets at startup or on demand. Config holds a reference to the secret, not the value. See [service infrastructure patterns](../06-architecture-patterns/05-service-infrastructure-patterns.md)
- **Prefer short-lived dynamic credentials**: The secret manager creates a database user with a one-hour lifetime for each service instance, instead of one long-lived shared password. A leaked credential expires on its own
- **Rotate and revoke**: Long-lived secrets need a rotation process that works without downtime, which usually means supporting two valid credentials during the switch

## Tokenization

Tokenization replaces a sensitive value with a random token that has no mathematical relationship to it. The real value lives only in an isolated vault that maps tokens back to values.

```plaintext
card number 4111 1111 1111 1111  -->  token vault  -->  tok_8f3a91c2
                                       (isolated, audited)

orders DB, analytics, logs, support tools all store tok_8f3a91c2
only the payment service may call the vault to detokenize
```

The difference from encryption: a token cannot be reversed with any key, because there is no key. The only way back is the vault.

This is mainly a **compliance scope** tool. With card data, every system that stores or processes card numbers falls under PCI DSS. If only the vault and the payment service ever see real card numbers, everything else is out of scope. The same approach works for national IDs and other PII. Payment providers do this for you, which is why most systems never store a card number at all.

## Crypto-shredding

Deleting data from immutable storage is hard. Backups, event logs, and archived objects are designed to be kept, so deleting one user's records from all of them is slow or impossible.

Crypto-shredding solves this by encrypting each user's (or tenant's) data with its own key and **deleting the key** when the data must go. Every copy of the ciphertext, including backups you cannot touch, becomes unreadable at once.

- **Right to erasure**: Deleting a user's key satisfies a deletion request across logs and backups. See [deleting data from an immutable log](../06-architecture-patterns/08-event-sourcing.md#deleting-data-from-an-immutable-log)
- **Tenant offboarding**: Deleting a tenant's KEK makes all of its data unrecoverable
- **The catch**: The key itself must not live in backups that you keep. Store per-subject keys in a KMS or a key store with its own deletion and retention rules

## Common pitfalls

- **Rolling your own crypto**: Use well-reviewed libraries and high-level APIs (libsodium, Tink, or the platform's KMS SDK). Inventing a scheme, even from good primitives, is how subtle breaks happen
- **ECB mode**: It encrypts identical blocks to identical ciphertext, so patterns in the data stay visible. Use an authenticated mode such as AES-GCM
- **Nonce reuse with AES-GCM**: Encrypting two messages with the same key and nonce can reveal the plaintexts and break the integrity guarantee. Use random nonces from a secure generator, or let the library manage them, and limit how much data one key encrypts
- **Hardcoded keys**: A key in source code is a key in every copy of the repository and every build artifact
- **Keys stored next to the data**: A database column encrypted with a key stored in the same database protects nothing against a database dump. The key must sit behind a different access boundary
- **Encryption without access control**: Encryption at rest with a key that every service can use only protects against stolen disks. The protection comes from restricting who may use the key
- **Fast hashes for passwords**: SHA-256 of a password is crackable at billions of guesses per second. Passwords need a slow, salted function

## Design guidelines

- Say which threat each layer of encryption addresses: a stolen disk, a leaked backup, a compromised database account, or a malicious insider
- Encrypt in transit everywhere, including internal hops, and use mutual TLS for service identity
- Use envelope encryption with a KMS. Keep KEKs in the KMS, DEKs per object or record, and scope keys per tenant or dataset to limit blast radius
- Apply field-level encryption or tokenization only to the most sensitive fields, and accept that those fields lose normal indexing
- Keep secrets in a secret manager, inject them at runtime, and prefer short-lived credentials
- Plan rotation from the start: versioned keys for routine rotation, and a re-encryption path for compromise

## Interview talking points

- Distinguish hashing, encryption, MACs, and signatures, and pick the right one. Passwords get a slow salted hash, never encryption
- Real systems use asymmetric cryptography to agree on keys and symmetric cryptography for bulk data. TLS is the example
- "Encrypted at rest" means little until you say who still sees plaintext. Name the layer: disk, storage, or field level
- Envelope encryption is the default answer for data at scale: a DEK per object, wrapped by a KEK in the KMS, so the KMS never sees bulk data and rotation only re-wraps keys
- A KMS gives you access policies and an audit log of every decryption, which is how you answer "what was read" after an incident
- Tokenization shrinks compliance scope for card data and PII. Crypto-shredding deletes data from backups and immutable logs by deleting the key
- Secrets belong in a secret manager with short-lived credentials, never in code or config

## Reference materials

- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
