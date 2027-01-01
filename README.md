<p align="center">
  <img src="assets/banner.svg" alt="Awesome-Zero-Trust-App-Connector" width="100%" />
</p>

# Awesome-Zero-Trust-App-Connector

## Awesome-Zero-Trust-App-Connector

## Top Zero Trust App Connector Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Outbound-Only Tunnels, Reverse Proxies & Self-Hosted Connector Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust App Connectors**. These tools are the last mile of ZTNA—lightweight agents deployed inside private networks that establish outbound-only connections to a Zero Trust cloud, publishing internal applications without opening inbound firewall ports or exposing a public IP.

**Examples** include Zscaler App Connector, Cloudflare Tunnel, Twingate Connector, Tailscale Subnet Router, Cisco Secure Access Resource Connector, Netskope Private Access Publisher, Appgate SDP Connector, Axis Secure Remote Access, Teleport, and their open-source equivalents (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted tunnels, reverse proxies, and identity-aware access — ideal for platform teams, homelab operators, and developers building vendor-neutral zero-trust connectivity without per-user SaaS pricing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Zscaler App Connector](https://www.zscaler.com/)**  
  Outbound-only tunnel from internal networks to the ZPA cloud; deployed as a lightweight Linux service (2 vCPU, 4GB RAM minimum) that creates encrypted tunnels without inbound ports. At least two connectors per data center for HA; TCP-focused, not raw UDP .

- **[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)**  
  Outbound-only daemon (`cloudflared`) connecting origins to Cloudflare's global network; a tunnel is a persistent UUID-identified object, and multiple connectors can run within the same tunnel, each sending traffic to the nearest data center. Block all inbound traffic—only outbound connections needed .

- **[Twingate Connector](https://www.twingate.com/)**  
  Outbound-only connector deployed via Linux systemd or OCI container; requires only outbound internet access on port 443 (HTTPS) and TCP 30000–31000 (Relay). Deploy at least two Connectors per Remote Network for HA and automatic load-balancing—a single connector can reach any resource in its network .

- **[Tailscale Subnet Router](https://tailscale.com/)**  
  Device running Tailscale that advertises a local subnet to your tailnet—gives remote access to devices that cannot run Tailscale (cameras, printers, switches) without installing anything on each device. Routes must be approved in the admin console; use the policy file to restrict which devices can reach the subnet .

- **[Cisco Secure Access Resource Connector](https://www.cisco.com/)**  
  Virtual machine instances deployed in groups inside your network for Zero Trust Access connectivity to private resources. Connectors require only outbound connections—no inbound rules. If both connector and network tunnel are configured, traffic does not fall back to the tunnel when a connector group is reachable but the request fails .

- **[Netskope Private Access Publisher](https://docs.netskope.com/)**  
  Publisher deployed in your network for NPA, establishing outbound-only connections to NewEdge. Artifact downloads from `npa-repository.netskope.com` and `npa-docker.netskope.com` require outbound TCP 443—exclude both endpoints from TLS inspection or updates will fail .

- **[Appgate SDP Connector](https://www.appgate.com/)**  
  Connector Client deployed to protect remote networks and under-protected devices; a VPNd process on each Gateway handles traffic from each Connector Client, with resource groups defining which local resources are routable. Supports Source NAT or Destination NAT for overlapping IP ranges .

- **[Axis Secure Remote Access](https://www.axis.com/)**  
  Peer-to-peer or relayed connection between client and camera using an external broker for mutual discovery; end-to-end AES 256 with TLS 1.2—data is only decrypted at client and camera. Available with AXIS Companion 3.5+ .

## Open-Source GitHub Projects

- **[Teleport](https://github.com/gravitational/teleport)**  
  Open-source identity-aware access proxy with integrated certificate authority; the database service sidecar establishes outgoing persistent reverse SSH tunnels to the proxy—tunnels are how database instances are registered as "online". User connections go from `psql` to proxy, then via reverse SSH tunnel to sidecar, then via mutual TLS to the target database .

- **[cloudflared](https://github.com/cloudflare/cloudflared)**  
  Open-source daemon behind Cloudflare Tunnel—establishes outbound connections between your resources and Cloudflare's global network. A tunnel is a persistent UUID-identified object; multiple connectors can run within the same tunnel. Allow only outbound connections and block all inbound traffic .

- **[OpenZiti](https://github.com/openziti/ziti)**  
  Open-source zero-trust networking fabric (Apache 2.0)—cryptographic identity for every participant, "dark services" that never listen publicly, three deployment models (network, host, embedded SDK), and real-time policy revocation. Used in OpenSASE-Lab for ZTNA—provides mTLS everywhere and identity-based access without exposing public ports .

- **[Headscale](https://github.com/juanfont/headscale)**  
  Self-hosted implementation of the Tailscale control server—enables WireGuard mesh with ACLs without Tailscale's hosted coordination plane. The closest open-source path to a Tailscale-like subnet router deployment .

### Additional Strong Open-Source Options

- **[Pomerium](https://github.com/pomerium/pomerium)** — Identity-aware reverse proxy providing clientless access to internal web apps with per-request OIDC/SAML authorization.
- **[Authelia](https://github.com/authelia/authelia)** — Open-source authentication and authorization server with FIDO2 WebAuthn and OpenID Connect; companion for reverse proxies like Traefik and Caddy.
- **[Yuhaiin](https://pypi.org/project/yuhaiin/)** — Cross-platform networking toolkit with Zero Trust-ready connectivity—enterprise VPN clients, mesh/overlay networks, modern proxies, and traffic policies in one engine. Not a complete ZTNA platform, but provides building blocks for self-hosted connectors.
- **[FlexiWAN](https://github.com/flexiwannetworks)** — Open-source SD-WAN controller and edge—WireGuard-based overlay networking with a self-hosted controller (free signup required); used in OpenSASE-Lab for SD-WAN between branch sites.
- **Many community WireGuard + reverse-proxy tunnel projects** — Lightweight self-hosted alternatives for specific use cases, though maturity varies widely.

**Frameworks for building custom systems**: Combine **Teleport** or **OpenZiti** for identity-aware access, **cloudflared** for outbound-only tunnels to a global network, **Headscale** for self-hosted WireGuard mesh, and **Pomerium** or **Authelia** for HTTP forward-auth. Use **OpenSASE-Lab** (FlexiWAN + OpenZiti + Suricata + Wazuh) as a reproducible reference for a full SASE lab with SD-WAN, ZTNA, IPS, and SIEM.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Connectors are outbound-only by design**: Zscaler App Connectors and Cloudflare Tunnel both require only outbound connections—no inbound firewall rules, no public IP. Twingate requires outbound port 443 and TCP 30000–31000. This is the defining security property: no inbound attack surface.
- **Official ZTNA connectors vs. open-source tunnels are distinct layers**: Zscaler, Twingate, Cisco, and Netskope connectors are managed agents that connect to a commercial ZTNA cloud. Teleport, cloudflared, and OpenZiti are open-source components you operate yourself—they provide the tunnel and identity layer, but not the managed global PoP network or zero-touch provisioning.
- **Protocol and port limitations matter**: Zscaler App Connector is TCP-focused, not raw UDP. Twingate requires specific outbound ports. Cisco Secure Access does not fall back to network tunnels when a connector group is reachable but a request fails. Verify requirements before committing.
- **Self-hosted open-source connectors require operational ownership**: You manage the tunnel server, identity provider, certificates, and high availability. OpenSASE-Lab is a lab, not a production platform—FlexiWAN requires a free account signup for the self-hosted controller.

---

**Made for security architects, platform engineers, and network teams evaluating Zero Trust App Connector and outbound-only tunnel infrastructure.**  
Let's make zero trust connectivity more open, outbound-aware, and honestly scoped.
