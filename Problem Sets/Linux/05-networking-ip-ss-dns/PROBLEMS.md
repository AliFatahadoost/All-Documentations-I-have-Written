# Lesson 05 — Linux networking: ip, ss, DNS and routes

**Read first:** Linux source documents; [iproute2](https://www.kernel.org/pub/linux/utils/net/iproute2/), [ss](https://man7.org/linux/man-pages/man8/ss.8.html), [resolvectl](https://www.freedesktop.org/software/systemd/man/latest/resolvectl.html).

## Concepts to understand
Interfaces, addresses and prefixes, link state, routing table lookup, default route, neighbor cache, sockets, listening versus established connections, DNS stub resolvers, and name resolution diagnostics.

## Problems
- **LNX-NET-01 (5 min):** Display all interfaces, addresses, link state and MAC addresses. **Pass:** identify loopback, active interface, IPv4 and IPv6 addresses.
- **LNX-NET-02 (7 min):** Inspect routes and predict which route is selected for three destination IPs. **Pass:** correctly apply longest-prefix match.
- **LNX-NET-03 (7 min):** List listening TCP/UDP sockets with process ownership; identify the process on a chosen port. **Pass:** distinguish TCP LISTEN from UDP socket state.
- **LNX-NET-04 (8 min):** Diagnose whether a hostname failure is DNS, routing, firewall, or application-layer. Use `getent`, `resolvectl`, `ip`, and `ss`. **Pass:** isolate the failing layer with evidence.
- **LNX-NET-05 (10 min):** Add and remove a temporary route in a VM or network namespace. **Pass:** verify route selection before and after.
- **LNX-NET-06 (10 min):** Inspect neighbor/ARP cache and explain incomplete entries. **Pass:** correlate a reachable peer with its link-layer mapping.
- **LNX-NET-07 (10 min):** Find which process binds a port, stop it, and verify the port is released. **Pass:** demonstrate before/after socket state.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
