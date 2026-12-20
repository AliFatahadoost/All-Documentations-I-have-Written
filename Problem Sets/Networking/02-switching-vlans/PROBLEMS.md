# Networking 02 — switching, VLANs and trunks

**Read:** Network and Cisco documentation; [Cisco VLAN configuration](https://www.cisco.com/c/en/us/support/docs/lan-switching/vlans/10023-3.html), [802.1Q overview](https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html).

- **NET-SW-01 (7 min):** Create two VLANs, name them and assign access ports. **Pass:** show VLAN membership and verify same-VLAN connectivity.
- **NET-SW-02 (8 min):** Configure a trunk between two switches and restrict its allowed VLAN list. **Pass:** both ends agree and only intended VLANs traverse.
- **NET-SW-03 (10 min):** Diagnose a VLAN mismatch where one access port is in the wrong VLAN. **Pass:** use show commands to prove the mismatch and restore connectivity.
- **NET-SW-04 (10 min):** Configure router-on-a-stick for two VLANs. **Pass:** hosts in different VLANs communicate through the router while remaining separate broadcast domains.
- **NET-SW-05 (12 min):** Investigate a native VLAN mismatch and an unexpected trunk negotiation state. **Pass:** explain symptoms and correct both ends deliberately.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
