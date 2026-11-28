# secrustapp

**The pair that hides your app's API.**

secrustapp is a backend component + frontend client that together make your
application's traffic unreadable — to the browser's Network panel, to
AI-assisted analysis, and to harvest-now-decrypt-later.

- **End-to-end encrypted** — nothing readable between browser and server
- **Quantum resilient** — recorded traffic stays sealed, even tomorrow
- **Anti reverse-engineering** — no API for humans or AI to analyze
- **Opaque navigation** — every screen is an unguessable link with
  permissions that rotate and expire (Core)

![What the Network tab sees](assets/secrustapp-envelope-capture.png)

## The pair is the product

Neither side works alone — enforced cryptographically:

- The frontend client requires a **signed, origin-bound key-discovery
  document** to initialize. Point it at an ordinary API and it refuses to
  connect.
- The backend speaks **envelopes only**. A browser, curl, or AI agent
  without the client cannot formulate a valid request.

## Two tiers

| | Backend | Frontend | For |
|---|---|---|---|
| **Shield** | `secrustapp-shield` container | `@secrustapp/shield` JS | Existing apps — zero backend changes |
| **Core** | `secrustapp` server crate | `@secrustapp/client` JS | New apps — typed operations, capability handles |

Quickstart (Shield — packages landing on npm & Docker):

```yaml
services:
  shield:
    image: ghcr.io/of-a-tech/secrustapp-shield:latest
    environment:
      UPSTREAM: http://myapp:8080
      ORIGIN: https://app.example.com
```

```js
import { shield } from "@secrustapp/shield";
shield();   // every API call is now an encrypted envelope
```

## Live demo

A full project-management app runs on secrustapp end to end:
**https://secrustapp.codeshield.my** — open DevTools and watch the Network
tab see nothing.

## Status

- ✅ Live demo, protocol v2 (hybrid, signed key discovery)
- ✅ `@secrustapp/client` / `@secrustapp/shield` — on npm
- ✅ `ghcr.io/of-a-tech/secrustapp-shield` — Shield image (pull & run)

**Request early access:** open a [discussion](../../discussions) — the
protocol spec is in [`docs/PROTOCOL.md`](docs/PROTOCOL.md).

## Security posture

Protection against casual inspection — a determined user who owns their
browser can always access their own plaintext. That's by design; see
[`docs/PROTOCOL.md`](docs/PROTOCOL.md#limits). The library ships compiled
(WASM client, container server); the protocol and design are public, the
implementation is licensed — see [LICENSE](LICENSE).
