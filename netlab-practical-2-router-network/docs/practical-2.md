# Practical 2 — Expand the Network

This practical demonstrates how a router connects two different IP networks.

## Topology

The lab contains:

- 1 × Cisco ISR4331 router
- 2 × 3300-24TS switches
- 4 × PCs
- Two separate `/24` networks connected through the router

![Practical 2 topology and traceroute](assets/topology-traceroute.png)

## Network Design

| Network | Network Address | Router Gateway | Example Hosts |
|---|---|---|---|
| Network A | `192.168.10.0/24` | `192.168.10.1` | PC1 `192.168.10.10`, PC2 `192.168.10.11` |
| Network B | `192.168.20.0/24` | `192.168.20.1` | PC3 `192.168.20.10`, PC4 `192.168.20.11` |

Subnet mask for both networks:

```text
255.255.255.0
```

## Router Configuration

The ISR4331 uses the following interfaces:

```text
GigabitEthernet0/0/0 → 192.168.10.1/24
GigabitEthernet0/0/1 → 192.168.20.1/24
```

Example Cisco IOS configuration:

```text
enable
configure terminal

interface gigabitEthernet 0/0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit

interface gigabitEthernet 0/0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit

end
show ip interface brief
```

Both router interfaces used by the lab should show `up/up`.

## PC Configuration

### Network A

**PC1**

```text
IP Address:      192.168.10.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.10.1
```

**PC2**

```text
IP Address:      192.168.10.11
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.10.1
```

### Network B

**PC3**

```text
IP Address:      192.168.20.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.20.1
```

**PC4**

```text
IP Address:      192.168.20.11
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.20.1
```

## Verification

First test communication inside Network A:

```text
ping 192.168.10.11
```

Then test communication across the router:

```text
ping 192.168.20.10
```

The screenshot documents a successful traceroute from **PC2 (`192.168.10.x`) to PC3 (`192.168.20.10`)**.

The observed route is:

```text
PC2
  ↓
192.168.10.0
  ↓
Router — 192.168.10.1
  ↓
192.168.20.0
  ↓
PC3 — 192.168.20.10
```

The traceroute output confirms that traffic crosses the router between the two networks:

```text
1  192.168.10.0
2  192.168.10.1
3  192.168.20.0
4  192.168.20.10
```

## Why the Router Is Required

A switch connects devices within the same local network. Network A and Network B have different network addresses, so traffic between them must be routed.

```text
192.168.10.0/24
       │
    Switch A
       │
       ▼
   192.168.10.1
      ROUTER
   192.168.20.1
       │
       ▼
    Switch B
       │
192.168.20.0/24
```

The router therefore acts as the default gateway for both networks and forwards packets from one subnet to the other.

## Learning Objective

The objective of this practical is to understand:

1. How to create two separate IPv4 networks.
2. How switches provide connectivity within a LAN.
3. How a router connects different IP networks.
4. How default gateways are used to reach remote networks.
5. How `ping` and `traceroute` can verify connectivity and show the path taken by packets.

## Useful Commands

On the router:

```text
show ip interface brief
show running-config
```

On a PC:

```text
ipconfig
ping 192.168.10.1
ping 192.168.20.1
ping 192.168.20.10
tracert 192.168.20.10
```

> **Note:** The exact switch interface names may differ depending on the NetLab/Packet Tracer device model. The IP addressing and routing design remain the same.

## Lab Screenshot

The following screenshot shows the completed topology and the successful traceroute from PC2 to PC3.

![Completed topology and traceroute](assets/topology-traceroute.png)
