# NetLab Practicals

A collection of networking practicals completed using NetLab / Cisco-style network simulation.

## Practicals

### Practical 1 — Build a Network

A basic switched LAN with two PCs:

- PC1: `192.168.10.10/24`
- PC2: `192.168.10.20/24`
- 1 × 3300-24TS switch
- Successful `ping` and `tracert` verification

[Open Practical 1](netlab-practical-1-build-a-network/README.md)

### Practical 2 — Expand the Network

A routed network containing:

- 1 × Cisco ISR4331 router
- 2 × 3300-24TS switches
- 4 × PCs
- Two separate `/24` networks
- Router gateways `192.168.10.1` and `192.168.20.1`

[Open Practical 2](netlab-practical-2-router-network/README.md)

## Repository Structure

```text
netlab-practicals/
├── README.md
├── netlab-practical-1-build-a-network/
│   ├── README.md
│   ├── docs/
│   │   └── practical-1.md
│   └── assets/
│       ├── ping-success.png
│       └── traceroute-success.png
└── netlab-practical-2-router-network/
    ├── README.md
    ├── docs/
    │   └── practical-2.md
    └── assets/
        └── topology-traceroute.png
```

## Notes

The screenshots in Practical 1 are the supplied NetLab captures showing the completed topology and successful connectivity tests.
