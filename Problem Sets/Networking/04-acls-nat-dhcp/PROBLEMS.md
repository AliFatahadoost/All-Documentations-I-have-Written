# Networking 04 — ACLs, NAT and DHCP

**Read:** Network and Cisco documentation; [Cisco ACL configuration](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/ largely.html), Cisco NAT and DHCP configuration references.

- **NET-SVC-01 (8 min):** Configure router DHCP for a LAN, excluding infrastructure addresses. **Pass:** clients receive correct address, mask, gateway and DNS.
- **NET-SVC-02 (10 min):** Configure standard ACL to restrict management access to a permitted subnet. **Pass:** permitted host succeeds and denied host fails.
- **NET-SVC-03 (10 min):** Configure extended ACL to allow DNS and HTTPS while denying other outbound traffic from a test subnet. **Pass:** test matrix matches intended policy and rule order is explained.
- **NET-SVC-04 (10 min):** Configure PAT for a private LAN to reach an external simulated network. **Pass:** translations appear and return traffic works.
- **NET-SVC-05 (12 min):** Debug an ACL placed in the wrong direction and a NAT inside/outside interface mistake. **Pass:** identify both faults from counters and translation table.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
