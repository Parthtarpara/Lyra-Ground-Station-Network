# Lyra Ground Station & Space Research Campus — Enterprise Network

**Course:** Computer Networks (`3CS201CC24`), Odd Semester 2026–27 — Nirma University  
**Assignment:** Innovative Assignment, Question 3  
**Topology File:** `LGS_Network.pkt` (Cisco Packet Tracer 8.x)  
**Address Block:** `23.7.0.0/16` · **Domain:** `lyra.local`

A multi-site enterprise network designed and simulated in Cisco Packet Tracer for the **Lyra Ground Station & Space Research Campus (LGS)**. It connects three sites over a redundant serial WAN triangle using OSPF Area 0, segments users and equipment into VLANs with inter-VLAN routing, provides centralized network services, and enforces access control and port security.

---

## Network Topology

![Logical Network Topology](screenshots/topology.png)

### Sites

| Site | Summary Block | Key Devices |
| --- | --- | --- |
| **Mission Control Centre (MCC)** | `23.7.0.0/22` | `R-MCC`, `CORE-MCC` (L3), `SW-MCC-1`, `SW-MCC-2`, `SW-SRV`, `AP-VISITOR`, 6 servers |
| **Antenna Site (ANT)** | `23.7.4.0/23` | `R-ANT`, `SW-ANT`, `AP-FIELD` |
| **Research & Training Campus (RES)** | `23.7.6.0/24` | `R-RES`, `SW-RES` |

---

## VLSM Addressing & VLAN Plan

![VLSM Address Allocation](screenshots/vlsm-allocation.png)

### VLANs & Subnets

| Site | VLAN | Name | Subnet | Gateway | Routing Method |
| --- | --- | --- | --- | --- | --- |
| MCC | 10 | `MISSION-OPS` | `23.7.2.0/26` | `23.7.2.1` | `CORE-MCC` SVI |
| MCC | 20 | `SCIENCE-DATA` | `23.7.1.128/25` | `23.7.1.129` | `CORE-MCC` SVI |
| MCC | 30 | `TTC` | `23.7.2.64/27` | `23.7.2.65` | `CORE-MCC` SVI |
| MCC | 40 | `ADMIN` | `23.7.2.96/27` | `23.7.2.97` | `CORE-MCC` SVI |
| MCC | 50 | `ENGINEERING` | `23.7.1.0/25` | `23.7.1.1` | `CORE-MCC` SVI |
| MCC | 60 | `VISITOR-WIFI` | `23.7.0.0/24` | `23.7.0.1` | `CORE-MCC` SVI + ACL |
| MCC | 90 | `SERVERS` | `23.7.2.128/28` | `23.7.2.129` | `CORE-MCC` SVI |
| MCC | 99 | `MGMT` | `23.7.2.144/28` | `23.7.2.145` | `CORE-MCC` SVI |
| ANT | 70 | `FIELD-WIFI` | `23.7.4.0/25` | `23.7.4.1` | `R-ANT` Router-on-a-Stick |
| ANT | 80 | `ANTENNA-CONTROL` | `23.7.4.128/26` | `23.7.4.129` | `R-ANT` Router-on-a-Stick |
| ANT | 85 | `RF-EQUIPMENT` | `23.7.4.192/27` | `23.7.4.193` | `R-ANT` Router-on-a-Stick |
| ANT | 99 | `MGMT-ANT` | `23.7.4.224/28` | `23.7.4.225` | `R-ANT` Router-on-a-Stick |
| RES | 100 | `RESEARCH-LABS` | `23.7.6.0/26` | `23.7.6.1` | `R-RES` Router-on-a-Stick |
| RES | 110 | `TRAINING` | `23.7.6.64/27` | `23.7.6.65` | `R-RES` Router-on-a-Stick |
| RES | 99 | `MGMT-RES` | `23.7.6.96/28` | `23.7.6.97` | `R-RES` Router-on-a-Stick |
| All | 999 | `BLACKHOLE` | — | — | Native VLAN / unused ports |

### Point-to-Point Links (`23.7.255.0/24`)

| Link | Subnet | Endpoints | Notes |
| --- | --- | --- | --- |
| `R-MCC` S0/0/0 ↔ `R-ANT` S0/0/0 | `23.7.255.0/30` | `.1` ↔ `.2` | Serial WAN (`R-MCC` DCE, 64 kbps) |
| `R-MCC` S0/0/1 ↔ `R-RES` S0/0/0 | `23.7.255.4/30` | `.5` ↔ `.6` | Serial WAN (`R-MCC` DCE, 64 kbps) |
| `R-ANT` S0/0/1 ↔ `R-RES` S0/0/1 | `23.7.255.8/30` | `.9` ↔ `.10` | Serial WAN (`R-ANT` DCE, 64 kbps) |
| `R-MCC` G0/0 ↔ `CORE-MCC` G1/0/1 | `23.7.255.12/30` | `.13` ↔ `.14` | Routed Gigabit transit link |

