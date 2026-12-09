# Two Switch Links, One Blocked Port
## How Spanning Tree Prevents a Network Loop

This AimNxt networking lab uses Cisco Packet Tracer to show how Spanning Tree Protocol (STP) prevents a Layer 2 loop when two switches are connected by parallel Ethernet links.

### Lab setup

- Two Cisco 2960 switches and two PCs
- Connect SW1 Fa0/1 to SW2 Fa0/1 and SW1 Fa0/2 to SW2 Fa0/2
- Connect one PC to Fa0/3 on each switch and keep all connected ports in VLAN 1
- Assign the PCs 192.168.10.10/24 and 192.168.10.20/24

### What to test

1. Ping between the two PCs to confirm connectivity.
2. Run `show spanning-tree vlan 1` on both switches.
3. On the non-root switch, identify the forwarding root port and the blocked alternate port.
4. Disconnect the cable attached to the root port. Wait for STP to converge, then verify that the alternate port forwards traffic and the ping succeeds again.
5. Reconnect the cable and verify that one of the parallel links is back in standby for VLAN 1.

[Explore AimNxt’s CCNA and CCNP Networking Course in Hyderabad](https://aimnxt.org/ccna-ccnp-networking-course-in-hyderabad.html)
