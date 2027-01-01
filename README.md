<h1 align="center">BGP/MPLS L3VPN Lab</h1>

<p align="center">
  <strong>Cisco IOS configurations for a two-tenant MPLS Layer 3 VPN provider core.</strong>
</p>

<p align="center">
  Demonstrates OSPF and LDP label switching, per-tenant VRFs, MP-BGP VPNv4 signalling, and end-to-end CE isolation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lab-GNS3%20%2B%20Cisco%20IOS-0F766E" alt="GNS3 and Cisco IOS">
  <img src="https://img.shields.io/badge/Core-OSPF%20%2B%20LDP%20%2B%20MPLS-20201D" alt="OSPF, LDP, and MPLS">
  <img src="https://img.shields.io/badge/VPN-MP--BGP%20VPNv4-20201D" alt="MP-BGP VPNv4">
</p>

<p align="center">
  <a href="#what-it-covers">Coverage</a> Â·
  <a href="#topology">Topology</a> Â·
  <a href="#quick-start">Quick start</a> Â·
  <a href="#verification">Verification</a> Â·
  <a href="#network-labs-series">Series</a>
</p>

> [!WARNING]
> Use only in an isolated, authorized GNS3 topology.

## What it covers

- Blue and red VRFs with distinct route distinguishers and route targets.
- OSPF and LDP across the provider core.
- MP-BGP VPNv4 signalling between PE loopbacks.
- CE configurations for both tenant sites.
- Same-tenant reachability and cross-tenant isolation.

## Topology

```mermaid
flowchart LR
BLUE1["Blue CE"] --- PE1["PE1"] --- P["P\nOSPF + LDP"] --- PE2["PE2"] --- BLUE2["Blue CE"]
RED1["Red CE"] --- PE1
PE2 --- RED2["Red CE"]
PE1 <-. "MP-BGP VPNv4" .-> PE2
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the provider addressing and VRF design.

## Layout

```text
configs/     PE, P and CE Cisco IOS configurations
scripts/     configuration template rendering helpers
docs/        topology and VRF notes
evidence/    selected router and packet summaries
```

## Requirements

- GNS3 with MPLS-capable Cisco IOS routers.
- PE1, P and PE2 provider nodes, plus CE nodes for blue and red sites.

## Quick start

Load `configs/pe1.cfg`, `configs/p.cfg`, and `configs/pe2.cfg` on the provider core. Render a CE configuration for each customer site:

```bash
CE_ADDRESS=10.10.1.100 LAN_ADDRESS=192.168.101.1 PE_ADDRESS=10.10.1.1 \
  python3 scripts/render_config.py configs/ce.cfg.template blue1.cfg
```

Use the corresponding red addressing when rendering red CEs.

## Verification

- Confirm OSPF and LDP neighbours between PE and P routers.
- Confirm the VPNv4 BGP session is established between PE loopbacks.
- Test connectivity between sites in the same VRF.
- Confirm cross-tenant routes and traffic remain isolated.

## Safety

Do not commit credentials, router images, VM disks, captures or local GNS3 project files. See [SECURITY.md](SECURITY.md).

## Network labs series

| Lab | Focus |
| --- | --- |
| [TACACS+ & 802.1X AAA](https://github.com/jorgeflmendes/tacacs-8021x-aaa-lab) | Cisco AAA, TACACS+ command authorization, RADIUS wired 802.1X |
| [Cisco ZBPF Firewall](https://github.com/jorgeflmendes/cisco-zbpf-firewall-dos-lab) | Zone-based stateful firewall policies, NAT overload, flood policing |
| [IPsec & DMVPN](https://github.com/jorgeflmendes/ipsec-dmvpn-security-lab) | IKEv1/IKEv2, RSA/SCEP certificates, DMVPN Phase 3 shortcuts |
| **BGP/MPLS L3VPN** *(this repo)* | OSPF, LDP, VRFs, MP-BGP VPNv4 multi-tenant isolation |
| [Container Networking](https://github.com/jorgeflmendes/docker-network-containers-lab) | Linux IPIP namespaces, 802.1Q macvlan, multicast VXLAN, Docker Swarm |