---

## Centralized Services (VLAN 90)

| Hostname | IP Address | Services |
| --- | --- | --- |
| `SRV-DNS` | `23.7.2.130` | DNS (`lyra.local`), NTP |
| `SRV-DHCP` | `23.7.2.131` | DHCP (relayed via `ip helper-address`), Syslog |
| `SRV-DASH` | `23.7.2.132` | HTTP / HTTPS pass-schedule dashboard |
| `SRV-FTP` | `23.7.2.133` | FTP telemetry archive |
| `SRV-MAIL` | `23.7.2.134` | Email (SMTP, POP3) |
| `SRV-AAA` | `23.7.2.135` | RADIUS (port 1645) |

---

## Routing & Failover

All three site routers (`R-MCC` `1.1.1.1`, `R-ANT` `2.2.2.2`, `R-RES` `3.3.3.3`) and `CORE-MCC` (`4.4.4.4`) run **OSPF Process 1, Area 0**.

![OSPF Failover Path](screenshots/ospf-failover.png)

- **Normal path (`R-ANT` → `SRV-DASH`):** `R-ANT` → `R-MCC` → `CORE-MCC` → VLAN 90 (cost `64 + 1 + 1 = 66`).
- **Failover path (if `R-MCC` ↔ `R-ANT` fails):** `R-ANT` → `R-RES` → `R-MCC` → `CORE-MCC` → VLAN 90 (cost `64 + 64 + 1 + 1 = 130`).

---

## Wireless & Security

- **Wireless:**
  - `AP-VISITOR` (VLAN 60): SSID `Lyra-Visitor`, WPA2-PSK (AES).
  - `AP-FIELD` (VLAN 70): SSID `Lyra-Field`, WPA2-PSK (AES) (WPA2-Enterprise/RADIUS optional).
- **Visitor isolation (`VISITOR-WIFI` ACL on `CORE-MCC`):** Permits DHCP, DNS, and HTTP/HTTPS/ICMP to `SRV-DASH` only; blocks all other `23.7.0.0/16` destinations.
- **Management access (`ACL 10`):** Restricts SSH v2 access to VLAN 50 (`ENGINEERING`) and the three `MGMT` subnets (VLAN 99).
- **Layer 2 hardening:** Port security (max 1 sticky MAC, violation shutdown) + BPDU Guard on Mission Ops, TT&C, and Antenna Control ports; native VLAN `999` on all trunks; unused ports placed in VLAN `999` and shut down.

---

## Repository Structure

```text
.
├── LGS_Network.pkt              # Main Cisco Packet Tracer topology
├── configs/                     # Plaintext IOS running/startup configurations
│   ├── CORE-MCC.cfg
│   ├── R-ANT.cfg
│   ├── R-MCC.cfg
│   ├── R-RES.cfg
│   ├── SW-ANT.cfg
│   ├── SW-MCC-1.cfg
│   ├── SW-MCC-2.cfg
│   ├── SW-RES.cfg
│   ├── SW-SRV.cfg
│   └── addons/                  # Optional NAT/ISP, RADIUS, and DHCP snooping configs
│       ├── R-ISP.cfg
│       ├── R-MCC-nat.cfg
│       ├── SW-MCC-1-dhcp-snooping.cfg
│       └── aaa-radius.cfg
├── screenshots/                 # Diagrams and Packet Tracer verification captures
│   ├── topology.png
│   ├── vlsm-allocation.png
│   ├── ospf-failover.png
│   └── README.md
├── .gitignore
└── README.md
```

## How to Open

1. Open **Cisco Packet Tracer 8.x**.
2. Go to **File → Open** and select `LGS_Network.pkt`.
3. Wait ~30–40 seconds for STP and OSPF adjacencies to converge (or click **Fast Forward Time**).
4. Optional quick checks:
   - `show ip ospf neighbor` on `R-MCC` (neighbors `2.2.2.2`, `3.3.3.3`, `4.4.4.4` in `FULL`).
   - `show interfaces trunk` and `show vlan brief` on switches.
   - From a host PC, browse `http://dash.lyra.local`, test `nslookup dash.lyra.local`, `ftp telemetry.lyra.local`, and email via `mail.lyra.local`.
