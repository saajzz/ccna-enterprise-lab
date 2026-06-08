# CCNA Enterprise Network Lab

A multi-site enterprise network built and configured end-to-end in **Cisco Packet Tracer**.  
Covers HQ, Branch A, and Branch B connected via a central ISP — spanning OSPF multi-area routing, HSRP, EtherChannel, VLANs, NAT/PAT, and more.

> Built as part of CCNA certification prep (Cisco Certified Network Associate).

---

## Topology

![Network Topology](Topology.png)

---

## Sites Overview

### 🏢 HQ — `172.16.1.0/16` — OSPF Area 0

| Device | Role | Key Config |
|--------|------|------------|
| R1 (2911) | Edge router / OSPF ABR | NAT/PAT, OSPF Area 0, routes to ISP via S0/0/0 |
| SW1 (3560) | L3 Distribution | HSRP Active (VLANs 10,20,99), STP Root (VLANs 10,20,99), LACP Po1 |
| SW1B (3560) | L3 Distribution | HSRP Active (VLANs 30,40), STP Root (VLANs 30,40), LACP Po1 |
| ASW1 (2960) | Access | VLANs 10,20,30,40 — PAgP Auto |
| ASW2 (2960) | Access | VLAN 99 (Management) — PAgP Desirable |

**HQ VLANs**

| VLAN | Name | Subnet | HSRP Gateway |
|------|------|--------|--------------|
| 10 | Users-A | 172.16.10.0/24 | 172.16.10.1 |
| 20 | Users-B | 172.16.20.0/24 | 172.16.20.1 |
| 30 | Servers | 172.16.30.0/24 | 172.16.30.1 |
| 40 | Voice/Apps | 172.16.40.0/24 | 172.16.40.1 |
| 99 | Management | 172.16.99.0/24 | 172.16.99.1 |
| 999 | Native | — | — |

**Centralized DHCP server:** `172.16.30.10` (HQ Servers VLAN)  
DHCP relay configured on SW1, SW1B, R2, R3 pointing to this server.

---

### 🌐 WAN / ISP — OSPF Area 0 Backbone

| Link | Network | Routers |
|------|---------|---------|
| R1 ↔ ISP | 10.0.0.0/30 | S0/0/0 on both |
| R2 ↔ ISP | 10.0.0.4/30 | S0/0/0 on both |
| R3 ↔ ISP | 10.0.0.8/30 | S0/0/0 on both |

**R1 is the OSPF ABR** — connects HQ (Area 0) to Branch A (Area 10) and Branch B (Area 20) via the ISP backbone.

---

### 🔀 Branch A — `172.16.2.0/16` — OSPF Area 10

| Device | Role | Key Config |
|--------|------|------------|
| R2 (2911) | Edge / ROAS | NAT/PAT, OSPF Area 10, DHCP relay → 172.16.30.10 |
| SW2 (2960) | Access | Trunk to R2 on Gi0/1 |

**Branch A VLANs**

| VLAN | Subnet | Gateway (R2 subif) |
|------|--------|--------------------|
| 10 (MGMT) | 172.16.110.0/24 | 172.16.110.1 |
| 20 (Staff) | 172.16.120.0/24 | 172.16.120.1 |

---

### 🔀 Branch B — `172.16.3.0/16` — OSPF Area 20

| Device | Role | Key Config |
|--------|------|------------|
| R3 (2911) | Edge / ROAS | NAT/PAT, OSPF Area 20, DHCP relay → 172.16.30.10 |
| SW3 (2960) | Access | Port security: sticky MAC, violation restrict |

**Branch B VLANs**

| VLAN | Subnet | Gateway (R3 subif) |
|------|--------|--------------------|
| 10 (Staff) | 172.16.210.0/24 | 172.16.210.1 |
| 99 (Admin) | 172.16.199.0/24 | 172.16.199.1 |

---

## Protocols & Features

| Category | Protocol / Feature | Where |
|----------|-------------------|-------|
| Routing | OSPF Multi-Area (0, 10, 20) | R1 (ABR), R2, R3, ISP |
| Redundancy | HSRP | SW1, SW1B (all VLANs) |
| Switching | PVST+ (STP) | SW1 root VLANs 10,20,99 / SW1B root VLANs 30,40 |
| Link Aggregation | LACP (802.3ad) | SW1 ↔ SW1B (Po1) |
| Link Aggregation | PAgP | ASW1 (Auto), ASW2 (Desirable) |
| Internet | NAT/PAT (overload) | R1, R2, R3 |
| IP Automation | DHCP relay | SW1, SW1B, R2, R3 |
| VLAN | 802.1Q trunking | All trunk links, Native VLAN 999 |
| Inter-VLAN | SVIs | SW1, SW1B |
| Inter-VLAN | Router-on-a-Stick | R2 (Branch A), R3 (Branch B) |
| Management | SSH v2 | SW1, SW1B |
| Security | Port security (sticky MAC) | SW3 (Branch B) |

---

## Key Design Decisions

- **STP + HSRP alignment** — SW1 is STP root *and* HSRP active for VLANs 10/20/99; SW1B for 30/40. Keeps traffic paths consistent at L2 and L3.
- **Dual uplinks from SW1/SW1B to R1** — provides redundant default gateways. Both switches have static defaults pointing to both R1 interfaces.
- **Centralized DHCP** — single server at HQ (172.16.30.10) serves all sites via ip helper-address. Keeps address management in one place.
- **NAT at each site** — branches do local PAT for internet breakout; HQ does the same via R1. Keeps WAN addressing clean (10.0.0.0/30 links only).
- **PAgP auto/desirable on access switches** — ASW2 uses desirable to actively negotiate; ASW1 uses auto (passive). Both form channel with SW1/SW1B.
- **Port security on SW3** — sticky MAC with restrict violation; Branch B has stricter access control since it's a smaller, more controlled site.

---

## Repo Structure

```
ccna-enterprise-lab/
├── README.md
├── topology.png          ← network diagram
├── topology.pkt          ← Cisco Packet Tracer file
└── configs/
    ├── R1.txt
    ├── R2.txt
    ├── R3.txt
    ├── ISP.txt
    ├── SW1.txt
    ├── SW1B.txt
    ├── ASW1.txt
    ├── ASW2.txt
    ├── SW2.txt
    └── SW3.txt
```

---

## How to Use

1. Open `topology.pkt` in **Cisco Packet Tracer 8.x or later**
2. All devices are pre-configured — use `enable` → `show` commands to explore
3. Test end-to-end: ping from PC-HR (172.16.10.x) to PC-B1 (172.16.210.x) — should traverse OSPF multi-area

---

## Tools Used

- Cisco Packet Tracer 8.x
- Jeremy's IT Lab (CCNA course)
- Boson NetSim (practice)

---

## Author

**Mohamed Saajith**  

CCNA Certified · Final Year BE Cybersecurity · SRM Valliammai Engineering College  

[LinkedIn] https://www.linkedin.com/in/mohamed-saajith-6544ab145/

[GitHub] https://github.com/saajzz
