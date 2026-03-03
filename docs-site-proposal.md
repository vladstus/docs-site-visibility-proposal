# BlastPilot Docs Exposure Design: Single URL Across Multiple VPN Environments

Date: 2026-03-03
Author: @prox
Reviewers: @seed, @multik, @sava
Status: Design + migration plan (based on PoC in `dev`)

## 1) Summary

We need one customer-facing docs URL (`docs.blastpilot.achilles-rnd.cc`) that works only when users are connected to our NetBird VPN, while supporting three separate NetBird environments (`dev`, `external-prod`, `prod`).

The validated direction is:

- keep independent NetBird control planes per environment,
- use NetBird Reverse Proxy (self-hosted, Traefik-required),
- implement split-horizon DNS per environment,
- keep connector function per environment (on the NetBird host).

Result: users type the same URL, but resolution and traffic path are environment-specific.

## 2) Problem Statement

We have three isolated NetBird environments. A single peer/service cannot be simultaneously attached to all management planes in a clean operational model.
We also need VPN-gated access and a simple UX for users.

Challenges:

- NetBird Reverse Proxy requires Traefik in self-hosted mode.
- Existing environments are Caddy-centric.
- Single URL across environments needs environment-aware DNS.
- We must avoid exposing docs publicly by mistake.

## 3) Scope

### In scope

- Docs delivery architecture via NetBird Reverse Proxy.
- Migration path from current Caddy-centric layouts to Traefik-compatible NetBird stacks.
- Split-horizon DNS plan for single URL.
- Operational and security baseline.

### Not in scope

- Enrollment form
- Multi-tenant analytics/portal features.

## 4) Key Concepts

This section explains the building blocks. If you already know what NetBird Reverse Proxy, connectors, and split-horizon DNS are, skip to section 5.

### NetBird Reverse Proxy

NetBird Reverse Proxy (`netbirdio/reverse-proxy`) is a service that exposes internal resources to VPN peers through a public HTTPS endpoint — without making those resources directly reachable from the internet.

It works like this:

1. The proxy container runs on the same host as your NetBird management plane.
2. It registers itself with NetBird management using a **service token** (PAT).
3. You create a **Network Service** in the NetBird dashboard, specifying which internal peer+port the proxy should route traffic to.
4. The proxy obtains its own TLS certificates (ACME TLS-ALPN-01) for the service domain (e.g. `docs.proxy-dev.blastpilot.achilles-rnd.cc`).
5. When a request arrives at the proxy domain, the proxy tunnels it through the VPN mesh to the designated target peer and port.

The proxy itself is a **public ingress point** — it must be reachable on port 443 from the internet (so VPN peers can reach it). But the backend it forwards to is only reachable inside the VPN mesh. This is what makes it "VPN-gated": the proxy decides (via NetBird policies and service config) who can reach what.

**Why not just expose the docs server directly?** Because then anyone with the URL can access it. The reverse proxy adds an enforcement point: only traffic that arrives through NetBird's service routing reaches the origin.

### Connector

A **connector** is the target peer that the reverse proxy forwards traffic to. It's not a special NetBird component — it's just a regular VPN peer running a local HTTP server that proxies requests to the actual origin.

In our case:

- The connector is a Traefik entrypoint on port `8080` running on the NetBird host.
- It receives requests from the NetBird Reverse Proxy (via the VPN tunnel).
- It forwards them to the real docs origin (`docs.blastpilot.achilles-rnd.cc` on the public internet or internal network).

```
NetBird Reverse Proxy  --[VPN tunnel]--> Connector (:8080)  --[HTTP]--> Docs Origin
```

**Why do we need this intermediate hop?** Because NetBird Reverse Proxy routes to a **peer+port** inside the VPN mesh. It cannot directly target an arbitrary external URL. The connector bridges VPN-internal routing to the actual origin. Think of it as a "last mile" forwarder.

