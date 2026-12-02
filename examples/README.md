# Configuration and Verification Examples

This directory contains illustrative examples of router configuration and network verification commands used in the Four Nations Communication Alliance project. The actual exported router configurations are stored in `src/configs/`. The examples here are intended for explanation and reference.

## 1. Router Configuration Examples

### Basic interface configuration

Example of assigning an IP address to a router interface:

```cisco
enable
configure terminal

interface FastEthernet0/0
ip address 192.168.0.1 255.255.248.0
no shutdown

end
write memory
```

### RIPv2 configuration

Example of enabling RIPv2 and disabling automatic summarization:

```cisco
router rip
version 2
no auto-summary
```

The actual network statements and routing configuration depend on the router's role in the topology.

### Static route example

General command format:

```cisco
ip route <destination-network> <subnet-mask> <next-hop>
```

Example:

```cisco
ip route 192.168.20.0 255.255.254.0 192.168.22.66
```

Use the actual next-hop address and administrative distance from the relevant router configuration.

## 2. HSRP Verification Examples

The following command can be used to inspect HSRP status:

```cisco
show standby brief
```

Expected normal operating roles:

- Tundra-R1: Active
- Tundra-R2: Standby
- Virtual gateway: `192.168.20.3`

## 3. Routing Verification Examples

Display the routing table:

```cisco
show ip route
```

Display router interface status:

```cisco
show ip interface brief
```

Inspect the active router configuration:

```cisco
show running-config
```

## 4. Connectivity Verification Examples

From a Packet Tracer PC command prompt:

```text
ping 192.168.20.3
```

Trace the path to a remote destination:

```text
tracert 192.168.0.10
```

Verify a DNS hostname:

```text
ping www.aeris-alliance.net
```

## 5. Configuration Backup

Save the current router configuration:

```cisco
copy running-config startup-config
```

Display the startup configuration:

```cisco
show startup-config
```

Exported router configuration backups for the six project routers are available in `src/configs/`.

**Note:** These are illustrative command examples. The actual project configurations and test results should be taken from the Packet Tracer project and its recorded evidence.