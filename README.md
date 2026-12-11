<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo.svg">
    <img src="assets/logo-readme.png" alt="secrustapp — encrypted API communication layer" width="440">
  </picture>
</div>

<div align="center">
  <img src="assets/hero-banner.png" alt="secrustapp hero banner — YOUR API. INVISIBLE BY DESIGN." width="100%">
</div>

<p align="center">
  <strong>The pair that hides your app's API.</strong><br>
  A frontend client and a Shield container that together make your application's
  traffic unreadable — to the browser's Network tab, to AI-assisted analysis,
  and to harvest-now-decrypt-later.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@secrustapp/client"><img src="https://img.shields.io/npm/v/@secrustapp/client?label=%40secrustapp%2Fclient" alt="npm @secrustapp/client version"></a>
  <a href="https://www.npmjs.com/package/@secrustapp/shield"><img src="https://img.shields.io/npm/v/@secrustapp/shield?label=%40secrustapp%2Fshield" alt="npm @secrustapp/shield version"></a>
  <a href="https://github.com/orgs/of-a-tech/packages/container/package/secrustapp-shield"><img src="https://img.shields.io/badge/ghcr.io-of--a--tech%2Fsecrustapp--shield-blue" alt="GHCR container image"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-proprietary-lightgrey" alt="Proprietary license"></a>
  <a href="docs/PROTOCOL.md"><img src="https://img.shields.io/badge/protocol-published-22d3ee" alt="Protocol design notes"></a>
</p>

---

## The problem

Every request your web application makes is visible in the browser. Routes,
record identifiers, field names, payloads, tokens — readable in DevTools by
anyone, and ingestible by AI tooling at machine speed. HTTPS encrypts the
transport pipe; the **application protocol inside it has always been plaintext
by design**. Once a user (or an agent operating their browser) can see your
API, they can copy it, script it, and train on it.

## Before / after

![Before and after: typical readable API traffic versus secrustapp opaque envelopes](assets/before-after.png)

*Left: representative plaintext traffic (illustration). Right: captured from the
live demo — envelope bytes vary per request; only envelope metadata is observable.
DevTools still shows that requests happen — sizes and timing remain visible.*

## How secrustapp works

1. **Wrap the frontend.** One import seals every same-origin `fetch()` into a
   binary envelope — your app keeps calling its normal REST API.
2. **Put the Shield in front.** A container terminates envelopes and replays
   the inner HTTP request to your application over localhost. Your backend
   code, sessions and authorization do not change.
3. **Verify by design.** The client initializes only from a **signed,
   origin-bound key-discovery document**; the Shield speaks envelopes only on
   its application endpoint. Neither side works alone — misconfiguration
   fails closed.

## Architecture

![Architecture: browser client, encrypted transport, Shield container, unchanged application](assets/architecture.png)

## Key features

![Feature overview: envelopes, post-quantum resilience, replay protection, expiry, rate limiting, structure protection](assets/features.png)

- **Encrypted envelopes** — routes, operation names, record IDs, fields and
  payloads leave the browser only as ciphertext. One endpoint, one content type.
- **Post-quantum resilience (v2)** — hybrid `X25519 + ML-KEM-1024` (FIPS 203)
  key establishment via HKDF-SHA-384 with AES-256-GCM. Security holds if
  *either* primitive holds; recorded traffic stays sealed against
  harvest-now-decrypt-later. Discovery documents are signed with ML-DSA-87
  (FIPS 204) and bound to the origin.
- **Replay protection** — per-session request tracking; responses bound to
  their request by `request_id` (concurrent, out-of-order exchanges safe).
- **Request expiry** — envelopes older than five minutes are refused.
- **Per-session rate limiting** — a sliding-window cap bounds automation
  velocity; scrapers and agents throttle themselves.
- **API structure protection** — no operation names, resource hierarchy or
  schemas on the wire; humans and AI tools find no API contract to analyze.

## Installation

**Frontend (npm):**

```bash
npm install @secrustapp/shield   # wrap an existing app
npm install @secrustapp/client   # typed envelope client
```

**Backend (GHCR container):**

```bash
docker pull ghcr.io/of-a-tech/secrustapp-shield:latest
```

## Quick start

Wrap an existing app — the backend needs no code changes:

```js
import { shield } from "@secrustapp/shield";
await shield();   // every same-origin fetch() is now envelope-encrypted
```

