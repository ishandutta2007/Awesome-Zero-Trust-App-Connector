<p align="center">
  <img src="assets/banner.svg" alt="Awesome Zero Trust App Connector — Outbound-Only ZTNA Tunnels and Open-Source Reverse Proxies" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Zero Trust App Connector

## 🌐 Top Zero Trust App Connector & ZTNA Ecosystem

**Curated List of Enterprise SaaS ZTNA Connectors & Open-Source Outbound-Only Tunnel Projects**  
*Focused on Outbound-Only Tunnels, Identity-Aware Reverse Proxies & Self-Hosted Connector Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust App Connectors**. These tools are the last mile of ZTNA—lightweight agents deployed inside private networks that establish outbound-only connections to a Zero Trust cloud, publishing internal applications without opening inbound firewall ports or exposing a public IP.

**Examples** include Zscaler App Connector, Cloudflare Tunnel, Twingate Connector, Tailscale Subnet Router, Cisco Secure Access Resource Connector, Netskope Private Access Publisher, Appgate SDP Connector, Axis Secure Remote Access, Teleport, and their open-source equivalents (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted tunnels, reverse proxies, and identity-aware access — ideal for platform teams, homelab operators, and developers building vendor-neutral zero-trust connectivity without per-user SaaS pricing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Zero Trust Network Access (ZTNA) and Security Service Edge (SSE) market is estimated at **$15B–$20B+**, growing rapidly as enterprises replace legacy VPNs with outbound-only app connectors. The sector is **moderately fragmented**: hyperscalers and enterprise SSE leaders (Cisco, Zscaler, Cloudflare, Netskope) dominate large-scale deployments, while agile developer-focused platforms (Tailscale, Twingate) and open-source projects capture SMB, cloud-native, and self-hosted workloads.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco Secure Access Resource Connector](https://www.cisco.com/)** | Virtual machine instances deployed in groups inside your network for ZTNA connectivity to private resources using outbound-only connections. | ~$6/user/mo (~$70/user/yr est.) | Guided PoC / trial via sales (50-user min) | $53.8B rev |
| **[Netskope Private Access Publisher](https://docs.netskope.com/)** | Publisher deployed in your network for NPA, establishing outbound-only connections to NewEdge for private app access. | ~$8/user/mo (~$95/user/yr est.) | Guided PoC / trial via sales | $7.5B valuation |
| **[Zscaler App Connector](https://www.zscaler.com/)** | Outbound-only tunnel from internal networks to the ZPA cloud; lightweight Linux service (2 vCPU, 4GB RAM min) with no inbound ports. | ~$12/user/mo (~$140/user/yr est.) | Guided PoC / trial via sales (50-user min) | $2.17B ARR |
| **[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)** | Outbound-only daemon (`cloudflared`) connecting origins to Cloudflare's global network with persistent UUID tunnels and zero inbound traffic. | $7/user/mo (Pay-as-you-go) | Up to 50 users, 1,000 tunnels, 24h log retention | $1.67B ARR |
| **[Axis Secure Remote Access](https://www.axis.com/)** | Peer-to-peer or relayed connection between client and camera using an external broker and end-to-end AES-256 with TLS 1.2. | $0/mo (Included with Axis hardware) | Free with AXIS Companion 3.5+ & Axis cameras | $1.5B rev |
| **[Tailscale Subnet Router](https://tailscale.com/)** | Device running Tailscale that advertises a local subnet to your tailnet, giving remote access to devices that cannot run Tailscale. | $6/user/mo (Starter) | Up to 6 users, unlimited devices, 50 tagged resources | $1.5B valuation |
| **[Twingate Connector](https://www.twingate.com/)** | Outbound-only connector deployed via Linux systemd or OCI container requiring only outbound HTTPS (443) and TCP 30000–31000. | $5/user/mo (Teams) | Up to 5 users, 50 resources, 10 remote networks | $450M valuation |
| **[Appgate SDP Connector](https://www.appgate.com/)** | Connector Client protecting remote networks and under-protected devices with Source/Destination NAT for overlapping IP ranges. | ~$8.50/user/mo (~$100/user/yr est.) | Guided PoC / trial via sales | $200M est. rev |

## 🔓 Open-Source GitHub Projects

- **[frp](https://github.com/fatedier/frp)** [![GitHub stars](https://img.shields.io/github/stars/fatedier/frp?style=social&color=white)](https://github.com/fatedier/frp/stargazers)  
  Fast reverse proxy to expose local servers behind a NAT or firewall to the public internet over TCP, UDP, HTTP, and HTTPS using outbound-only connections.

- **[Headscale](https://github.com/juanfont/headscale)** [![GitHub stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  Self-hosted implementation of the Tailscale control server—enables WireGuard mesh with ACLs without Tailscale's hosted coordination plane. The closest open-source path to a Tailscale-like subnet router deployment.

- **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  Open-source zero-trust networking platform combining WireGuard-based P2P mesh with centralized SSO, granular access control policies, and self-hosted management.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Open-source authentication and authorization server with FIDO2 WebAuthn and OpenID Connect; companion for reverse proxies like Traefik and Caddy.

- **[Pangolin](https://github.com/fosrl/pangolin)** [![GitHub stars](https://img.shields.io/github/stars/fosrl/pangolin?style=social&color=white)](https://github.com/fosrl/pangolin/stargazers)  
  Self-hosted tunneled reverse proxy server with identity and access control, designed as an open-source alternative to Cloudflare Tunnel.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source identity-aware access proxy with integrated certificate authority; the database service sidecar establishes outgoing persistent reverse SSH tunnels to the proxy—tunnels are how database instances are registered as "online".

- **[cloudflared](https://github.com/cloudflare/cloudflared)** [![GitHub stars](https://img.shields.io/github/stars/cloudflare/cloudflared?style=social&color=white)](https://github.com/cloudflare/cloudflared/stargazers)  
  Open-source daemon behind Cloudflare Tunnel—establishes outbound connections between your resources and Cloudflare's global network. Allow only outbound connections and block all inbound traffic.

- **[rathole](https://github.com/rapiz1/rathole)** [![GitHub stars](https://img.shields.io/github/stars/rapiz1/rathole?style=social&color=white)](https://github.com/rapiz1/rathole/stargazers)  
  Lightweight, high-performance reverse proxy written in Rust for NAT traversal and exposing internal services without opening inbound ports.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Identity-aware reverse proxy providing clientless access to internal web apps with per-request OIDC/SAML authorization.

- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Open-source zero-trust networking fabric (Apache 2.0)—cryptographic identity for every participant, "dark services" that never listen publicly, three deployment models (network, host, embedded SDK), and real-time policy revocation.

### Additional Strong Open-Source Options

- **[Yuhaiin](https://pypi.org/project/yuhaiin/)** — Cross-platform networking toolkit with Zero Trust-ready connectivity—enterprise VPN clients, mesh/overlay networks, modern proxies, and traffic policies in one engine.
- **[FlexiWAN](https://github.com/flexiwannetworks)** — Open-source SD-WAN controller and edge—WireGuard-based overlay networking with a self-hosted controller (free signup required); used in OpenSASE-Lab for SD-WAN between branch sites.
- **Many community WireGuard + reverse-proxy tunnel projects** — Lightweight self-hosted alternatives for specific use cases, though maturity varies widely.

**Frameworks for building custom systems**: Combine **Teleport** or **OpenZiti** for identity-aware access, **cloudflared** for outbound-only tunnels to a global network, **Headscale** for self-hosted WireGuard mesh, and **Pomerium** or **Authelia** for HTTP forward-auth. Use **OpenSASE-Lab** (FlexiWAN + OpenZiti + Suricata + Wazuh) as a reproducible reference for a full SASE lab with SD-WAN, ZTNA, IPS, and SIEM.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Connectors are outbound-only by design**: Zscaler App Connectors and Cloudflare Tunnel both require only outbound connections—no inbound firewall rules, no public IP. Twingate requires outbound port 443 and TCP 30000–31000. This is the defining security property: no inbound attack surface.
- **Official ZTNA connectors vs. open-source tunnels are distinct layers**: Zscaler, Twingate, Cisco, and Netskope connectors are managed agents that connect to a commercial ZTNA cloud. Teleport, cloudflared, and OpenZiti are open-source components you operate yourself—they provide the tunnel and identity layer, but not the managed global PoP network or zero-touch provisioning.
- **Protocol and port limitations matter**: Zscaler App Connector is TCP-focused, not raw UDP. Twingate requires specific outbound ports. Cisco Secure Access does not fall back to network tunnels when a connector group is reachable but a request fails. Verify requirements before committing.
- **Self-hosted open-source connectors require operational ownership**: You manage the tunnel server, identity provider, certificates, and high availability. OpenSASE-Lab is a lab, not a production platform—FlexiWAN requires a free account signup for the self-hosted controller.

---

**Made for security architects, platform engineers, and network teams evaluating Zero Trust App Connector and outbound-only tunnel infrastructure.**  
Let's make zero trust connectivity more open, outbound-aware, and honestly scoped.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Trust-App-Connector&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Trust-App-Connector&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Zero Trust App Connector**! If this curated list helped you evaluate ZTNA connectors or self-hosted outbound tunnels, please **star, fork, and share** this repository with your team.

[![Buy Me A Coffee / Sponsor](https://img.shields.io/badge/Sponsor-ishandutta2007-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)
