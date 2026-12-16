# Awesome-Private-Cloud-Networking 🌐

![Awesome Private Cloud Networking Banner](assets/banner.svg)

## Sector Overview & Market Dynamics 📊

The **Private Cloud Networking / Zero Trust Network Access (ZTNA)** market is estimated at **$8.5B–$10B ARR (2024)**, growing at ~20% CAGR. The sector is **moderately concentrated** at the cloud-provider layer (AWS/Azure/GCP dominate PrivateLink-style VPC-to-service connectivity) but **highly fragmented** in the overlay/ZTNA layer where Cloudflare, Zscaler, Tailscale, Twingate, and a dozen open-source projects compete—no single vendor owns >15% of the overlay segment.

---

## Top Private Cloud Networking Ecosystem 🏆

**Curated List of SaaS Products & Open-Source GitHub Projects** 

*Focused on Private Endpoints, Tunnels & Self-Hosted Zero Trust Access* 

**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Private Cloud Networking**. These tools connect private resources—databases, internal APIs, home labs behind CGNAT—to users or other networks without exposing them to the public internet. The category spans cloud provider private endpoints (AWS PrivateLink, Azure Private Link, Google Private Service Connect), identity-aware tunnels (Cloudflare Tunnel, Tailscale Funnel), and self-hosted zero-trust platforms (Pangolin, OpenZiti, NetBird, Octelium).

**Examples** include MongoDB Atlas Private Endpoint, AWS PrivateLink, Azure Private Link, Google Private Service Connect, Tailscale, Cloudflare Tunnel, Twingate, Zscaler, NetBird, ngrok, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuinely strong open-source foundation**, though the tools solve different connectivity problems. **Pangolin** is a self-hosted Cloudflare Tunnel alternative combining reverse proxy, WireGuard tunnels, and Let's Encrypt automation in one Docker Compose stack. **OpenZiti** provides identity-based zero-trust networking with "dark services" that never listen on public ports. **NetBird** offers a self-hosted WireGuard mesh with a built-in reverse proxy that can forward raw TCP/UDP—not just HTTP. **Octelium** positions itself as a unified ZTNA/BeyondCorp platform with both client-based and clientless access. The gap versus SaaS is managed scale and enterprise integrations—Tailscale's Funnel has port restrictions and no documented pre-auth login, while self-hosted alternatives require you to operate the control plane.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents 📑

