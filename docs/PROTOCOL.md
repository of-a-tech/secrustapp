# secrustapp Protocol — Design Notes

Public design documentation for the secrustapp envelope protocol. The
implementation is distributed compiled and licensed (see LICENSE); the
design is published here so customers and researchers can evaluate it
independently.

## 1. Model

One application channel: `POST /protected` carries a binary
`RequestEnvelope`; the response is a binary `ResponseEnvelope`.
Application data exists only inside envelope ciphertexts — no readable
routes, operations, record identifiers, field names, or payloads on the wire.

Every envelope is:

- **session-bound** — tied to the client's authenticated session context
- **expiring** — requests older than five minutes are rejected
- **replay-protected** — per-session seen-request tracking
- **request-bound** — each response is encrypted such that only the client
  that sent the request can decrypt it (per-request context tracking
  tolerates concurrent, out-of-order exchanges)

## 2. Key establishment (versioned, negotiated)

Key discovery returns a **signed, origin-bound document**: the server's
public key material, an expiry, and a signature over all of it. Clients
verify the signature before first use; substitution of keys therefore
fails closed.

Two protocol versions are negotiated from discovery:

- **v1** — elliptic-curve Diffie–Hellman envelopes with an
  authenticated-encryption payload.
- **v2 (default)** — *hybrid* envelopes: classical ephemeral key exchange
  **plus** a NIST-standardized post-quantum KEM (FIPS 203 family), mixed
  through HKDF-SHA-384, with AES-256-GCM payloads. Security holds if
  *either* primitive holds — the construction recommended for the
  harvest-now-decrypt-later threat, where recorded traffic must remain
  sealed even if large quantum computers later break the classical half.

Discovery signatures use a NIST-standardized post-quantum signature scheme
(FIPS 204 family), binding the published keys to the deployment's origin.

## 3. Opaque navigation & capabilities (Core)

Resources are never addressed by identifier in URLs. Instead the backend
issues **handles**: unguessable, user-scoped tokens that resolve — with an
ownership and expiry check on every call — to a **capability** (`view` or
`edit`).

- Handles **rotate** on every response; they expire (short-lived for lists).
- Mutations must present an `edit`-capability handle for the exact
  resource; a `view` handle sent to a mutation is rejected.
- The frontend renders from the capability (read-only UI vs. manage UI);
  the server re-authorizes regardless of what the UI showed.

## 4. Operational protections

- Per-session operation rate limiting (sliding window) with a documented
  development bypass.
- HttpOnly, SameSite session cookies; absolute + idle timeouts.
- Server-generated storage keys for uploaded files; filenames and bytes
  travel inside envelopes.

## 5. Limits

This protects against **casual inspection and passive recording** — the
Network tab, AI agents reading traffic, harvest-now-decrypt-later. It does
**not** protect against:

- a determined owner of the browser (they can access their own plaintext);
- server compromise;
- traffic analysis (sizes and timings remain visible).

These limits are contractual for the product: we do not claim more than
this, and we believe products that do are misrepresenting what is possible
for software running on someone else's machine.
