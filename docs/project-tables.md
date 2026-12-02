# Four Nations Communication Alliance
## Project Tables

This document contains the consolidated device inventory, IP addressing plan, router interface details, routing strategy, redundancy configuration, network services, acceptance test results, and project file inventory for the Four Nations Communication Alliance network.

---

## Table 1: Network Device Inventory

| Device Category | Device Name | Model | Quantity |
|---|---|---|---:|
| Router | Aeris-Router | Cisco 1841 | 1 |
| Router | Terranova-Router | Cisco 1841 | 1 |
| Router | Pyron-Router | Cisco 1841 | 1 |
| Router | Tundra-R1 | Cisco 1841 | 1 |
| Router | Tundra-R2 | Cisco 1841 | 1 |
| Router | Umbra-Router | Cisco 1841 | 1 |
| Switch | Aeris-Switch | Catalyst 2960-24TT | 1 |
| Switch | Terranova-Switch | Catalyst 2960-24TT | 1 |
| Switch | Pyron-Switch | Catalyst 2960-24TT | 1 |
| Switch | Tundra-Switch | Catalyst 2960-24TT | 1 |
| Switch | Umbra-Switch | Catalyst 2960-24TT | 1 |
| Server | Aeris-WebDNS | Server-PT | 1 |
| Server | Pyron-DHCP | Server-PT | 1 |
| Server | Pyron-Mail | Server-PT | 1 |
| Server | Terranova-DHCP | Server-PT | 1 |
| Server | Terranova-Mail | Server-PT | 1 |
| **Total** | **Routers, switches and servers** | | **16** |

*Note: End-user PCs and other client devices are not included in this inventory total.*

---

## Table 2: LAN IP Addressing Plan

The private address space `192.168.0.0/19` was divided into subnetworks using Variable Length Subnet Masking (VLSM).

| Nation | Network Address | Subnet Mask | CIDR | Default Gateway |
|---|---|---|---|---|
| Aeris | `192.168.0.0` | `255.255.248.0` | `/21` | `192.168.0.1` |
| Terranova | `192.168.8.0` | `255.255.248.0` | `/21` | `192.168.8.1` |
| Pyron | `192.168.16.0` | `255.255.252.0` | `/22` | `192.168.16.1` |
| Tundra | `192.168.20.0` | `255.255.254.0` | `/23` | `192.168.20.3` (HSRP VIP) |
| Umbra | `192.168.22.0` | `255.255.255.192` | `/26` | `192.168.22.1` |

**Parent Network:** `192.168.0.0/19`

---

## Table 3: WAN and Transit Link Addressing

| Link | Network Address | Subnet Mask | Device A | Device A IP | Device B | Device B IP |
|---|---|---|---|---|---|---|
| Aeris–Pyron | `192.168.22.64/30` | `255.255.255.252` | Aeris-Router | `192.168.22.65` | Pyron-Router | `192.168.22.66` |
| Pyron–Tundra-R1 | `192.168.22.68/30` | `255.255.255.252` | Pyron-Router | `192.168.22.69` | Tundra-R1 | `192.168.22.70` |
| Pyron–Tundra-R2 | `192.168.22.72/30` | `255.255.255.252` | Pyron-Router | `192.168.22.73` | Tundra-R2 | `192.168.22.74` |
| Tundra-R1–Terranova | `192.168.22.76/30` | `255.255.255.252` | Tundra-R1 | `192.168.22.77` | Terranova-Router | `192.168.22.78` |
| Tundra-R2–Terranova | `192.168.22.80/30` | `255.255.255.252` | Tundra-R2 | `192.168.22.81` | Terranova-Router | `192.168.22.82` |
| Terranova–Umbra | `192.168.22.84/30` | `255.255.255.252` | Terranova-Router | `192.168.22.85` | Umbra-Router | `192.168.22.86` |
| Terranova–Pyron | `192.168.22.88/30` | `255.255.255.252` | Terranova-Router | `192.168.22.89` | Pyron-Router | `192.168.22.90` |
| Aeris–Tundra-R1 | `192.168.22.92/30` | `255.255.255.252` | Aeris-Router | `192.168.22.93` | Tundra-R1 | `192.168.22.94` |

---

## Table 4: Router Interface Addressing

