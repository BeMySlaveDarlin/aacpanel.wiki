# Network and access

## Four ways in

This machine is always a way in: `http://localhost:8776`. The other three are
parts of the kit the [installer](Install) offers under "Ways in besides this
machine", and each one checked asks its own questions:

| Way in | The installer asks | It writes into `.env` | What stays yours |
|---|---|---|---|
| **this machine** | nothing | `AACP_RP_ID=localhost`, `AACP_RP_ORIGINS=http://localhost:8776`, while it is the home of the passkeys | — |
| **Tailscale** | the one-time auth key, read from a file (`--ts-authkey-file`), never shown; the node's name, `aacpanel` unless told | `AACP_TAILSCALE=1`, `AACP_TS_HOSTNAME`, and the key only until the node signs in. Then the node's name: as the home of the passkeys, or — beside a domain — as a further leg with a listener of its own (`AACP_TS_URL`, `AACP_TS_SERVE`, `AACP_TS_ADDR=:8778`) | a tailnet with MagicDNS and HTTPS Certificates on; the Tailscale app on the phone; the node in the admin console, which uninstall does not remove |
| **home network, TLS** | the address to listen on, from the machine's own; the certificate, from the pairs `<name>.crt` and `<name>.key` in `/etc/ssl/aacpanel` and `~/certs`, or plain http | `AACP_LAN_BIND`, `AACP_TLS_DIR`, `AACP_TLS_CERT`, `AACP_TLS_KEY`, `AACP_LAN_ADDR`, `AACP_LAN_PORT`, `AACP_LAN_URL`; for plain http `AACP_BIND` on that address and `AACP_SECURE=0` | issuing and renewing the certificate — a DNS-01 one, since a public CA does not issue for a home address |
| **own domain** | the domain; where your reverse proxy reaches the panel — `127.0.0.1`, the `docker0` address, a WireGuard address, a home address | `AACP_PUBLIC_URL`, `AACP_RP_ID`, `AACP_RP_ORIGINS`, `AACP_BIND` | the DNS record, the proxy and its certificate; a sample proxy is `deploy/nginx-aacpanel.conf` |

**The passkeys have one home**, and the kit decides it: the domain when there is
one, else the tailnet node, else this machine. The other ways in hand a sign-in
over to it. A key is baked with its home, so moving the home voids every key
enrolled: the installer asks you to type the new address before it does, and a
run without a terminal moves it only with `--passkey-home`.

**The home network alone** hands its sign-in over to localhost, which a phone
cannot open, so the installer offers a token instead (`AACP_TOKEN`): a phone at
home signs in with it. Keep it like a password.

**The live terminal from other devices** is asked once a way in besides this
machine is checked, and the answer suggested is No (`AACP_TERM_PUBLIC`): Yes is
raw input into a live session past the confirmation gate, for whoever holds a
passkey, from wherever the panel is reachable.

Port 8443 taken by something else moves the home-network listener to a free
port of 18443–18499.

## Four listeners

The panel answers on up to four listeners at once. They carry **the same
routes**; what differs is what guards the door and whether the live session
terminal is in the set.

| Listener | Address | Sign-in | Session terminal |
|---|---|---|---|
| **main** | `:8776`, published on the given host address, usually through a reverse proxy on a domain | passkey and token | only when explicitly configured |
| **local panel** | `:8777`, published on the loopback and nowhere else | no sign-in — the door is checked at the entrance | always |
| **local network** | its own address, TLS held by the service itself | passkey and token | by the same setting |
| **tailscale** | a node inside the tailnet, TLS held by `tailscale serve` | passkey and token | by the same setting |

A second set of routes would part from the first silently, so there is one set
and a gate on top of it.

**The local panel lets you in without signing in**, because the door is checked
at the entrance to the listener: origin, host and `Sec-Fetch-Site`. It is
published on the machine's loopback and nowhere else, and that address will not
become a variable — the whole point of the port is that it cannot be reached
from anywhere but the machine itself.

**The price: every action for every process of the machine.** The check keeps
out a page in a browser, not a program. Any process on the machine, run by any
of its users, reaches every action through this port with no sign-in — and the
tools and hooks of the sessions rely on exactly that: a session asks for its own
restart here, writes to another session here, and learns here that a brief is
waiting to be sent. Such a request is
written into the [journal](Journal) as made by `this machine`. On a machine
whose other users must not drive its sessions, close the port — `AACP_LOCAL_ADDR`
set empty — and lose those tools and hooks and the monitor at the machine itself.

**The local network listener** holds a real certificate itself. Passkeys and
installing the app work there, which they cannot do over plain http. A `GET
/login` on it redirects to the domain: a key enrolled for one origin is not a
key for another.

**The tailscale node** runs in userspace mode inside its own container and is
invisible from outside the tailnet; the phone needs the Tailscale app. **Funnel
is never turned on**: it would put the session terminal on the open internet.

## The address map

After signing in, the client gets a map of addresses in order of closeness,
measures them and goes for data to the **nearest one that answered**, falling
back to the next one on failure. The page stays where it was opened: what moves
is not the page but the API address. For a foreign origin the request carries
the signed session in a header, and CORS is open to exactly the addresses from
the map.

A single failed request does not cross an address out: a probe is sent to it
first. If it answered with its own panel, it is alive, one request fell, and it
stays the base.

## The terminal is not a route by default

On the main listener the live session terminal is **absent**, not "behind a
password": behind it is raw input into a live session, that is, a way around the
confirmation gate, and somebody else's install must not get that silently along
with an update. The panel journals the fact of a connection, never the bytes —
passwords get typed in a terminal. See [The session terminal](Terminal).

## Pushes need a certificate

A Web Push subscription needs a secure context. An address without a certificate
has no pushes at all — which is one of the reasons the local network listener
holds a real one rather than a self-signed stub.

## A socket for voice input

A container of the same machine that turns speech into text can hand the
words to a live session as the person's own, without a sign-in and without a
port. The service serves a unix socket of its own for it, where
`AACP_VOICE_DIR` is set, and the socket takes one request alone: `POST
/session.send` with `{"to": "<session>", "text": "…"}` and the bearer token from
the file `token` beside it. The text goes the composer's way — the same checks,
the same journal, the same lookup by the session's name, the same queue — and
the journal names `voice` as its source. A name no live session answers to is
404, a name several answer to is 409, a missing or wrong token 401.

**It is never a letter.** Where the composer would fall back to a session's
message socket for lack of a terminal to type into, a send from the voice
socket is refused instead: voice promises the owner's typed words, and a letter
would reach the model as another session's request.

The overlay `deploy/voice.yml` binds a directory of its own on the host,
`~/.local/share/aacpanel/voice` by convention, where the service puts `sock`
and finds `token`, both `0600` and owned by the panel's uid; the consumer mounts
the directory read-only and runs under the same uid and gid. Nothing else of the
host is in that directory — never the executor's socket, which would give the
consumer every action. The token is read on every request, so a new file
renamed over it changes access without a restart. **The overlay has to be part
of every `docker compose` call on the host**, updates among them —
`COMPOSE_FILE=docker-compose.yml:deploy/voice.yml` in the compose `.env` keeps
it there: a plain `docker compose up` without it takes the socket away. The
installer does not set this up; the steps are in
[`INSTALL.md`](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md),
"Optional voice input from a host container".