```yaml
services:
  shield:
    image: ghcr.io/of-a-tech/secrustapp-shield:latest
    environment:
      SHIELD_UPSTREAM: http://myapp:8080    # your app, unchanged
      SHIELD_ORIGIN: https://app.example.com
    ports: ["443:8443"]
```

Direct client usage:

```js
import init, { SecrustClient } from "@secrustapp/client";

await init();  // load the WASM module (required before first use)

const client = await SecrustClient.connect(location.origin);
const response = await client.call(location.origin, "stats", "dashboard", payload);
// throws "SESSION_EXPIRED" on 401/403 — re-authenticate, then connect() again
```

## Configuration (Shield)

| Variable | Default | Purpose |
|---|---|---|
| `SHIELD_UPSTREAM` | `http://127.0.0.1:8080` | Your application — receives plain HTTP from the Shield |
| `SHIELD_ORIGIN` | `http://127.0.0.1:8443` | Public origin, bound into the signed discovery document |
| `SHIELD_BIND` | `0.0.0.0:8443` | Listen address |
| `SHIELD_MAX_BODY` | `8388608` | Max request/response body in bytes (enforced both directions) |
| `SHIELD_RATE_PER_MINUTE` | `240` | Per-session sliding-window operation limit (`0` disables) |
| `SHIELD_LICENSE_KEY` | — | License certificate for production use (see below) |
| `SHIELD_STATE_DIR` | `./.shield-state` | Where the instance identity and license state persist — mount a volume |
| `SHIELD_LICENSE_SERVER` | `https://secrustapp.codeshield.my` | Activation endpoint (advanced / self-hosted platforms) |
| `SHIELD_ASSET_PREFIXES` | *(empty = off)* | Comma-separated protected asset prefixes, e.g. `/pano/,/media/` |
| `SHIELD_ASSET_TTL_SECONDS` | `7200` | Opaque asset handle lifetime |
| `SHIELD_ASSET_SESSION_BOUND` | `true` | Bind asset handles to the browser session |
| `SHIELD_ASSET_BLOCK_DIRECT` | `true` when prefixes set | Refuse direct GETs to the protected prefixes |

## Opaque Asset Gateway

Hides asset URLs the same way envelopes hide the API. The envelope carries
only a path→handle exchange; the bytes then stream at full speed over plain
HTTP from an opaque, expiring URL:

```js
const url = await client.assetUrl("/pano/induk/scene-42");   // → "/m/9f3a8c…"
// use `${url}/f.jpg` in <img>, fetch, video — Network tab shows only /m/…
```