| Router | Connected Network / Link | Interface IP Address | Purpose |
|---|---|---|---|
| Aeris-Router | Aeris LAN | `192.168.0.1` | LAN gateway |
| Aeris-Router | Aeris–Pyron | `192.168.22.65` | WAN connection |
| Aeris-Router | Aeris–Tundra-R1 | `192.168.22.93` | Redundant WAN path |
| Pyron-Router | Pyron LAN | `192.168.16.1` | LAN gateway |
| Pyron-Router | Aeris–Pyron | `192.168.22.66` | WAN connection |
| Pyron-Router | Pyron–Tundra-R1 | `192.168.22.69` | WAN connection |
| Pyron-Router | Pyron–Tundra-R2 | `192.168.22.73` | WAN connection |
| Pyron-Router | Terranova–Pyron | `192.168.22.90` | WAN connection |
| Terranova-Router | Terranova LAN | `192.168.8.1` | LAN gateway |
| Terranova-Router | Tundra-R1–Terranova | `192.168.22.78` | WAN connection |
| Terranova-Router | Tundra-R2–Terranova | `192.168.22.82` | WAN connection |
| Terranova-Router | Terranova–Umbra | `192.168.22.85` | WAN connection |
| Terranova-Router | Terranova–Pyron | `192.168.22.89` | WAN connection |
| Tundra-R1 | Tundra LAN | `192.168.20.1` | Physical LAN interface / HSRP |
| Tundra-R1 | Pyron–Tundra-R1 | `192.168.22.70` | WAN connection |
| Tundra-R1 | Tundra-R1–Terranova | `192.168.22.77` | WAN connection |
| Tundra-R1 | Aeris–Tundra-R1 | `192.168.22.94` | WAN connection |
| Tundra-R2 | Tundra LAN | `192.168.20.2` | Physical LAN interface / HSRP |
| Tundra-R2 | Pyron–Tundra-R2 | `192.168.22.74` | WAN connection |
| Tundra-R2 | Tundra-R2–Terranova | `192.168.22.81` | WAN connection |
| Umbra-Router | Umbra LAN | `192.168.22.1` | LAN gateway |
| Umbra-Router | Terranova–Umbra | `192.168.22.86` | WAN connection |

*Note: The Tundra LAN gateway used by client devices is the HSRP virtual IP `192.168.20.3`, rather than either physical router interface address.*

---

## Table 5: Routing Protocol and Static Routing Strategy

| Router | Routing Method | Configuration / Purpose |
|---|---|---|
| Aeris-Router | RIPv2 and floating static route | RIPv2 route preference with administrative distance 20; floating static backup route with administrative distance 25 |
| Pyron-Router | Static routing | Static routes provide connectivity between the connected national networks |
| Terranova-Router | RIPv2 and static routing | Combines dynamic route learning with configured static routes |
| Tundra-R1 | RIPv2 and static routing | Participates in dynamic routing and supports the Tundra redundant gateway |
| Tundra-R2 | RIPv2 and static routing | Participates in dynamic routing and provides the backup Tundra gateway |
| Umbra-Router | Static routing | Static routes provide connectivity between Umbra and the other national networks |

**RIPv2 parameters:**
- Routing protocol: RIPv2 (version 2).
- Automatic route summarization: Disabled using `no auto-summary`.
- Aeris primary RIP route administrative distance: 20.
- Aeris floating static backup route administrative distance: 25.
- Pyron-Router and Umbra-Router use static routing.
- Static routes and RIPv2 are combined on Aeris, Terranova and both Tundra routers.

*Note: The routing methods above describe the implemented design. Refer to the individual router configuration backups for the exact route statements and next-hop addresses.*

---

## Table 6: HSRP Redundancy Configuration

| Parameter | Tundra-R1 | Tundra-R2 |
|---|---|---|
| Router Model | Cisco 1841 | Cisco 1841 |
| LAN Interface IP | `192.168.20.1` | `192.168.20.2` |
| HSRP Group | 1 | 1 |
| Virtual IP Address | `192.168.20.3` | `192.168.20.3` |
| Priority | 110 | 100 |
| Preemption | Enabled | Enabled |
| Normal Operating State | Active | Standby |
| Role During R1 Failure | Offline | Active |
| Role After R1 Recovery | Active | Standby |

**HSRP verification summary:**

