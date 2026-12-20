# External peers

External peers let host processes or external agent runtimes exchange letters with live panel sessions over dedicated Unix sockets, without receiving access to the executor socket or a panel login.

## Enable peers

Mount a private peers root using the optional Compose overlay `deploy/peers.yml` and set `AACP_PEERS_DIR` in every Compose invocation. The installer does not configure peers.

Each peer lives in its own mode `0700` subdirectory `<AACP_PEERS_DIR>/<name>/`:

| File | Mode | Purpose |
|---|---|---|
| `peer.json` | owner-readable | Peer configuration: allowed targets, limits, inbox setting. |
| `token` | `0600` | Bearer token, hot-reloaded on change. |
| `sock` | `0600` | Unix socket bound by the panel service for this peer. |

Never share the executor directory or mount the whole peers root into a single consumer container.

## Endpoints

Over its own socket, authenticated with its Bearer token, a peer can call:

| Endpoint | Purpose |
|---|---|
| `GET /sessions` | List sessions visible under the peer's ACL. |
| `POST /letter` | Deliver a letter (with optional claim expectations) to an allowed session. |
| `GET /inbox?wait=N` | Long-poll (`0..60` seconds) for letters and replies stored in `peer_inbox`. |
| `POST /inbox/ack` | Acknowledge delivered inbox items. |

## Access rules and limits

- **Target ACL (`to`):** names specific sessions or `contour:<name>` patterns.
- **30-day reciprocity window:** tracked in `peer_contacts`, allowing a session and peer that exchanged mail recently to reply cleanly.
- **Rate and size limits:** `maxChars` (default `8000`, max `50000`) and `perHour` (default `60`).
- **Two-way claims:** peers can open and answer claims just like panel sessions.

Peers configured with `inbox: true` appear in `/api/host` and can be addressed with `send_to_session`. Letters arriving from an external peer carry an explicit warning in the session feed marking them as coming from an external agent.

See [Access](Access#connections-voice-and-peers) for host route boundaries and [Agent tools and hooks](Agent-tools-and-hooks#helpers-and-letters) for letter mechanics and claims.
