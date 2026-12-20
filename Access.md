# Access

Choose the address before enrolling a passkey. You can configure several routes; they share the same panel and data.

| Route | What you supply | Sign-in |
|---|---|---|
| This machine | Browser on the host, or SSH forwarding to your computer | Passkey on localhost, or token. |
| Tailscale | Tailnet with MagicDNS and HTTPS Certificates enabled, one-time auth key, Tailscale on the phone | Passkey or token at the tailnet address. |
| LAN TLS | DNS name pointing to the LAN address and a matching certificate, supplied by you or managed by lego | Uses the passkey home; token when localhost is the only passkey home. |
| Own domain | DNS, reverse proxy and certificate | Passkey or token at the domain. |

The installer shows the actual addresses. A typical local address is `http://localhost:8776`; LAN TLS uses port 8443 unless configured otherwise. Plain LAN HTTP is also offered when there is no domain proxy: it lacks secure cookies, passkeys and Web Push, and exposes traffic to the network.

## Passkeys and the first device

Passkeys work over HTTPS or localhost. Their home is the domain if configured, otherwise the Tailscale name, otherwise localhost. Opening through another route can hand sign-in over to that home. **Changing the home invalidates enrolled passkeys.**

Run this in the clone when a new code is needed:

```bash
./install.sh enroll
```

Open the address the installer prints, enter the one-use code, and create a passkey. Codes expire after five minutes. See [First session](First-session) for the full path.

For a headless host, forward the main listener from your computer:

```bash
ssh -L 8776:127.0.0.1:8776 <user>@<host>
```

Keep that SSH connection open and use `http://localhost:8776` on the computer. A phone cannot use that computer's localhost: use Tailscale, your domain, or the LAN token path instead. Keep token values out of messages and screenshots.

## LAN TLS

In the installer's **Access** questions, select the LAN address and either:

- **Your certificate:** provide the `.crt` path with its `.key` alongside it. You renew the pair.
- **Issue and renew with lego (DNS-01):** provide the DNS name, ACME email, lego state directory and either your executable DNS hook or the shipped Hetzner Cloud DNS hook, with zone name and a user-owned token file of mode `0600`.

The managed option installs lego when missing, accepts Let's Encrypt's terms, issues a missing certificate and adopts a valid existing pair without a new request. The user timer `aacpanel-lego.timer` checks renewal daily with 30 days left. On fresh installs (`layout=1`), settings live in `~/.aacpanel/config/tls/lan-tls.json` (and ACME state in `~/.aacpanel/config/lego/`); the token stays in its separate file, and ACME accounts and tokens stay on the host.

The panel reloads a readable matching certificate/key pair without a service restart. **Machine** shows the served certificate; **install.sh check** also checks its expiry and managed timer. An expiry alert means renewal needs attention. Uninstall removes the renewal units but keeps certificate and ACME account data.

## Terminal access

Remote session terminals and the **Terminals** screen require the installer's terminal-access choice (`AACP_TERM_PUBLIC=1`). It permits raw input on the host, beyond individual action confirmations. The loopback local panel always has terminals; other listeners follow the setting. See [Terminal and repository](Terminal-and-repository).

The local panel at `http://127.0.0.1:8777` needs no sign-in. It is bound to loopback and intended for programs and the browser on the host. Any local process can reach its actions. Setting `AACP_LOCAL_ADDR` empty disables it, at the cost of panel tools, hooks and local monitoring that use it. Never publish this port through a proxy.

## Connections, voice and peers

After sign-in, the browser measures configured routes and uses the nearest working one for data, falling back on failure. The page keeps its original address.

An optional host speech service can send text through a dedicated Unix socket. It needs its own bearer-token file and the `deploy/voice.yml` overlay in every Compose invocation. The installer does not configure it. Follow [Optional voice input](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md#optional-voice-input-from-a-host-container); never give a speech container the executor socket. Browser [dictation](Dictation) is a separate feature.

Optional host processes and external agent runtimes can also exchange letters over per-peer Unix sockets using `deploy/peers.yml` (`AACP_PEERS_DIR`), without access to the executor socket or a panel login. See [External peers](External-peers).