We run the connector on the same host as the NetBird stack — Traefik serves both the NetBird management frontend and the connector entrypoint. No separate connector host is needed.

### Split-Horizon DNS

The problem: we have three environments (`dev`, `prod`, `external-prod`), each with its own NetBird Reverse Proxy instance. Each proxy has a different domain:

- `docs.proxy-dev.blastpilot.achilles-rnd.cc`
- `docs.proxy-prod.blastpilot.achilles-rnd.cc`
- `docs.proxy-ext.blastpilot.achilles-rnd.cc`

But users should type one URL: `docs.blastpilot.achilles-rnd.cc`.

**Split-horizon DNS** means the same hostname resolves to different targets depending on who is asking. We achieve this with:

1. **CoreDNS** running on each environment's NetBird host. It serves a zone file that maps `docs.blastpilot.achilles-rnd.cc` to that environment's proxy domain (e.g. `docs.proxy-dev.blastpilot.achilles-rnd.cc`).
2. **NetBird Nameserver policy** that tells peers in a given environment to use that environment's CoreDNS for `blastpilot.achilles-rnd.cc` queries.

Result: a peer connected to `dev` resolves the docs URL to `dev`'s proxy. A peer connected to `prod` resolves the same URL to `prod`'s proxy. No client-side configuration needed.

### Traefik's Three Roles

Traefik appears in multiple places in this design, which can be confusing. It serves three distinct roles on each NetBird host:

| Role                                 | Entrypoint                        | What it does                                                                                                                                                                                                   |
| ------------------------------------ | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NetBird frontend**                 | `:443` (websecure)                | TLS termination + routing for NetBird dashboard, management API, signal, relay. Standard reverse proxy role.                                                                                                   |
| **TLS passthrough to NetBird Proxy** | `:443` (websecure, HostSNI match) | When SNI matches `*.proxy-ENV.blastpilot.achilles-rnd.cc`, Traefik does **not** terminate TLS — it passes the raw TLS stream to the `netbird-proxy` container on port `8443`. The proxy handles its own certs. |
| **Connector**                        | `:8080`                           | Plain HTTP entrypoint. Receives forwarded requests from `netbird-proxy` (via VPN tunnel) and proxies them to the docs origin.                                                                                  |

These are all the same Traefik instance, but with completely different behaviors per entrypoint/route.

## 5) Target Architecture

### Per-environment layout

Each of the three environments (`dev`, `prod`, `external-prod`) runs its own independent stack on a dedicated VPS:

```mermaid
flowchart TB
  subgraph "NetBird VPS (one per environment)"
    direction TB
    T["Traefik :443"]
    T -->|"SNI: netbird-ENV domain"| NB["NetBird Stack<br/>(dashboard, management,<br/>signal, relay)"]
    T -->|"SNI: *.proxy-ENV domain<br/>(TLS passthrough)"| P["netbird-proxy :8443<br/>(own TLS certs)"]
    T2["Traefik :8080<br/>(connector entrypoint)"]
    CD["CoreDNS :1053"]
  end

  P -->|"VPN tunnel to<br/>target peer :8080"| T2
  T2 -->|"HTTP forward"| O["Docs Origin<br/>(shared, single server)"]
```

Note: the VPN tunnel from `netbird-proxy` to the connector loops back to the same host — both run on the same VPS. The routing still goes through NetBird's peer mesh (proxy targets a peer IP, not localhost).

### End-to-end flow (user perspective)

```mermaid
flowchart LR
  U["User on VPN"] -->|"1. types URL"| D["docs.blastpilot.achilles-rnd.cc"]
  D -->|"2. CoreDNS rewrites"| P["docs.proxy-ENV.blastpilot.achilles-rnd.cc"]
  P -->|"3. HTTPS to Traefik :443"| NP["netbird-proxy<br/>(TLS passthrough)"]
  NP -->|"4. VPN tunnel"| C["Connector :8080"]
  C -->|"5. HTTP forward"| O["Docs Origin"]
```

