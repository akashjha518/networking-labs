# Practical 1 — Build a Network

This practical demonstrates a basic LAN using two PCs connected through a switch.

## Topology

- 2 × PCs
- 1 × 3300-24TS switch
- PC1 connected to the switch
- PC2 connected to the switch

```text
PC1
 |
Switch
 |
PC2
```

## IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | `192.168.10.10` | `255.255.255.0` |
| PC2 | `192.168.10.20` | `255.255.255.0` |

No default gateway is required because both PCs are on the same subnet.

## Configuration

On each PC, open **Desktop → IP Configuration** and enter the appropriate IP address and subnet mask.

### PC1

```text
IP Address: 192.168.10.10
Subnet Mask: 255.255.255.0
```

### PC2

```text
IP Address: 192.168.10.20
Subnet Mask: 255.255.255.0
```

## Verification

From PC1, open the terminal and run:

```text
ping 192.168.10.20
```

The supplied screenshot shows four successful replies with **0% packet loss**, confirming connectivity between the two PCs.

![Successful ping from PC1 to PC2](assets/ping-success.png)

A traceroute was also run to verify the path:

```text
tracert 192.168.10.20
```

![Traceroute from PC1 to PC2](assets/traceroute-success.png)

## Result

The ping test succeeded:

```text
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

This confirms that both PCs can communicate successfully through the switch on the `192.168.10.0/24` network.

## Learning Objective

This practical demonstrates:

1. How to create a basic switched LAN.
2. How to assign IPv4 addresses to end devices.
3. How devices on the same subnet communicate.
4. How `ping` and `tracert` can be used to verify connectivity.
