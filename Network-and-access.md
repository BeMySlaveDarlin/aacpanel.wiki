# Network and access

## Four ways in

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