1. User types `docs.blastpilot.achilles-rnd.cc` in a browser.
2. NetBird DNS intercepts the query and forwards it to that environment's CoreDNS, which returns a CNAME to the environment-specific proxy domain.
3. Browser connects to the proxy domain. Traefik on the VPS matches the SNI and passes the TLS stream to `netbird-proxy`.
4. `netbird-proxy` routes the request through the VPN mesh to the connector peer on port 8080.
5. The connector forwards the request to the real docs origin.

### Environment mapping

| Environment     | User types                        | CoreDNS resolves to                          | Proxy domain                            |
| --------------- | --------------------------------- | -------------------------------------------- | --------------------------------------- |
| `dev`           | `docs.blastpilot.achilles-rnd.cc` | `docs.proxy-dev.blastpilot.achilles-rnd.cc`  | `proxy-dev.blastpilot.achilles-rnd.cc`  |
| `prod`          | `docs.blastpilot.achilles-rnd.cc` | `docs.proxy-prod.blastpilot.achilles-rnd.cc` | `proxy-prod.blastpilot.achilles-rnd.cc` |
| `external-prod` | `docs.blastpilot.achilles-rnd.cc` | `docs.proxy-ext.blastpilot.achilles-rnd.cc`  | `proxy-ext.blastpilot.achilles-rnd.cc`  |

Each environment has its own NetBird management plane, reverse-proxy instance, connector, and CoreDNS — fully isolated. The only shared component is the docs origin server.

## 6) Why the Connector Cannot Be Eliminated

A natural question: "If NetBird Reverse Proxy already tunnels traffic, why do we need a connector at all? Can't the proxy just reach the docs origin directly?"

No. NetBird Reverse Proxy routes traffic to a **peer + port** inside the VPN mesh. It has no concept of forwarding to an arbitrary external URL. Something inside the mesh must accept the proxied request and forward it onward to the real origin. That something is the connector.

The connector runs on the same host as the NetBird stack — Traefik's `:8080` entrypoint receives the request and forwards it to the docs origin. The VPN tunnel from `netbird-proxy` to the connector is effectively a loopback (same machine), but it still goes through NetBird's routing because the proxy targets a peer IP, not `localhost`.

## 7) Docs Origin and Why It Is Not Publicly Accessible

The docs site runs on a separate VPS behind its own Traefik instance. This Traefik terminates TLS and routes requests to the docs application (currently a mock nginx, later the real docs service).

The key property: **the docs origin has no public DNS record.** There is no A or CNAME record in Cloudflare (or any public DNS) pointing to the docs VPS IP. The only DNS records that exist publicly are for the NetBird infrastructure:

| Record                          | Type  | Points to                       |
| ------------------------------- | ----- | ------------------------------- |
| `netbird-dev.networkmonitor.cc` | A     | NetBird VPS IP                  |
| `proxy-dev.networkmonitor.cc`   | CNAME | `netbird-dev.networkmonitor.cc` |
| `*.proxy-dev.networkmonitor.cc` | CNAME | `netbird-dev.networkmonitor.cc` |

There is no `docs.networkmonitor.cc` or `docs.blastpilot.achilles-rnd.cc` in public DNS at all. A user outside the VPN who tries to resolve the docs URL gets NXDOMAIN — the hostname simply doesn't exist in public DNS.

The docs URL only resolves for VPN peers because NetBird's split-horizon DNS (CoreDNS) intercepts the query before it reaches public DNS and returns the environment-specific proxy CNAME.

### How the origin receives traffic

```
Connector (Traefik :8080 on NetBird VPS)
    │
    │  HTTP forward to docs origin IP
    │  (connector knows the origin IP directly,
    │   no DNS resolution needed)
    ▼
Docs Origin VPS (Traefik :443)
    │
    │  TLS termination, routes to docs app
    ▼
Docs Application
```