- Handles are stateless and **encrypted** (AES-256-GCM, keys HKDF-derived
  from the server's session key): decoding one yields ciphertext, not the
  real path. They expire after `SHIELD_ASSET_TTL_SECONDS` and are bound to
  the browser session by default — copied links die with the session or the
  TTL.
- The gateway configuration is part of the **signed** discovery document —
  it cannot be stripped or altered by a network attacker.
- `assetUrl()` is a graceful no-op when the server doesn't advertise the
  gateway: apps can adopt it unconditionally.
- With prefixes configured, direct GETs to the real prefixes are refused
  (`SHIELD_ASSET_BLOCK_DIRECT`), so real paths obtained out-of-band stop
  working. Apps must deliver protected paths only via the encrypted API.

| Stops | Does not stop |
|---|---|
| Path/scene enumeration and structure discovery (handles are encrypted) | A session's own user saving rendered assets |
| Stable deep-links, hotlinking (TTL + session binding) | Real paths hardcoded in public app code |
| Asset URL surface readable in DevTools/view-source | Traffic analysis (sizes/timing still visible) |

## Licensing & telemetry

Transparent by design — here is exactly what the Shield does:

- **Localhost / private origins are free, forever.** Full protection, no
  activation, no network contact of any kind.
- **A public origin without a key runs a 30-day trial.** The Shield registers
  once with the activation service (instance id, origin, version — signed by
  a per-instance key it generates on first boot) and retries at most once a
  day while unlicensed.
- **Production use needs a license key** (`SHIELD_LICENSE_KEY`), issued per
  registered domain. The key is a signed certificate the Shield validates
  **offline** — unlimited instances, no per-request calls. It renews
  silently near expiry; that renewal is the only recurring contact.
- **If a trial or license lapses**, the Shield does not break your app: it
  falls back to plaintext passthrough (your app keeps working, unprotected)
  and retries activation once a day. The fallback is part of the *signed*
  discovery document, so it cannot be forced by anyone on the network.
- Verify any deployment yourself: **[secrustapp.codeshield.my/check](https://secrustapp.codeshield.my/check)**
  cryptographically checks a domain's signed discovery document and license
  status.

## Security and cryptographic design

The protocol is versioned and negotiated from key discovery:

- **v1** — X25519 ephemeral key exchange with ChaCha20-Poly1305 envelopes.
- **v2 (default)** — **hybrid** envelopes: classical X25519 **plus**
  ML-KEM-1024 (FIPS 203), mixed through HKDF-SHA-384; payloads are AES-256-GCM.
  The construction is secure if *either* primitive remains unbroken — the
  defence against harvest-now-decrypt-later. (X25519 alone is **not**
  post-quantum secure; the v2 claim rests on the hybrid.)

Key-discovery documents carry the server's key material, an expiry, and an
ML-DSA-87 signature over all of it. Clients verify before first use;
substituted keys fail closed.

**What this protects against:** casual inspection of your API — the Network
tab, AI agents reading traffic, passive recording with later decryption.

**What it does not protect against** (stated plainly, because security claims
should be precise):

- A determined **owner of the browser** can always access their own plaintext.
  This is protection against inspection, not against the machine's owner.
- **Server compromise** exposes plaintext, as with any server-terminating design.
- **Traffic analysis** — envelope sizes, timing and the fact of communication
  remain visible. Metadata is not hidden.
- Reverse engineering of the shipped binaries is prohibited by license and
  raised in cost (compiled WASM, stripped builds), but cannot be made impossible
  for software that executes on someone else's machine.

Full design notes: [`docs/PROTOCOL.md`](docs/PROTOCOL.md).

## Binary hardening

Distributed artifacts (Shield container and client WASM) ship compiled and
hardened against casual inspection: release symbol tables stripped, protocol
context strings encrypted at compile time, WASM name/debug/producer sections
stripped and optimized, JS glue minified. Obfuscation raises the cost of
static analysis — it is not a claim that a client-side binary can never be
reverse-engineered by a determined attacker.

## Supported technologies

- **Client:** any framework or vanilla JS (ES modules). Crypto ships as
  compiled WebAssembly — one audited implementation, no JS reimplementation.
- **Backend (Shield):** OCI container (multi-arch build from Rust source);
  pairs with **any application stack** — Node, Python, Go, PHP, Ruby, .NET —
  because the app behind it speaks plain HTTP.
- **Payload serialization:** CBOR (RFC 8949) inside envelopes; the Shield's
  `proxy:http` operation carries your existing JSON or any bytes unchanged.

## Documentation

| Resource | Link |
|---|---|
| Live demo | https://secrustapp.codeshield.my |
| Library overview & showcase | https://secrustapp.codeshield.my/library |
| Protocol design notes | [docs/PROTOCOL.md](docs/PROTOCOL.md) |
| This repository (issues, early access) | [discussions](../../discussions) |

## Live demo

A full project-management application runs on secrustapp end to end:
**https://secrustapp.codeshield.my** — log in with the demo account shown on
the page, open DevTools, and watch the Network tab see nothing but envelopes.

## Packages

| Artifact | Reference |
|---|---|
| Fetch wrapper (wrap existing apps) | [`@secrustapp/shield`](https://www.npmjs.com/package/@secrustapp/shield) |
| Typed envelope client | [`@secrustapp/client`](https://www.npmjs.com/package/@secrustapp/client) |
| Shield container | [`ghcr.io/of-a-tech/secrustapp-shield`](https://github.com/orgs/of-a-tech/packages/container/package/secrustapp-shield) |

## Licensing and commercial usage

secrustapp is distributed **compiled** (WASM client, container image) under a
**proprietary license** — see [LICENSE](LICENSE). The protocol and design
documentation are public; the implementation does not ship as source.
Evaluation and integration planning are welcome; **production use requires a
commercial license**.

## Contact and early access

- **Early access & questions:** open a [discussion](../../discussions) in this
  repository.
- **Security issues:** please report privately via a discussion marked
  *security* — do not open public issues for vulnerabilities.
