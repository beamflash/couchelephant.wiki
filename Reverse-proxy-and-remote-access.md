# Reverse proxy and remote access

By default, CouchElephant answers only on your home network. When you want to
watch live TV, manage recordings, or use the iPhone, iPad, and Apple TV apps
away from home, pick one of the setups below.

## Before you expose CouchElephant to the internet

If anyone outside your home network can reach CouchElephant through a port
forward or a reverse proxy, lock it down first:

1. Open **Settings, Devices and remote access, Remote access**.
2. Set **Sign-in** to **On, with accounts on this server** (or **Cloudflare Access**)
   and create an administrator account with a strong password.
3. Turn on **Allow access from outside your home network**. With this on, outside visitors can reach
   only the sign-in page, already paired apps, and video links that carry their
   own stream pass. Settings, setup, backups, and device pairing stay home only
   (except pairing over HTTPS to a domain that holds a real certificate under **Your own domain**).
4. Pair your iPhone, iPad, and Apple TV apps on your home network first.
5. Add your reverse proxy or tunnel address to **Trusted proxies** under
   **Settings, Devices and remote access, Remote access** (turn on **Show advanced settings** to see it) (for example `127.0.0.1` if the proxy
   runs on the same computer).

Without **Trusted proxies** set, CouchElephant either treats every request from
`127.0.0.1` as home (if the proxy sends no forwarding headers) or blocks
forwarding headers from an untrusted peer and warns you in the self-check.

## Tailscale or WireGuard VPN (easiest)

A VPN is the simplest and safest way to reach CouchElephant away from home. You
do not need to open router ports, manage TLS certificates, or run a reverse
proxy.

1. Install Tailscale or WireGuard on your home server (or router) and on your
   phone or laptop.
2. Connect to your VPN and open `http://your-computer:8710` (or your server's
   private VPN address on port `8710`).
3. Leave **Allow access from outside your home network** off. Traffic over a home VPN arrives from a
   private address and looks like your home network.

If you use the Apple TV or iPhone app over a VPN, type the server's VPN
address in the app if Bonjour discovery does not cross the VPN tunnel.

## How proxy headers work

When CouchElephant sits behind a reverse proxy, it reads these headers:

- `Host`: used to build client links and check same-origin form posts. Always
  preserve the original `Host` header.
- `X-Forwarded-For` (plus `Forwarded` and `X-Real-IP` checks): read only from
  peers listed in **Trusted proxies**. CouchElephant takes the right-most
  address in `X-Forwarded-For` that is not a trusted proxy to decide whether the
  visitor is at home or outside.
- `X-Forwarded-Proto`, `CF-Visitor`, and `Forwarded`: when a reverse proxy ends
  TLS and talks plain HTTP to port `8710`, CouchElephant uses `X-Forwarded-Proto:
  https`, `CF-Visitor` (`{"scheme":"https"}`), or `Forwarded` (`proto=https`) to
  write `https://` links for artwork, streams, and the apps.

Trusted proxy entries accept single IP addresses or CIDR blocks no wider than
`/8` for IPv4 or `/32` for IPv6.

## Caddy

Caddy handles automatic HTTPS certificates and passes `Host`,
`X-Forwarded-For`, and `X-Forwarded-Proto` by default. Add `flush_interval -1`
so live HLS video segments stream without buffering:

```caddyfile
tv.example.com {
    reverse_proxy 127.0.0.1:8710 {
        flush_interval -1
    }
}
```

If Caddy runs in a Docker container on the same host, replace `127.0.0.1:8710`
with your host LAN IP or container name, and add Caddy's IP address to
**Trusted proxies** in **Settings, Devices and remote access, Remote access** (with **Show advanced settings** on).

## Nginx

Stock Nginx `proxy_pass` drops `X-Forwarded-For` and `X-Forwarded-Proto` and
buffers upstream responses by default. Include those headers and turn off
buffering so live TV and long streams do not stall:

```nginx
location / {
    proxy_pass http://127.0.0.1:8710;
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_buffering off;
    proxy_request_buffering off;
    proxy_read_timeout 3600s;
}
```

Add `127.0.0.1` (or your Nginx host IP) to **Trusted proxies** in **Settings,
Devices and remote access, Remote access** (with **Show advanced settings** on), and verify that **Allow access from outside your home network** reports no
proxy warnings.

## Cloudflare Tunnel

Cloudflare Tunnel (`cloudflared`) exposes CouchElephant without opening ports on
your router:

1. Point your tunnel's public hostname (for example `tv.example.com`) at
   `http://127.0.0.1:8710` (or `http://192.168.1.20:8710` if `cloudflared` runs
   in its own container or on another host).
2. Add the `cloudflared` host or container IP (such as `127.0.0.1`) to
   **Trusted proxies** in **Settings, Devices and remote access, Remote access** (with **Show advanced settings** on). CouchElephant
   reads `CF-Visitor` and `X-Forwarded-Proto` so stream and artwork URLs stay
   `https://`.
3. Turn on **Allow access from outside your home network** and require sign-in.

### Optional: Cloudflare Access sign-in

If you put a Cloudflare Access policy in front of your hostname, CouchElephant
can trust Cloudflare's login directly:

1. Under **Settings, Devices and remote access, Remote access**, set **Sign-in** to **Cloudflare
   Access**.
2. Enter your **Cloudflare team domain** (for example
   `yourteam.cloudflareaccess.com`) and your Access application's **Cloudflare
   application AUD** tag.
3. Save. CouchElephant fetches your team's signing keys first and verifies the
   signed `Cf-Access-Jwt-Assertion` token (`CF_Authorization` cookie) on every
   request. A plain email header without a valid signed token is never trusted.

### Streaming notes for Cloudflare

- Do not enable Cloudflare caching for `/hls/` or `/hlsk/` paths. Live TV and
  recordings stream continuously over HTTP/HLS.
- If you stream high-bitrate TV heavily away from home, keep in mind Cloudflare's
  tunnel terms and buffering behavior. For remote Apple TV or heavy mobile
  watching, a Tailscale/WireGuard VPN or a direct reverse proxy like Caddy or
  Nginx avoids sending video through a third-party tunnel.

## Built-in HTTPS without a reverse proxy

You do not need a separate proxy to use HTTPS. With **Allow access from outside your home network** on,
CouchElephant speaks both HTTP and HTTPS on port `8710` and can request its own
Let's Encrypt certificate (TLS-ALPN-01) when router port `443` forwards to port
`8710`. See [[Watching away from home|The-apps#watching-away-from-home]].