The connector forwards to the docs origin by IP or by an internal/private hostname — it does not rely on public DNS to find the origin. Even if someone discovered the origin VPS IP, Traefik on the origin only responds to requests with the correct `Host` header, and without a valid TLS certificate for the docs domain, browsers would reject the connection.

### Defense in depth

Multiple layers prevent public access:

1. **No public DNS record** — the docs hostname does not resolve outside the VPN.
2. **Origin IP not advertised** — only the connector configuration knows the origin address.
3. **Traefik Host matching** — the origin's Traefik rejects requests that don't match the expected `Host` header.
4. **Firewall (target state)** — the origin VPS firewall should restrict inbound HTTP/HTTPS to connector IPs only.

## 8) DNS Strategy (Split-Horizon)

### Recommended implementation

Use NetBird Nameservers + CoreDNS per environment (deterministic behavior), not NetBird Custom Zones only.

Per environment:

1. Run CoreDNS on NetBird host (e.g. `:1053`).
2. Serve zone `blastpilot.achilles-rnd.cc` with record:
   - `docs CNAME docs.proxy-<env>.blastpilot.achilles-rnd.cc`
3. Configure NetBird DNS Nameserver group:
   - nameserver: `<env-netbird-peer-ip>:1053`
   - mode: primary (or strict match domain when stable)
   - group: environment peers.

### DNS architecture

```mermaid
flowchart LR
  Q[Query docs.blastpilot.achilles-rnd.cc] --> L[NetBird local DNS]
  L --> C[CoreDNS in this environment]
  C --> X[docs.proxy-ENV.blastpilot.achilles-rnd.cc]
```

For each environment we keep exactly one DNS rule:

- `docs.blastpilot.achilles-rnd.cc` -> `docs.proxy-dev.blastpilot.achilles-rnd.cc` (dev)
- `docs.blastpilot.achilles-rnd.cc` -> `docs.proxy-prod.blastpilot.achilles-rnd.cc` (prod)
- `docs.blastpilot.achilles-rnd.cc` -> `docs.proxy-ext.blastpilot.achilles-rnd.cc` (external-prod)

## 9) Traffic Path Details

```mermaid
sequenceDiagram
  participant User
  participant DNS as NetBird DNS / CoreDNS
  participant T as Traefik :443<br/>(TLS passthrough)
  participant NBP as netbird-proxy :8443<br/>(terminates TLS)
  participant C as Traefik :8080<br/>(connector)
  participant Origin as Docs Origin

  User->>DNS: Resolve docs.blastpilot.achilles-rnd.cc
  DNS-->>User: CNAME docs.proxy-ENV.blastpilot.achilles-rnd.cc<br/>+ A record (VPS IP)
  User->>T: HTTPS (SNI: docs.blastpilot.achilles-rnd.cc)
  Note over T: Matches HostSNI rule for proxy domain.<br/>Does NOT terminate TLS — passthrough.
  T->>NBP: Raw TLS stream
  Note over NBP: Terminates TLS with its own ACME cert.<br/>Looks up NetBird service config:<br/>target peer = this host, port 8080.
  NBP->>C: HTTP via VPN tunnel to peer:8080
  Note over C: Traefik connector entrypoint.<br/>Proxies to upstream docs origin.
  C->>Origin: HTTP GET /...
  Origin-->>C: 200 OK
  C-->>NBP: Response
  NBP-->>User: Response (re-encrypted by proxy TLS)
```

Key details visible in this flow:

- **TLS is terminated twice**: once by Traefik (passthrough — no termination), and once by `netbird-proxy` (actual TLS termination with ACME certs). The user's browser sees the proxy's certificate, not Traefik's.
- **The VPN tunnel** between `netbird-proxy` and the connector is what makes this VPN-gated. Even though both are currently on the same host, the routing goes through NetBird's peer mesh.
- **The connector-to-origin leg** is plain HTTP to the docs server. The origin can be on the public internet or an internal network.

