# Awesome-Private-Cloud-Networking

# Top Private Cloud Networking Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Private Endpoints, Tunnels & Self-Hosted Zero Trust Access*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Private Cloud Networking**. These tools connect private resources—databases, internal APIs, home labs behind CGNAT—to users or other networks without exposing them to the public internet. The category spans cloud provider private endpoints (AWS PrivateLink, Azure Private Link, Google Private Service Connect), identity-aware tunnels (Cloudflare Tunnel, Tailscale Funnel), and self-hosted zero-trust platforms (Pangolin, OpenZiti, NetBird, Octelium).

**Examples** include MongoDB Atlas Private Endpoint, AWS PrivateLink, Azure Private Link, Google Private Service Connect, Tailscale, Cloudflare Tunnel, Twingate, Zscaler, NetBird, ngrok, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuinely strong open-source foundation**, though the tools solve different connectivity problems. **Pangolin** is a self-hosted Cloudflare Tunnel alternative combining reverse proxy, WireGuard tunnels, and Let's Encrypt automation in one Docker Compose stack . **OpenZiti** provides identity-based zero-trust networking with "dark services" that never listen on public ports . **NetBird** offers a self-hosted WireGuard mesh with a built-in reverse proxy that can forward raw TCP/UDP—not just HTTP . **Octelium** positions itself as a unified ZTNA/BeyondCorp platform with both client-based and clientless access . The gap versus SaaS is managed scale and enterprise integrations—Tailscale's Funnel has port restrictions and no documented pre-auth login , while self-hosted alternatives require you to operate the control plane.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[AWS PrivateLink](https://aws.amazon.com/privatelink/)**  
  Private connectivity between VPCs and AWS services without internet gateways. New tunnel endpoints allow sharing CIDR ranges across accounts via GENEVE encapsulation, though with per-relay throughput ceilings and data processing charges.

- **[Azure Private Link](https://azure.microsoft.com/)**  
  Private connectivity to Azure services and customer-owned services via private endpoints. Traffic stays on the Microsoft backbone.

- **[Google Private Service Connect](https://cloud.google.com/)**  
  Private connectivity to Google APIs and services via endpoints or published services. Keeps traffic on Google's network.

- **[MongoDB Atlas Private Endpoint](https://www.mongodb.com/)**  
  Private connectivity from your VPC to Atlas clusters via AWS PrivateLink, Azure Private Link, or Google Private Service Connect. Avoids public IP exposure for database traffic.

- **[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)**  
  Free outbound-only daemon (`cloudflared`, Apache-2.0) connecting origins to Cloudflare's edge. Quick tunnels need no account but get random URLs; named tunnels on your own domain require the domain on Cloudflare. Built for HTTP; other TCP services need `cloudflared` or the Cloudflare client on the user's machine, except SSH/RDP/VNC which can run in a browser .

- **[Tailscale Funnel](https://tailscale.com/kb/1223/funnel/)**  
  Public-internet egress for Tailscale's mesh VPN. Free for personal use, exposes a tailnet service via `https://<machine>.<tailnet>.ts.net`. **Restrictions**: only ports 443, 8443, and 10000; no documented way to require login before traffic reaches a Funnel; UDP not supported . Works as one command if you already run Tailscale.

- **[ngrok](https://ngrok.com/)**  
  Hosted tunneling with HTTP(S), TCP, and TLS endpoints (no UDP). Free tier includes a static domain; TCP needs a card on file. Security (OAuth, OIDC, JWT, mTLS, IP restrictions) is declared in Traffic Policy and enforced in the ngrok cloud. SOC 2 Type 2 and GDPR compliant; HIPAA self-serve on Pay-as-you-go .

- **[Twingate](https://www.twingate.com/)**  
  Zero trust access with Connectors inside your network and Clients on user devices—no inbound ports. Free Starter covers 5 users; paid tiers add device posture and JIT policies.

- **[Zscaler Private Access (ZPA)](https://www.zscaler.com/)**  
  Enterprise ZTNA sold quote-only. No public pricing; reseller estimates are not official.

## Open-Source GitHub Projects

- **[Pangolin](https://github.com/fosrl/pangolin)**  
  Self-hosted **Cloudflare Tunnel alternative** that combines a reverse proxy (Traefik), WireGuard tunnel manager (Gerbil), and identity-aware access control in one Docker Compose stack . Deploy on a VPS with a public IP; install the **Newt** client on private networks—it dials out via WireGuard, requiring **no port forwarding, no public IP, and no open inbound ports** on the private side . Supports both **tunneled reverse proxy** (web apps with automatic Let's Encrypt certs) and **private resource access** (SSH, databases, RDP through authenticated WireGuard tunnels) . Browser-based SSH terminal or private CLI (`pangolin ssh <alias>`) over peer-to-peer WireGuard . **Best for**: teams wanting a single self-hosted platform that replaces Cloudflare Tunnel + Tailscale + an auth layer.

- **[OpenZiti](https://github.com/openziti/ziti)**  
  Open-source zero-trust networking platform (Apache-2.0) where every connection—user, service, device, workload—is authenticated with cryptographic identity and authorized by policy . **Dark services**: services make outbound connections to edge routers and register themselves; clients reach them only through the overlay after authentication. **No VPNs or open ports**—connections route through the overlay, all outbound, NAT and firewall friendly . Three deployment models: network access (edge router at boundary), host access (tunneler on same host as service), or embedded SDKs (strongest zero-trust, app holds its own identity). **Best for**: brownfield and greenfield environments needing identity-based access without exposing services or requiring VPN clients.

- **[NetBird](https://github.com/netbirdio/netbird)**  
  Self-hosted WireGuard mesh with **officially supported self-hosted control plane**—unlike Tailscale, which keeps its coordination server proprietary and relies on community Headscale for self-hosting . **Built-in reverse proxy** (Traefik-based) provisions public domains with automatic TLS and forwards traffic through the encrypted tunnel. **Key differentiator**: can forward **raw TCP, UDP, and TLS**, not just HTTP—enabling game servers, VoIP, and other Layer 4 services that Cloudflare Tunnel and Tailscale Funnel cannot proxy . Entire control plane (management, signal, relay, STUN, database, Traefik) self-contained in Docker Compose with Let's Encrypt automation . **Best for**: teams wanting self-hosted mesh VPN plus reverse proxy for non-HTTP services.

- **[Octelium](https://github.com/octelium/octelium)**  
  Fully open-source, self-hosted **unified zero-trust secure access platform** (Apache-2.0) positioned as a modern remote access VPN, comprehensive ZTNA/BeyondCorp platform, and **ngrok/Cloudflare Tunnel alternative** . Provides **both client-based access** (WireGuard/QUIC tunnels, zero-config) **and clientless access** (identity-aware proxies). L7-aware secretless access to databases, SaaS APIs, and internal resources behind NAT. **No admin user**—enforces zero standing privileges by default. Policy-as-code with CEL and OPA per request. Runs on Kubernetes (single-node or multi-node) with no proprietary cloud control plane . **Best for**: teams wanting a comprehensive self-hosted ZTNA platform covering both human and workload access.

### Additional Strong Open-Source Options

- **Gatecrash** — Self-hosted tunnel server (SSH transport) positioned as a Cloudflare Tunnel/ngrok alternative. Automatic Let's Encrypt TLS, passkey admin auth, HTTP and TCP tunnels, IP policies, and auth policies. Ships as two binaries (~15 MB server, ~7 MB client); Docker and Homebrew available . **Best for**: teams wanting SSH-based tunnels with automatic TLS and a web admin panel.
- **gotunnel** — Lightweight self-hosted TCP tunneling system in Go. Token-based auth, protocol-agnostic (HTTP, gRPC, databases, SSH), auto port assignment, optional TLS, single binary deployment . **Best for**: simple TCP tunneling without a full platform.
- **DevDoor** — Open-source Python CLI and self-hostable relay for local HTTPS domains and streaming tunnels. Supports SSE, WebSockets, request replay, and custom domains. Both CLI and relay server are open source . **Best for**: developers wanting local HTTPS and shareable tunnels with a self-hosted relay option.

**Frameworks for building custom systems**: For a **self-hosted Cloudflare Tunnel replacement** with reverse proxy and private resource access, **Pangolin** is the most complete option—one Docker Compose stack covers web apps, SSH, and databases . For **identity-based zero-trust networking without exposing any ports**, **OpenZiti** provides cryptographic identity for every participant and "dark services" that never listen publicly . For **self-hosted WireGuard mesh plus raw TCP/UDP proxying**, **NetBird** is the standout—its reverse proxy handles Layer 4 traffic that Tailscale Funnel and Cloudflare Tunnel cannot . For **comprehensive ZTNA with both client-based and clientless access**, **Octelium** covers human and workload access on Kubernetes . None of these match AWS PrivateLink's VPC-to-service private connectivity—that is a cloud provider network feature, not a self-hosted tunnel.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Private cloud networking" spans distinct layers**: AWS PrivateLink, Azure Private Link, and Google Private Service Connect are **cloud provider network features** for VPC-to-service connectivity. Cloudflare Tunnel, Tailscale Funnel, and ngrok are **public-internet egress** tools. Pangolin, OpenZiti, NetBird, and Octelium are **self-hosted zero-trust access platforms**. These solve different problems and are not interchangeable.
- **Tailscale Funnel has hard restrictions**: Only ports 443, 8443, and 10000; no documented way to require login before traffic reaches a Funnel; UDP not supported . For non-HTTP or UDP services, NetBird's reverse proxy or Pangolin are better fits.
- **Cloudflare Quick Tunnels are ephemeral**: URLs change every restart. Named tunnels on your own domain require the domain on Cloudflare . For stable OAuth callbacks or production use, use named tunnels or a different tool.
- **Self-hosted platforms require operational ownership**: Pangolin needs a VPS with public IP and Docker; NetBird's full control plane is a multi-container stack . You manage updates, backups, and security hardening.
- **Licensing varies**: OpenZiti is Apache-2.0 ; Octelium is open source ; Pangolin, NetBird, and Gatecrash licenses should be verified on their repositories.

---

**Made for platform engineers, security architects, and developers evaluating private connectivity and zero-trust access infrastructure.**  
Let's make private cloud networking choices more open, protocol-aware, and honestly scoped.
