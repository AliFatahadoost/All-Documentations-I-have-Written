# Networking 03 — routing, static routes and OSPF

**Read:** Network and Cisco documentation; [Cisco OSPF configuration guide](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/7039-1.html).

- **NET-RT-01 (7 min):** Connect three routers with static routes so every LAN reaches every other LAN. **Pass:** routing tables and traceroute prove bidirectional reachability.
- **NET-RT-02 (8 min):** Configure a default route and verify where unknown destinations are forwarded. **Pass:** explain administrative distance and next-hop resolution.
- **NET-RT-03 (12 min):** Configure single-area OSPF across three routers. **Pass:** neighbors reach FULL and all intended networks appear in routing tables.
- **NET-RT-04 (12 min):** Break OSPF with a wrong area, passive interface or mismatched network statement. **Pass:** diagnose from neighbor state and repair.
- **NET-RT-05 (12 min):** Compare static routing and OSPF convergence after a link failure. **Pass:** explain route learning and convergence observations.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