## 10) Migration Plan: Caddy to Traefik Per Environment

Each environment currently runs Caddy as the TLS frontend for the NetBird stack. We need to replace it with Traefik because NetBird Reverse Proxy requires Traefik in self-hosted mode.

This is a **per-environment cutover**, not a per-peer migration. Peers are not re-enrolled — they keep their existing WireGuard keys, peer IPs, and group memberships. The only thing that changes is what reverse proxy fronts the NetBird management/signal/relay endpoints.

**Why peers are unaffected:** NetBird peers maintain WireGuard tunnels independently of the management plane. If management is briefly unreachable during the swap, peers keep their existing tunnels and peer lists. They just can't fetch policy updates until management is back. No re-enrollment needed as long as the management domain and API paths stay the same.

### Execution order

1. **`dev`** — lowest risk, fewest users, validate the procedure
2. **`prod`** — most peers, most important
3. **`external-prod`** (prod-ext)

### Per-environment cutover procedure

Run this for each environment in order. Do not start the next environment until the previous one is stable.

#### 1. Preparation (before downtime)

- Ensure DNS records exist in Cloudflare (DNS only, no CF proxy):
  - `netbird-ENV.blastpilot.achilles-rnd.cc` A record → VPS IP
  - `proxy-ENV.blastpilot.achilles-rnd.cc` CNAME → `netbird-ENV.blastpilot.achilles-rnd.cc`
  - `*.proxy-ENV.blastpilot.achilles-rnd.cc` CNAME → `netbird-ENV.blastpilot.achilles-rnd.cc`
- Ensure ports open on VPS: `80/tcp`, `443/tcp`, `3478/udp`.
- Deploy Ansible playbook in dry-run / render-only mode to verify templates produce correct config.
- Back up existing Caddy config and NetBird management data.

#### 2. Cutover (brief downtime)

- Stop Caddy.
- Run Ansible playbook to deploy the full Traefik + NetBird stack (management, signal, relay, dashboard, coturn, netbird-proxy, CoreDNS, connector).
- Traefik issues fresh TLS certificates via ACME HTTP challenge (same domain, port 80 must be free).
- Verify all containers are running: `docker compose ps`.

#### 3. Validation (immediately after)

- `curl -I https://netbird-ENV.blastpilot.achilles-rnd.cc` — dashboard loads.
- NetBird management API responds: `curl https://netbird-ENV.blastpilot.achilles-rnd.cc/api/users`.
- From a connected peer: `netbird status` shows Connected (peer should not have disconnected, but verify).
- NetBird dashboard accessible, peer list intact, no re-enrollment prompts.

#### 4. Enable reverse proxy and docs path

- Create proxy service token in NetBird dashboard.
- Verify proxy certificate issuance: service status goes from `certificate_pending` to `active`.
- Create NetBird Network Service targeting this host's connector port (`:8080`).
- Deploy CoreDNS with env-specific zone record.
- Configure NetBird DNS nameserver policy for this environment's peer group.
- From a connected peer: `dig docs.blastpilot.achilles-rnd.cc +short` returns env-correct CNAME.
- From a connected peer: `curl -I https://docs.blastpilot.achilles-rnd.cc` returns docs page.

#### 5. Cleanup

- Remove Caddy config and container.
- Remove any legacy public DNS records that pointed directly to docs (if they existed).

### Rollback

If Traefik fails to come up or peers lose connectivity:

1. Stop Traefik stack: `docker compose down`.
2. Restart Caddy with the backed-up config.
3. Peers reconnect automatically (management URL unchanged).
4. Investigate, fix the Ansible templates, retry.

Rollback window is as long as the Caddy backup exists on disk. No peer-side action required.

## 11) Security Model

- VPN connection required for intended access path.
- Connector reachable only from trusted path (limit public ingress on connector port).
- No direct public docs origin exposure in final state.
- Per-environment credentials/tokens isolated.
