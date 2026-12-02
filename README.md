# Four Nations Communication Alliance

A multi-network communication system designed and simulated using **Cisco Packet Tracer** as part of **CSE421 — Computer Networks** at BRAC University.

The project connects five national networks—Aeris, Terranova, Pyron, Tundra and Umbra—through interconnected routers and WAN links. It demonstrates VLSM-based IP addressing, RIPv2, static routing, HSRP gateway redundancy and essential network services.

## Network Overview

| Component | Quantity |
|---|---:|
| National networks | 5 |
| Cisco 1841 routers | 6 |
| Cisco Catalyst 2960-24TT switches | 5 |
| Server-PT devices | 5 |
| Point-to-point WAN/transit links | 8 |

**Network technologies:**

- VLSM subnetting
- RIPv2 and static routing
- Floating static routes
- HSRP gateway redundancy
- DHCP and DHCP relay
- DNS and HTTP
- SMTP and POP3

## Network Topology

![Four Nations Communication Alliance Network Topology](docs/figures/fig01-network-topology.png)

## Repository Structure

```text
four-nations-communication-alliance/
├── src/
│   ├── Four_Nations_Alliance_Final.pkt
│   └── configs/
├── docs/
│   ├── project.md
│   ├── report.pdf
│   ├── project-tables.md
│   ├── addressing-table.md
│   └── figures/
├── examples/
├── evidence/
├── tests/
│   └── verification.md
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

### Requirements

- Cisco Packet Tracer
- A computer capable of running Cisco Packet Tracer
- No additional Python packages are required for the network simulation.

### Open the project

1. Clone or download this repository.
2. Open Cisco Packet Tracer.
3. Open `src/Four_Nations_Alliance_Final.pkt`.
4. Inspect the network topology and devices.
5. Router configuration backups are available in `src/configs/`.

### Router Configuration Backups

Six router configurations are included:

- `Aeris-Router.cfg`
- `Terranova-Router.cfg`
- `Pyron-Router.cfg`
- `Tundra-R1.cfg`
- `Tundra-R2.cfg`
- `Umbra-Router.cfg`

## Verification

The recorded network verification includes:

- 20 successful directional inter-nation ping tests.
- Aeris primary and backup routing verification.
- Tundra HSRP failover and recovery.
- DNS name resolution.
- HTTP website access.
- Bidirectional email communication.
- Configuration persistence after reopening the Packet Tracer project.

See [Network Verification](tests/verification.md) for the test details.

## Documentation

| Document | Description |
|---|---|
| [Project Documentation](docs/project.md) | Project purpose, team contributions and network overview |
| [Technical Report](docs/report.pdf) | Detailed project report |
| [Project Tables](docs/project-tables.md) | Consolidated addressing, routing and service tables |
| [Addressing Table](docs/addressing-table.md) | LAN and WAN addressing plan |
| [Verification Results](tests/verification.md) | Recorded acceptance tests |
| [Examples](examples/README.md) | Router command and verification examples |

## Team

| Team Member | Primary Responsibility |
|---|---|
| Arrafy Prappo | Network topology and IP addressing |
| Faiyaz Islam | DHCP and routing configuration |
| MD. Shawon Hossain | Network services, technical report and diagrams |

## Project Information

**Course:** CSE421 — Computer Networks  
**Institution:** BRAC University  
**Project:** Four Nations Communication Alliance  
**Platform:** Cisco Packet Tracer

## Limitations

This project is a network simulation. Some DHCP pool configurations require further validation, and Aeris does not have a confirmed dedicated DHCP server or confirmed DHCP lease in the recorded evidence.

The acceptance test results document the scenarios that were tested; they do not establish that every possible network failure or configuration condition has been tested.