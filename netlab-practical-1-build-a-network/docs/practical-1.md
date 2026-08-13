# Practical 1 — Build a Network

## Objective

Build a simple local area network with two PCs connected through a Layer 2 switch, configure IPv4 addresses, and verify connectivity.

## 1. Topology

The completed topology contains two PCs and one switch:

```text
PC1
 |
Switch
 |
PC2
```

## 2. IP Configuration

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | `192.168.10.10` | `255.255.255.0` | Not required |
| PC2 | `192.168.10.20` | `255.255.255.0` | Not required |

Both hosts belong to the same `192.168.10.0/24` network.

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

## 3. Connectivity Test

From PC1:

```text
ping 192.168.10.20
```

The captured result shows:

```text
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

![Successful ping test](../assets/ping-success.png)

## 4. Traceroute Test

The traceroute command was also tested:

```text
tracert 192.168.10.20
```

The destination `192.168.10.20` was reached successfully.

![Successful traceroute](../assets/traceroute-success.png)

## 5. Conclusion

The practical successfully demonstrates communication between two hosts on the same IPv4 subnet using a switch. No router or default gateway is required because the source and destination are on the same local network.
