# Project Documentation

## Project purpose

The Four Nations Communication Alliance project demonstrates the design, implementation and verification of a multi-network communication environment using Cisco Packet Tracer.

The network connects five national networks: Aeris, Terranova, Pyron, Tundra and Umbra. Each nation operates its own LAN, while interconnected routers and WAN links provide communication between the networks.

The project focuses on IP addressing using Variable Length Subnet Masking (VLSM), dynamic and static routing, gateway redundancy using Hot Standby Router Protocol (HSRP), and the implementation of essential network services.

## Team contributions

The project was completed by three team members as part of **CSE421 — Computer Networks** at **BRAC University**.

| Team member | Primary responsibility |
|---|---|
| Arrafy Prappo | Network topology and IP addressing |
| Faiyaz Islam | DHCP and routing configuration |
| MD. Shawon Hossain | Network services, technical report and diagrams |

The responsibilities represent the primary assigned contributions and are not necessarily an exhaustive record of every individual task.

## Network overview

The simulated environment contains five national LANs interconnected through eight point-to-point WAN or transit links.

| Nation | LAN network | Subnet |
|---|---|---|
| Aeris | `192.168.0.0` | `/21` |
| Terranova | `192.168.8.0` | `/21` |
| Pyron | `192.168.16.0` | `/22` |
| Tundra | `192.168.20.0` | `/23` |
| Umbra | `192.168.22.0` | `/26` |

The parent address block is `192.168.0.0/19`. Point-to-point connections use `/30` subnets.

[View the network topology](figures/fig01-network-topology.png)

## Implementation and configuration

| Project stage | Implementation | Where to find it |
|---|---|---|
| Network design | Five national LANs, router interconnections and WAN topology | `docs/figures/` |
| IP addressing | VLSM-based LAN and WAN subnet allocation | `docs/project-tables.md` |
| Router configuration | Six router configurations and interface addressing | `src/configs/` |
| Dynamic routing | RIPv2 configuration on Aeris, Terranova and Tundra routers | `src/configs/` |
| Static routing | Static routes on Pyron and Umbra, with additional static routes on selected routers | `src/configs/` |
| Gateway redundancy | HSRP group 1 between Tundra-R1 and Tundra-R2 | `src/configs/` and `docs/figures/` |
| Network services | DHCP, DNS, HTTP, SMTP and POP3 | `docs/figures/` |
| Testing and verification | Connectivity, routing, HSRP and service tests | `tests/verification.md` |
| Technical documentation | Project description, addressing, implementation and results | `docs/report.pdf` |

## Routing and redundancy

The project uses RIPv2 and static routing to provide communication between national networks. RIPv2 is configured with automatic summarization disabled.

Aeris uses a floating static route with administrative distance 25 as a backup to its preferred RIP route with administrative distance 20.

Tundra uses two routers with HSRP group 1. Tundra-R1 has priority 110, while Tundra-R2 has priority 100. Both share the virtual gateway address `192.168.20.3`.

The recorded failover tests verified the expected Active and Standby role changes when either router was unavailable.

## Network services

The project includes the following services:

| Service | Server | Address |
|---|---|---|
| DNS | Aeris-WebDNS | `192.168.0.10` |
| HTTP | Aeris-WebDNS | `192.168.0.10` |
| DHCP | Pyron-DHCP | `192.168.16.20` |
| DHCP | Terranova-DHCP | `192.168.8.20` |
| SMTP/POP3 | Pyron-Mail | `192.168.16.10` |
| SMTP/POP3 | Terranova-Mail | `192.168.8.10` |

DHCP relay is configured on Tundra-R1, Tundra-R2 and Umbra-Router to forward requests to the Terranova DHCP server.

Aeris client addressing is documented separately because a dedicated DHCP server or confirmed DHCP lease was not established for that network.

## Verification and results

The network was verified through Packet Tracer acceptance tests, including:

- Inter-nation communication using directional ICMP ping tests.
- Routing failover and recovery in Aeris.
- HSRP failover and recovery in Tundra.
- DNS name resolution.
- HTTP access from a remote network.
- Email delivery between Pyron and Terranova.
- Configuration persistence after saving, closing and reopening the project.

All 20 recorded directional inter-nation ping tests succeeded. The complete test record is available in [the verification document](../tests/verification.md).

## Project resources

| Resource | Description |
|---|---|
| [Packet Tracer project](../src/Four_Nations_Alliance_Final.pkt) | Complete simulated network |
| [Router configurations](../src/configs/) | Six exported router configuration files |
| [Project tables](project-tables.md) | Consolidated project tables and LAN and WAN addressing information |
| [Network figures](figures/) | Topology, routing, HSRP and service screenshots |
| [Acceptance tests](../tests/verification.md) | Recorded implementation verification |
| [Technical report](report.pdf) | Project report |

## Limitations and future improvements

The project is a Cisco Packet Tracer simulation rather than a deployment on physical networking equipment. Some DHCP pool configurations require further validation, particularly the additional `serverPool` on the Terranova DHCP server. Aeris client addressing should also be distinguished from confirmed DHCP lease allocation.

Possible improvements include additional DHCP validation, expanded network security configurations, centralized monitoring and more detailed network documentation.