# Two-Site Redundant Network with GRE Tunnels, OSPF/EIGRP Redistribution, HSRP and NAT

> **Cisco Packet Tracer Enterprise Networking Project**  
> A comprehensive, high-availability, multi-site network infrastructure design featuring dual GRE tunnels, dynamic routing redistribution, high-availability gateway redundancy, and NAT overload.

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Architecture & Network Topology](#-architecture--network-topology)
- [Key Features & Highlights](#-key-features--highlights)
- [Routing Design & Protocol Structure](#-routing-design--protocol-structure)
- [Full IP Addressing Table](#-full-ip-addressing-table)
- [VLAN Architecture & Gateway Redundancy](#-vlan-architecture--gateway-redundancy)
- [Cabling & Physical Interconnections](#-cabling--physical-interconnections)
- [Project Recommendations & Fixes](#-project-recommendations--fixes)
- [Project Team & Supervision](#-project-team--supervision)

---

## 🎯 Overview

This project presents an enterprise-grade, two-site redundant network design simulated in **Cisco Packet Tracer**. The network interconnects two geographically separated enterprise sites (**Site A** and **Site B**) through a central transit ISP/Backbone router (**R4**). 

The infrastructure is engineered for **zero single points of failure**, utilizing:
- **Redundant Edge Routers** (`R0`-`R3`) and **Core Multilayer Switches** (`Multi0`-`Multi4`).
- **GRE Tunnels** (`Tunnel0`, `Tunnel1`) providing overlay site-to-site connectivity.
- **OSPF & EIGRP Redistribution** for seamless internal and inter-site dynamic routing.
- **HSRP (Hot Standby Router Protocol)** for default gateway resiliency.
- **NAT Overload (PAT)** for internet access control.

---

## 📐 Architecture & Network Topology

                     +------------------------+
                     |      Backbone/ISP      |
                     |           R4           |
                     +-----------+------------+
                                 |
     +-------------------+-------+-------+-------------------+
     | (Se0/3/0)         | (Se0/3/1)     | (Se0/2/0)         | (Se0/2/1)
     v                   v               v                   v
     +-----------+       +-----------+   +-----------+       +-----------+
     |    R0     |       |    R1     |   |    R2     |       |    R3     |  <-- Edge Routers
     +-----+-----+       +-----+-----+   +-----+-----+       +-----+-----+
     |                   |               |                   |
     =[ GRE Tunnel 0: R0 <--> R2 ]====================|=
     ==========[ GRE Tunnel 1: R1 <--> R3 ]+
     |                   |               |                   |
     +-----+-----+       +-----+-----+   +-----+-----+       +-----+-----+
     | Multi0/1/2|       | Multi0/1/2|   | Multi3/4  |       | Multi3/4  |  <-- Core Multilayer Switches
     +-----------+       +-----------+   +-----------+       +-----------+
     |                   |               |                   |
     +-----+-------------------+-----+   +-----+-------------------+-----+
     |  Switches 0-4, 9-11 (Access)  |   |    Access Layer Switches    |  <-- Access Switches
     +-------------------------------+   +-------------------------------+
     SITE A                              SITE B
     (10.0.0.0/8 Space)                 (192.168.0.0/16 Space)


---

## ✨ Key Features & Highlights

- **Dual GRE Tunnels over ISP Backbone:** Site-to-site WAN communication is abstracted away from R4's physical routing via `Tunnel0` (`100.0.0.0/8`) and `Tunnel1` (`200.0.0.0/8`).
- **Hybrid Routing Protocols:** OSPF (Area 0) runs locally inside each site's LAN, while EIGRP (AS 1) routes traffic across the GRE tunnels. Mutual redistribution is configured across edge routers.
- **First Hop Redundancy (HSRP):** Core switches run HSRP (Active/Standby) ensuring transparent failover for host default gateways.
- **DHCP Services & Relay:** Site A runs localized DHCP pools directly on `Multi0`, while Site B is configured with `ip helper-address` for centralized DHCP relay.
- **Port Security & Traffic Isolation:** Access layer switches separate user segments into distinct VLANs (VLANs 2–9 in Site A, VLANs 2–7 in Site B).

---

## ⚙️ Routing Design & Protocol Structure

Each edge router simultaneously executes **OSPF Process 1** for the internal LAN side and **EIGRP AS 1** for inter-site GRE tunneling.

### Edge Router Configuration Matrix

| Router | OSPF Process | EIGRP AS | Router-ID | Active Networks / Redistributed Routes |
| :--- | :--- | :--- | :--- | :--- |
| **R0** | Process 1 (Area 0) | AS 1 | `1.1.1.1` | LAN: `10.0.3.176/29`<br>Tunnel0: `100.0.0.0/8`<br>Redistributes OSPF into EIGRP |
| **R1** | Process 1 (Area 0) | AS 1 | `2.2.2.2` | LAN: `10.0.3.176/29`, `10.0.3.184/29`<br>Tunnel1: `200.0.0.0/8`<br>Redistributes OSPF into EIGRP |
| **R2** | Process 1 (Area 0) | AS 1 | `4.4.4.4` | LAN: `192.168.1.128/29`, `192.168.1.136/29`<br>Tunnel0: `100.0.0.0/8`<br>Redistributes OSPF into EIGRP |
| **R3** | Process 1 (Area 0) | AS 1 | `3.3.3.3` | LAN: `192.168.1.128/29`, `192.168.1.136/29`<br>Tunnel1: `200.0.0.0/8`<br>Redistributes OSPF into EIGRP |

---

## 📊 Full IP Addressing Table

### 1. Edge Routers & WAN Core (`R4`)

| Device | Interface | IP Address | Subnet Mask / Prefix | NAT Role | Connected Peer / Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R0** | Gi0/0 | `10.0.3.178` | `255.255.255.248` (/29) | Inside | Multi0 / Multi2 LAN Segment |
| | Gi0/1 | `10.0.3.188` | `255.255.255.248` (/29) | Inside | Multi0 / Multi1 LAN Segment |
| | Se0/3/0 | `13.0.0.1` | `255.0.0.0` (/8) | Outside | R4 Se0/3/0 |
| | Tunnel0 | `100.0.0.1` | `255.0.0.0` (/8) | - | GRE Peer: R2 (`100.0.0.2`) |
| **R1** | Gi0/0 | `10.0.3.179` | `255.255.255.248` (/29) | Inside | Multi1 / Multi2 LAN Segment |
| | Gi0/1 | `10.0.3.189` | `255.255.255.248` (/29) | Inside | Multi1 / Multi2 LAN Segment |
| | Se0/3/0 | `14.0.0.1` | `255.0.0.0` (/8) | Outside | R4 Se0/3/1 |
| | Tunnel1 | `200.0.0.1` | `255.0.0.0` (/8) | - | GRE Peer: R3 (`200.0.0.2`) |
| **R2** | Gi0/0 | `192.168.1.130` | `255.255.255.248` (/29) | Inside | Multi3 / Multi4 LAN Segment |
| | Gi0/1 | `192.168.1.139` | `255.255.255.248` (/29) | Inside | Multi3 / Multi4 LAN Segment |
| | Se0/3/0 | `15.0.0.1` | `255.0.0.0` (/8) | Outside | R4 Se0/2/0 |
| | Tunnel0 | `100.0.0.2` | `255.0.0.0` (/8) | - | GRE Peer: R0 (`100.0.0.1`) |
| **R3** | Gi0/0 | `192.168.1.132` | `255.255.255.248` (/29) | Inside | Multi3 / Multi4 LAN Segment |
| | Gi0/1 | `192.168.1.140` | `255.255.255.248` (/29) | Inside | Multi3 / Multi4 LAN Segment |
| | Se0/3/0 | `16.0.0.1` | `255.0.0.0` (/8) | Outside | R4 Se0/2/1 |
| | Tunnel1 | `200.0.0.2` | `255.0.0.0` (/8) | - | GRE Peer: R1 (`200.0.0.1`) |
| **R4** | Se0/3/0 | `13.0.0.2` | `255.0.0.0` (/8) | Backbone | DCE Clock Rate: 2,000,000 (R0) |
| | Se0/3/1 | `14.0.0.2` | `255.0.0.0` (/8) | Backbone | DCE Clock Rate: 2,000,000 (R1) |
| | Se0/2/0 | `15.0.0.2` | `255.0.0.0` (/8) | Backbone | DCE Clock Rate: 2,000,000 (R2) |
| | Se0/2/1 | `16.0.0.2` | `255.0.0.0` (/8) | Backbone | DCE Clock Rate: 2,000,000 (R3) |

---

## 🏛️ VLAN Architecture & Gateway Redundancy

### Site A Virtual Switched Interfaces (SVIs)

| VLAN | Network Subnet | Multi0 IP (Active) | Multi1 IP (Standby) | Multi2 IP (Standby) | Virtual Gateway (VIP) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **2** | `10.0.0.0/24` | `10.0.0.1` | `10.0.0.2` | `10.0.0.3` | `10.0.0.4` |
| **3** | `10.0.1.0/24` | `10.0.1.1` | `10.0.1.2` | `10.0.1.3` | `10.0.1.4` |
| **4** | `10.0.2.0/24` | `10.0.2.1` | `10.0.2.2` | `10.0.2.3` | `10.0.2.4` |
| **5** | `10.0.3.0/26` | `10.0.3.1` | `10.0.3.2` | `10.0.3.3` | `10.0.3.4` |
| **6** | `10.0.3.64/27` | `10.0.3.65` | `10.0.3.66` | `10.0.3.67` | `10.0.3.68` |
| **7** | `10.0.3.96/27` | `10.0.3.97` | `10.0.3.98` | `10.0.3.99` | `10.0.3.100` |
| **8** | `10.0.3.128/27` | `10.0.3.129` | `10.0.3.130` | `10.0.3.131` | `10.0.3.132` |
| **9** | `10.0.3.160/29` | `10.0.3.161` | `10.0.3.162` | `10.0.3.163` | `10.0.3.164` |

### Site B Virtual Switched Interfaces (SVIs)

| VLAN | Network Subnet | Multi3 IP (Active) | Multi4 IP (Standby) | Virtual Gateway (VIP) | DHCP Helper Address |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **2** | `192.168.0.0/24` | `192.168.0.1` | `192.168.0.2` | `192.168.0.3` | `192.168.1.124` |
| **3** | `192.168.1.0/26` | `192.168.1.1` | `192.168.1.2` | `192.168.1.3` | `192.168.1.124` |
| **4** | `192.168.1.64/27` | `192.168.1.65` | `192.168.1.66` | `192.168.1.67` | `192.168.1.124` |
| **5** | `192.168.1.96/28` | `192.168.1.97` | `192.168.1.98` | `192.168.1.99` | `192.168.1.124` |
| **6** | `192.168.1.112/29` | `192.168.1.113` | `192.168.1.114` | `192.168.1.115` | `192.168.1.124` |
| **7** | `192.168.1.120/29` | `192.168.1.121` | `192.168.1.122` | `192.168.1.123` | `192.168.1.124` |

---

## 🔌 Cabling & Physical Interconnections

- **WAN Serial Links:** Fast Serial DTE/DCE copper cabling running at `2,000,000` clock rate from R4.
- **Distribution Uplinks:** Straight-through copper cables connecting Edge Router Gig ports to Core Multilayer Switch FastEthernet ports (`Fa0/4` - `Fa0/7`).
- **Access Trunks:** 802.1Q dot1q trunks enabled across Core Switches and Access Switches (`Switch0`–`Switch11`).

---

## 🛠️ Project Recommendations & Fixes

1. **OSPF Router-ID Duplicate Fix:**
   - Currently, `Multi1` reuses `R2`'s ID (`4.4.4.4`), `Multi2` reuses `R3`'s ID (`3.3.3.3`), `Multi3` reuses `R1`'s ID (`2.2.2.2`), and `Multi4` reuses `R0`'s ID (`1.1.1.1`).
   - *Fix:* Reassign unique IDs to all Core Switches (e.g., `Multi0`: `10.1.1.1`, `Multi1`: `10.1.1.2`, etc.).
2. **Typo in R0 OSPF Network Statement:**
   - `R0` advertises `10.0.3.144/29` which does not match its physical interface.
   - *Fix:* Correct network statement to `10.0.3.184/29`.
3. **Unconfigured Access Switches:**
   - `Switch5`, `Switch6`, `Switch7`, and `Switch8` have all ports assigned to shutdown VLAN 1.
   - *Fix:* Assign active user VLANs to access ports on these switches.

---

## 👥 Project Team & Supervision

### 🎓 Project Team
- **Team Member 1:** [JANA AHMED]
- **Team Member 2:** [NOHA EMAD]
- **Team Member 3:** [NADA KHALED]
- **Team Member 4:** [HAIDY HANY]

### 👨‍🏫 Project Supervisor
- **Prepared for / Supervised by:** Eng. Mohamed HelmY