| Test Scenario | Expected Result | Observed Result |
|---|---|---|
| Normal operation | R1 Active, R2 Standby | Successful |
| Tundra-R1 shutdown | R2 becomes Active | Successful |
| Tundra-R1 recovery | R1 becomes Active again | Successful |
| Tundra-R2 shutdown | R1 remains Active | Successful |
| Tundra-R2 recovery | R2 returns to Standby | Successful |
| Ping to virtual gateway | `192.168.20.3` responds | Successful |

---

## Table 7: Network Services Configuration

### 7.1 Server Inventory

| Server Name | IP Address | Network | Configured Services |
|---|---|---|---|
| Aeris-WebDNS | `192.168.0.10` | Aeris | DNS, HTTP |
| Pyron-DHCP | `192.168.16.20` | Pyron | DHCP |
| Pyron-Mail | `192.168.16.10` | Pyron | SMTP, POP3 |
| Terranova-DHCP | `192.168.8.20` | Terranova | DHCP |
| Terranova-Mail | `192.168.8.10` | Terranova | SMTP, POP3 |

### 7.2 DHCP Relay Configuration

| Router | DHCP Relay Destination | Purpose |
|---|---|---|
| Tundra-R1 | `192.168.8.20` | Forwards DHCP requests toward Terranova DHCP server |
| Tundra-R2 | `192.168.8.20` | Forwards DHCP requests toward Terranova DHCP server |
| Umbra-Router | `192.168.8.20` | Forwards DHCP requests toward Terranova DHCP server |

### 7.3 Representative Client IP Configuration

| Client | IP Address | Subnet Mask | Default Gateway | DNS Server |
|---|---|---|---|---|
| Aeris-PC1 | `192.168.0.100` | `255.255.248.0` | `192.168.0.1` | `192.168.0.10` |
| Terranova-PC1 | `192.168.8.52` | `255.255.248.0` | `192.168.8.1` | `192.168.0.10` |
| Pyron-PC1 | `192.168.16.150` | `255.255.252.0` | `192.168.16.1` | `192.168.0.10` |
| Tundra-PC1 | `192.168.20.53` | `255.255.254.0` | `192.168.20.3` | `192.168.0.10` |
| Umbra-PC1 | `192.168.22.11` | `255.255.255.192` | `192.168.22.1` | `192.168.0.10` |

*Note: These entries represent observed client IP configurations. Successful DHCP configuration was confirmed for representative clients in Terranova, Pyron, Tundra and Umbra. Aeris-PC1's DHCP server field was observed as `0.0.0.0`; therefore, its configuration is not considered a confirmed DHCP lease.*

### 7.4 DNS Records

| Domain Name | Resolved IP Address | Purpose |
|---|---|---|
| `www.aeris-alliance.net` | `192.168.0.10` | Aeris web service |
| `mail.pyron.net` | `192.168.16.10` | Pyron mail server |
| `mail.terranova.net` | `192.168.8.10` | Terranova mail server |
| `pyron.net` | `192.168.16.10` | Pyron mail domain |
| `terranova.net` | `192.168.8.10` | Terranova mail domain |

---

## Table 8: Network Acceptance and Verification Tests

