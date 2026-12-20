# Lesson 06 — firewalls: iptables and nftables

**Read first:** Linux source documents; [iptables manual](https://man7.org/linux/man-pages/man8/iptables.8.html), [nftables wiki](https://wiki.nftables.org/), [nftables documentation](https://netfilter.org/projects/nftables/).

## Concepts to understand
Packet filtering, hooks, chains, tables, policies, rule order, connection tracking, stateful filtering, NAT versus filtering, persistence, and the relationship between legacy iptables and nftables frontends.

## Problems
- **LNX-FW-01 (7 min):** Inspect current rules and policies without changing them. **Pass:** explain default policy and rule order.
- **LNX-FW-02 (10 min):** In a disposable VM, allow established traffic and SSH from a lab subnet while denying other inbound traffic. **Pass:** verify allowed and denied test connections and preserve console recovery.
- **LNX-FW-03 (10 min):** Add a rule to allow one TCP port, test it, then remove exactly that rule. **Pass:** show rule counters or connection evidence.
- **LNX-FW-04 (12 min):** Recreate a small allow/deny policy using nftables. **Pass:** list the ruleset and demonstrate the intended packet behavior.
- **LNX-FW-05 (12 min):** Configure a simple masquerade/NAT lab between two isolated networks. **Pass:** explain forwarding, source NAT and return traffic.
- **LNX-FW-06 (10 min):** Diagnose a connection blocked by a firewall. Distinguish DNS failure, route failure, listener absence and packet filtering. **Pass:** produce a minimal evidence-based diagnosis.

**Safety:** do not apply remote firewall changes without out-of-band console access and a tested rollback plan.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