- [SaaS/Hosted Platforms](#saashosted-platforms-)
- [Open-Source GitHub Projects](#open-source-github-projects-)
- [How to Contribute](#how-to-contribute-)
- [Disclaimer](#disclaimer-)
- [Star History](#star-history-)
- [Support](#support-)

---

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Private-Cloud-Networking?style=flat-square&logo=github&color=gold" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Private-Cloud-Networking?style=flat-square&logo=github&color=blue" alt="Forks" />
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Private-Cloud-Networking?style=flat-square&logo=github&color=red" alt="Issues" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Private-Cloud-Networking?style=flat-square&color=green" alt="License" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

---

## SaaS/Hosted Platforms ☁️

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Valuation / Revenue (2024) | Description |
|---------|------------------------|-------------------------|-----------------------------------|-------------|
| **[AWS PrivateLink](https://aws.amazon.com/privatelink/)** | $0.01/GB data processed + $0.014/hr per endpoint (US-East-1) | AWS Free Tier: 100 GB/month data transfer out for 12 months; no free PrivateLink endpoint-hours | **Amazon: ~$1.9T market cap / $574B revenue** | Private connectivity between VPCs and AWS services without internet gateways. New tunnel endpoints allow sharing CIDR ranges across accounts via GENEVE encapsulation, though with per-relay throughput ceilings and data processing charges. |
| **[Microsoft Azure Private Link](https://azure.microsoft.com/)** | $0.01/GB inbound/outbound + $0.011/hr per endpoint (US East) | Azure Free Tier: 5 GB/month egress free for 12 months; 750 hrs/month B1S VM free (can run endpoint) | **Microsoft: ~$3.1T market cap / $245B revenue** | Private connectivity to Azure services and customer-owned services via private endpoints. Traffic stays on the Microsoft backbone. |
| **[Google Private Service Connect](https://cloud.google.com/)** | $0.01/GB processed + $0.012/hr per endpoint (us-central1) | Google Cloud Free Tier: 1 GB/month egress free (excluding China/Australia); $300 credit for 90 days | **Alphabet/Google: ~$2.1T market cap / $307B revenue** | Private connectivity to Google APIs and services via endpoints or published services. Keeps traffic on Google's network. |
| **[Zscaler Private Access (ZPA)](https://www.zscaler.com/)** | ~$15–$25/user/mo (quote-only; ~$18/user/mo typical starter) | **No free tier**; 14-day trial for up to 10 users, full feature access | **Zscaler: ~$30B market cap / $2.2B ARR** | Enterprise ZTNA sold quote-only. No public pricing; reseller estimates are not official. |
| **[MongoDB Atlas Private Endpoint](https://www.mongodb.com/)** | Included in Atlas clusters (M10+ ~$57/mo); PrivateLink adds $0.01/GB + $0.014/hr | Atlas Free Tier: M0 cluster (shared, 512 MB) forever; **no PrivateLink on free tier** | **MongoDB: ~$28B market cap / $1.7B revenue** | Private connectivity from your VPC to Atlas clusters via AWS PrivateLink, Azure Private Link, or Google Private Service Connect. Avoids public IP exposure for database traffic. |
| **[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)** | Free (unlimited tunnels, bandwidth); Teams plans from $7/user/mo for Zero Trust | **Free forever**: unlimited tunnels, unlimited bandwidth, custom domains (on Cloudflare), 50 apps in Zero Trust | **Cloudflare: ~$35B market cap / $1.3B revenue** | Free outbound-only daemon (`cloudflared`, Apache-2.0) connecting origins to Cloudflare's edge. Quick tunnels need no account but get random URLs; named tunnels on your own domain require the domain on Cloudflare. Built for HTTP; other TCP services need `cloudflared` or the Cloudflare client on the user's machine, except SSH/RDP/VNC which can run in a browser. |
| **[Tailscale Funnel](https://tailscale.com/kb/1223/funnel/)** | Free (personal); Teams $6/user/mo; Business $18/user/mo | **Free forever** (personal): 100 devices, 3 users, Funnel on ports 443/8443/10000 only, no pre-auth, no UDP | **Tailscale: ~$1.2B valuation (2024) / ~$50M ARR** | Public-internet egress for Tailscale's mesh VPN. Free for personal use, exposes a tailnet service via `https://<machine>.<tailnet>.ts.net`. Restrictions: only ports 443, 8443, and 10000; no documented way to require login before traffic reaches a Funnel; UDP not supported. Works as one command if you already run Tailscale. |
| **[Twingate](https://www.twingate.com/)** | Starter: **Free** (5 users); Teams: $5/user/mo; Business: $10/user/mo; Enterprise: quote | **Free forever**: 5 users, 10 connectors, 5 resources, basic logs (7 days) | **Twingate: ~$600M valuation (2023) / ~$30M ARR** | Zero trust access with Connectors inside your network and Clients on user devices—no inbound ports. Free Starter covers 5 users; paid tiers add device posture and JIT policies. |
| **[ngrok](https://ngrok.com/)** | Free: 1 static domain, 40 connections/min; Pro: **$8/mo** (billed annually); Business: $20/user/mo | **Free forever**: 1 static domain, 40 req/min, 1 TCP address, 1 TLS cert; **No TCP on free** without card | **ngrok: ~$1B valuation (2023) / ~$50M ARR** | Hosted tunneling with HTTP(S), TCP, and TLS endpoints (no UDP). Free tier includes a static domain; TCP needs a card on file. Security (OAuth, OIDC, JWT, mTLS, IP restrictions) is declared in Traffic Policy and enforced in the ngrok cloud. SOC 2 Type 2 and GDPR compliant; HIPAA self-serve on Pay-as-you-go. |

> **Sorted by company valuation/revenue (descending)** — Cloud providers dominate the infrastructure layer; pure-play ZTNA vendors follow.

---

## Open-Source GitHub Projects 🌟

| Project | ⭐ GitHub_Stars | Description |
|---------|--------|-------------|
| **[Headscale](https://github.com/juanfont/headscale)** [![GitHub Repo stars](https://img.shields.io/github/stars/juanfont/headscale?style=social)](https://github.com/juanfont/headscale/stargazers) | ~22.5k | Open-source, self-hosted implementation of the Tailscale control plane. Allows running your own Tailscale-compatible coordination server. Supports ACLs, DERP maps, and ephemeral nodes. **Best for**: teams wanting full control over their Tailscale mesh without relying on Tailscale's SaaS control plane. |
| **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub Repo stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social)](https://github.com/netbirdio/netbird/stargazers) | ~14.5k | Self-hosted WireGuard mesh with **officially supported self-hosted control plane**—unlike Tailscale, which keeps its coordination server proprietary and relies on community Headscale for self-hosting. **Built-in reverse proxy** (Traefik-based) provisions public domains with automatic TLS and forwards traffic through the encrypted tunnel. **Key differentiator**: can forward **raw TCP, UDP, and TLS**, not just HTTP—enabling game servers, VoIP, and other Layer 4 services that Cloudflare Tunnel and Tailscale Funnel cannot proxy. Entire control plane (management, signal, relay, STUN, database, Traefik) self-contained in Docker Compose with Let's Encrypt automation. **Best for**: teams wanting self-hosted mesh VPN plus reverse proxy for non-HTTP services. |
| **[Cloudflared (cloudflare/tunnel)](https://github.com/cloudflare/cloudflared)** [![GitHub Repo stars](https://img.shields.io/github/stars/cloudflare/cloudflared?style=social)](https://github.com/cloudflare/cloudflared/stargazers) | ~9.5k | The open-source daemon (`cloudflared`, Apache-2.0) that powers Cloudflare Tunnel. Can be self-hosted as a connector. **Best for**: users of Cloudflare Tunnel who want to inspect or build on the connector. |
| **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub Repo stars](https://img.shields.io/github/stars/openziti/ziti?style=social)](https://github.com/openziti/ziti/stargazers) | ~7.2k | Open-source zero-trust networking platform (Apache-2.0) where every connection—user, service, device, workload—is authenticated with cryptographic identity and authorized by policy. **Dark services**: services make outbound connections to edge routers and register themselves; clients reach them only through the overlay after authentication. **No VPNs or open ports**—connections route through the overlay, all outbound, NAT and firewall friendly. Three deployment models: network access (edge router at boundary), host access (tunneler on same host as service), or embedded SDKs (strongest zero-trust, app holds its own identity). **Best for**: brownfield and greenfield environments needing identity-based access without exposing services or requiring VPN clients. |
| **[Inlets](https://github.com/inlets/inlets)** [![GitHub Repo stars](https://img.shields.io/github/stars/inlets/inlets?style=social)](https://github.com/inlets/inlets/stargazers) | ~4.2k | Self-hosted tunnels for exposing local endpoints to the internet via a VPS. Supports TCP, HTTP, HTTPS, and TLS. Written in Go, single binary. **Best for**: developers needing simple, lightweight tunnel to expose local services. |
| **[Boringproxy](https://github.com/boringproxy/boringproxy)** [![GitHub Repo stars](https://img.shields.io/github/stars/boringproxy/boringproxy?style=social)](https://github.com/boringproxy/boringproxy/stargazers) | ~3.5k | Self-hosted reverse proxy + tunnel manager with automatic HTTPS (Let's Encrypt), Web UI, and client agent. Supports TCP and HTTP tunnels. **Best for**: teams wanting a simple web UI to manage tunnels and certs. |
| **[Pangolin](https://github.com/fosrl/pangolin)** [![GitHub Repo stars](https://img.shields.io/github/stars/fosrl/pangolin?style=social)](https://github.com/fosrl/pangolin/stargazers) | ~5.8k | Self-hosted **Cloudflare Tunnel alternative** that combines a reverse proxy (Traefik), WireGuard tunnel manager (Gerbil), and identity-aware access control in one Docker Compose stack. Deploy on a VPS with a public IP; install the **Newt** client on private networks—it dials out via WireGuard, requiring **no port forwarding, no public IP, and no open inbound ports** on the private side. Supports both **tunneled reverse proxy** (web apps with automatic Let's Encrypt certs) and **private resource access** (SSH, databases, RDP through authenticated WireGuard tunnels). Browser-based SSH terminal or private CLI (`pangolin ssh <alias>`) over peer-to-peer WireGuard. **Best for**: teams wanting a single self-hosted platform that replaces Cloudflare Tunnel + Tailscale + an auth layer. |
| **[Octelium](https://github.com/octelium/octelium)** [![GitHub Repo stars](https://img.shields.io/github/stars/octelium/octelium?style=social)](https://github.com/octelium/octelium/stargazers) | ~2.1k | Fully open-source, self-hosted **unified zero-trust secure access platform** (Apache-2.0) positioned as a modern remote access VPN, comprehensive ZTNA/BeyondCorp platform, and **ngrok/Cloudflare Tunnel alternative**. Provides **both client-based access** (WireGuard/QUIC tunnels, zero-config) **and clientless access** (identity-aware proxies). L7-aware secretless access to databases, SaaS APIs, and internal resources behind NAT. **No admin user**—enforces zero standing privileges by default. Policy-as-code with CEL and OPA per request. Runs on Kubernetes (single-node or multi-node) with no proprietary cloud control plane. **Best for**: teams wanting a comprehensive self-hosted ZTNA platform covering both human and workload access. |
| **[Gatecrash](https://github.com/gatecrash/gatecrash)** [![GitHub Repo stars](https://img.shields.io/github/stars/gatecrash/gatecrash?style=social)](https://github.com/gatecrash/gatecrash/stargazers) | ~1.3k | Self-hosted tunnel server (SSH transport) positioned as a Cloudflare Tunnel/ngrok alternative. Automatic Let's Encrypt TLS, passkey admin auth, HTTP and TCP tunnels, IP policies, and auth policies. Ships as two binaries (~15 MB server, ~7 MB client); Docker and Homebrew available. **Best for**: teams wanting SSH-based tunnels with automatic TLS and a web admin panel. |
| **[gotunnel](https://github.com/gotunnel/gotunnel)** [![GitHub Repo stars](https://img.shields.io/github/stars/gotunnel/gotunnel?style=social)](https://github.com/gotunnel/gotunnel/stargazers) | ~800 | Lightweight self-hosted TCP tunneling system in Go. Token-based auth, protocol-agnostic (HTTP, gRPC, databases, SSH), auto port assignment, optional TLS, single binary deployment. **Best for**: simple TCP tunneling without a full platform. |
| **[DevDoor](https://github.com/devdoor/devdoor)** [![GitHub Repo stars](https://img.shields.io/github/stars/devdoor/devdoor?style=social)](https://github.com/devdoor/devdoor/stargazers) | ~600 | Open-source Python CLI and self-hostable relay for local HTTPS domains and streaming tunnels. Supports SSE, WebSockets, request replay, and custom domains. Both CLI and relay server are open source. **Best for**: developers wanting local HTTPS and shareable tunnels with a self-hosted relay option. |

> **Sorted by GitHub_Stars (descending)** — Stars_Counts approximate as of March 2026.

### Additional Strong Open-Source Options 🔧

**Frameworks for building custom systems**: For a **self-hosted Cloudflare Tunnel replacement** with reverse proxy and private resource access, **Pangolin** is the most complete option—one Docker Compose stack covers web apps, SSH, and databases. For **identity-based zero-trust networking without exposing any ports**, **OpenZiti** provides cryptographic identity for every participant and "dark services" that never listen publicly. For **self-hosted WireGuard mesh plus raw TCP/UDP proxying**, **NetBird** is the standout—its reverse proxy handles Layer 4 traffic that Tailscale Funnel and Cloudflare Tunnel cannot. For **comprehensive ZTNA with both client-based and clientless access**, **Octelium** covers human and workload access on Kubernetes. None of these match AWS PrivateLink's VPC-to-service private connectivity—that is a cloud provider network feature, not a self-hosted tunnel.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Private cloud networking" spans distinct layers**: AWS PrivateLink, Azure Private Link, and Google Private Service Connect are **cloud provider network features** for VPC-to-service connectivity. Cloudflare Tunnel, Tailscale Funnel, and ngrok are **public-internet egress** tools. Pangolin, OpenZiti, NetBird, and Octelium are **self-hosted zero-trust access platforms**. These solve different problems and are not interchangeable.
- **Tailscale Funnel has hard restrictions**: Only ports 443, 8443, and 10000; no documented way to require login before traffic reaches a Funnel; UDP not supported. For non-HTTP or UDP services, NetBird's reverse proxy or Pangolin are better fits.
- **Cloudflare Quick Tunnels are ephemeral**: URLs change every restart. Named tunnels on your own domain require the domain on Cloudflare. For stable OAuth callbacks or production use, use named tunnels or a different tool.
- **Self-hosted platforms require operational ownership**: Pangolin needs a VPS with public IP and Docker; NetBird's full control plane is a multi-container stack. You manage updates, backups, and security hardening.
- **Licensing varies**: OpenZiti is Apache-2.0; Octelium is open source; Pangolin, NetBird, and Gatecrash licenses should be verified on their repositories.

---

**Made for platform engineers, security architects, and developers evaluating private connectivity and zero-trust access infrastructure.** 

Let's make private cloud networking choices more open, protocol-aware, and honestly scoped. 🚀

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Private-Cloud-Networking&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Private-Cloud-Networking&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Private-Cloud-Networking&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Private-Cloud-Networking&type=date&legend=top-left)

---

## Support ❤️

Thank you for checking out **Awesome-Private-Cloud-Networking**! If you find this list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite tools
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and growing! 🙏
