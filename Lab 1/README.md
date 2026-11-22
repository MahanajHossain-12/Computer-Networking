# Basic Router Configuration & Layer 3 Diagnostics
A hands-on networking lab built in **Cisco Packet Tracer** demonstrating router initialization, CLI access hardening, IPv4 subnet addressing, and Layer 3 connectivity troubleshooting across a multi-router topology.


![Lab 1.5.2 Basic Router Configuration Lab](lab1.png)
---

## Topology & Addressing Scheme

The network consists of two routers (`R1` and `R2`) connected via a point-to-point WAN link, each serving a separate local area network (`192.168.1.0/24` and `192.168.3.0/24`).

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `FastEthernet0/0` | `192.168.1.1` | `255.255.255.0` | N/A |
| **R1** | `Serial0/0/0` (DCE) | `192.168.2.1` | `255.255.255.0` | N/A |
| **R2** | `FastEthernet0/0` | `192.168.3.1` | `255.255.255.0` | N/A |
| **R2** | `Serial0/0/0` (DTE) | `192.168.2.2` | `255.255.255.0` | N/A |
| **PC1** | NIC | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` |
| **PC2** | NIC | `192.168.3.10` | `255.255.255.0` | `192.168.3.1` |

---

## Key Tasks & Technical Skills

* **Device Initialization & Memory Management:** Wiped existing NVRAM configurations (`erase startup-config`), performed clean system reloads, and committed active RAM configurations to non-volatile memory (`copy running-config startup-config`).
* **Baseline CLI Hardening:** Configured device hostnames, encrypted privileged EXEC access (`enable secret`), secured console and VTY lines, implemented legal warning banners (`banner motd`), and disabled console DNS lookup delays (`no ip domain-lookup`).
* **Interface & Link Configuration:** Selected appropriate physical media (Straight-Through, Crossover, and Serial DCE/DTE), assigned IPv4 addresses, synchronized WAN link timing (`clock rate 64000`), and enabled interfaces (`no shutdown`).
* **Verification & Diagnostics:** Validated Layer 1/Layer 2 interface states (`up/up`) and inspected routing tables using `show ip interface brief`, `show ip route`, and ICMP `ping` tests.

---

## Troubleshooting & Root-Cause Analysis

During end-to-end testing:
* **Local LAN & Point-to-Point WAN Pings Succeeded:** `PC1` successfully reached its default gateway (`192.168.1.1`), `PC2` reached `192.168.3.1`, and `R1` communicated directly with `R2` across `192.168.2.0/24`.
* **Cross-Subnet Pings Intentionally Failed:** Traffic between `PC1` and `PC2` timed out. Inspecting `show ip route` on both routers confirmed that Cisco IOS only populates **directly connected (`C`)** networks by default—demonstrating why **static routes** or a **dynamic routing protocol** (such as OSPF) are required to forward packets between non-adjacent networks.