| Test ID | Test Description | Source / Scenario | Expected Result | Observed Result |
|---|---|---|---|---|
| AT-01 | Aeris to Terranova connectivity | Aeris LAN → Terranova LAN | Successful communication | Passed |
| AT-02 | Aeris to Pyron connectivity | Aeris LAN → Pyron LAN | Successful communication | Passed |
| AT-03 | Aeris to Tundra connectivity | Aeris LAN → Tundra LAN | Successful communication | Passed |
| AT-04 | Aeris to Umbra connectivity | Aeris LAN → Umbra LAN | Successful communication | Passed |
| AT-05 | Terranova to Pyron connectivity | Terranova LAN → Pyron LAN | Successful communication | Passed |
| AT-06 | Terranova to Tundra connectivity | Terranova LAN → Tundra LAN | Successful communication | Passed |
| AT-07 | Terranova to Umbra connectivity | Terranova LAN → Umbra LAN | Successful communication | Passed |
| AT-08 | Pyron to Tundra connectivity | Pyron LAN → Tundra LAN | Successful communication | Passed |
| AT-09 | Pyron to Umbra connectivity | Pyron LAN → Umbra LAN | Successful communication | Passed |
| AT-10 | Tundra to Umbra connectivity | Tundra LAN → Umbra LAN | Successful communication | Passed |
| AT-11 | Reverse-direction connectivity | All ten LAN pairs, opposite direction | Successful communication | Passed |
| AT-12 | Umbra traceroute to Aeris server | Umbra → `192.168.0.10` | Reach Aeris server through expected path | Passed |
| AT-13 | Aeris primary route verification | Aeris-Router routing table | RIP route via `192.168.22.94`, AD 20 | Passed |
| AT-14 | Aeris backup route verification | Primary path disabled | Floating static route via `192.168.22.66`, AD 25 | Passed |
| AT-15 | RIP route restoration | Primary path restored | RIP route becomes preferred again | Passed |
| AT-16 | HSRP normal state | Tundra-R1 and Tundra-R2 | R1 Active, R2 Standby | Passed |
| AT-17 | HSRP failover | Tundra-R1 shutdown | R2 becomes Active | Passed |
| AT-18 | HSRP recovery | Tundra-R1 restored | R1 Active, R2 Standby | Passed |
| AT-19 | HSRP backup router shutdown | Tundra-R2 shutdown | R1 remains Active | Passed |
| AT-20 | HSRP backup router recovery | Tundra-R2 restored | R2 returns to Standby | Passed |
| AT-21 | HSRP virtual gateway test | Tundra client → `192.168.20.3` | Gateway responds successfully | Passed |
| AT-22 | DNS resolution | Client resolves `www.aeris-alliance.net` | Resolves to `192.168.0.10` | Passed |
| AT-23 | HTTP access | Pyron-PC1 accesses Aeris web server | Web page loads successfully | Passed |
| AT-24 | Email delivery | Pyron → Terranova | Email delivered successfully | Passed |
| AT-25 | Email reply | Terranova → Pyron | Reply delivered successfully | Passed |
| AT-26 | Saved project reopening | Close and reopen Packet Tracer project | Configuration remains functional | Passed |
| AT-27 | Post-reopen gateway test | Tundra client → `192.168.20.3` | 4/4 successful replies | Passed |
| AT-28 | Post-reopen inter-nation test | Client → `192.168.16.150` | 4/4 successful replies | Passed |
| AT-29 | Post-reopen DNS connectivity | Client → `www.aeris-alliance.net` | Correct DNS resolution and successful ping | Passed |

**Acceptance test summary:**
- Ten unique pairs of national LANs were tested in both directions.
- All 20 directional inter-nation connectivity tests succeeded.
- Routing, floating static backup, and route restoration were verified.
- HSRP active/standby operation and failover were verified.
- DNS, HTTP, and bidirectional email communication were tested successfully.
- The saved Packet Tracer project was reopened and tested again.

---

## Table 9: Project Configuration and File Inventory

### 9.1 Router Configuration Backups

| Router | Configuration Backup | Status |
|---|---|---|
| Aeris-Router | `Aeris-Router.cfg` | Exported |
| Terranova-Router | `Terranova-Router.cfg` | Exported |
| Pyron-Router | `Pyron-Router.cfg` | Exported |
| Tundra-R1 | `Tundra-R1.cfg` | Exported |
| Tundra-R2 | `Tundra-R2.cfg` | Exported |
| Umbra-Router | `Umbra-Router.cfg` | Exported |

### 9.2 Project File Inventory

| File / Directory | Description |
|---|---|
| `src/Four_Nations_Alliance_Final.pkt` | Main Cisco Packet Tracer project |
| `src/configs/` | Router configuration backup files |
| `docs/project.md` | Main project documentation |
| `docs/project-tables.md` | Consolidated project tables |
| `docs/addressing-table.md` | IP addressing documentation |
| `docs/figures/` | Project topology and technical figures |
| `docs/project-report.tex` | LaTeX project report |
| `tests/verification.md` | Network verification and acceptance test records |
| `examples/` | Configuration examples and useful commands |
| `evidence/` | Supporting verification screenshots |
| `README.md` | Repository overview and instructions |
| `requirements.txt` | Dependency information |

---

## Notes

1. The network was implemented and tested in Cisco Packet Tracer.
2. Router configuration backups are stored separately under `src/configs/`.
3. The VLSM allocation tree is maintained as a separate project figure and can be added to `docs/figures/`.
4. Acceptance test results represent the tests performed and confirmed during project verification.
5. The tables document the implemented design and observed results; they should not be interpreted as proof of untested configurations.