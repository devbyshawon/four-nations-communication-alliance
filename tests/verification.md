# Network Verification and Acceptance Tests

## 1. Purpose

This document records the verification activities performed on the Four Nations Communication Alliance network in Cisco Packet Tracer. The verification tests cover inter-nation connectivity, routing behavior, HSRP redundancy, network services, and configuration persistence.

**Test environment:** Cisco Packet Tracer  
**Verification basis:** User-recorded Packet Tracer test results and supporting screenshots.

## 2. Inter-Nation Connectivity

Communication between the five national networks was tested using ICMP ping. All ten unordered pairs were tested in both directions.

| Test category | Expected result | Observed result | Status |
|---|---|---|---|
| Inter-nation connectivity | All five networks communicate | All 20 directional ping tests succeeded | PASS |

## 3. Routing Verification

| No. | Test | Expected result | Observed result | Status |
|---|---|---|---|---|
| 1 | Aeris primary routing | RIP route preferred | RIP route via `192.168.22.94`, AD 20 | PASS |
| 2 | Aeris backup routing | Floating static route becomes active | Static route via `192.168.22.66`, AD 25 | PASS |
| 3 | Aeris route recovery | RIP route becomes preferred again | Primary RIP route returned | PASS |
| 4 | Umbra traceroute | Reach Aeris server through intermediate routers | Umbra → Terranova → Pyron → Aeris → Server | PASS |

## 4. HSRP Verification

The Tundra network uses HSRP group 1 with virtual gateway `192.168.20.3`.

| No. | Test scenario | Expected result | Observed result | Status |
|---|---|---|---|---|
| 1 | Normal operation | R1 Active, R2 Standby | R1 Active, R2 Standby | PASS |
| 2 | Tundra-R1 powered off | R2 becomes Active | R2 became Active | PASS |
| 3 | Tundra-R1 restored | R1 reclaims Active role | R1 became Active again | PASS |
| 4 | Tundra-R2 powered off | R1 remains Active | R1 remained Active | PASS |
| 5 | Tundra-R2 restored | R2 returns to Standby | R2 returned to Standby | PASS |
| 6 | Virtual gateway connectivity | Clients reach `192.168.20.3` | Successful ping | PASS |

## 5. Network Service Verification

| No. | Service | Verification procedure | Observed result | Status |
|---|---|---|---|---|
| 1 | DHCP | Checked client IP configuration, subnet mask, default gateway, and DNS settings across all five nations | DHCP configuration and client gateway assignments verified across all five national LANs | PASS |
| 2 | DNS | Resolved configured domain names from a client PC | Domain names resolved to their configured IP addresses | PASS |
| 3 | HTTP | Accessed the alliance website using its domain name | Website loaded successfully | PASS |
| 4 | Email delivery | Sent email from Pyron to Terranova | Successful delivery | PASS |
| 5 | Email reply | Sent reply from Terranova to Pyron | Successful delivery | PASS |

## 6. Configuration Persistence

| No. | Test | Expected result | Observed result | Status |
|---|---|---|---|---|
| 1 | Save Packet Tracer project | Project saved | Saved | PASS |
| 2 | Close and reopen project | Configurations persist | Project reopened successfully | PASS |
| 3 | Tundra gateway test | Tundra-PC1 reaches `192.168.20.3` | 4/4 successful | PASS |
| 4 | Inter-nation test after reopening | Tundra-PC1 reaches `192.168.16.150` | 4/4 successful | PASS |
| 5 | DNS test after reopening | Domain resolves and destination responds | Correct resolution; 4/4 successful | PASS |

## 7. Evidence Inventory

Eleven supporting screenshots are organized into four evidence folders.

| Evidence folder | Screenshot references |
|---|---|
| routing | 01-aeris-routing-table.png, 02-aeris-routing-protocol.png, 03-terranova-routing-table.png |
| redundancy |04-tundra-r1-hsrp.png, 05-tundra-r2-hsrp.png |
| connectivity | 06-cross-nation-ping.png, 07-umbra-traceroute.png |
| services | 08-dhcp-client-configuration.png, 09-dns-resolution.png, 10-http-web-access.png, 11-email-service.png |

## 8. Verification Summary

| Verification metric | Result |
|---|---|
| Inter-nation directional ping tests | 20 |
| Successful directional ping tests | 20 |
| Aeris primary/backup routing | Successful |
| Tundra HSRP failover and recovery | Successful |
| Representative client configuration checks | 5 |
| DNS verification | Successful |
| HTTP verification | Successful |
| Bidirectional email verification | Successful |
| Save/reopen verification | Successful |

## 9. Testing Notes

Some initial ping attempts experienced packet loss during ARP resolution or network convergence. Repeated tests achieved 4/4 responses. These initial losses were not treated as persistent connectivity failures. The results in this document reflect the recorded Packet Tracer tests supplied for the project. They should not be interpreted as fresh independent executions or as verification of every possible configuration state.

**Overall result:** The recorded acceptance tests passed for the tested network connectivity, routing, redundancy, services, and configuration persistence scenarios.