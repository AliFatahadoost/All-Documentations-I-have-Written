# Lesson 09 — SSH, SCP and rsync

**Read first:** Linux source documents; [OpenSSH manuals](https://www.openssh.com/manual.html), [rsync manual](https://download.samba.org/pub/rsync/rsync.1.html).

## Concepts to understand
SSH client/server roles, host keys, user authentication, public/private keys, authorized_keys, ssh-agent, port forwarding, file transfer, rsync delta transfer, permissions and safe remote command execution.

## Problems
- **LNX-SSH-01 (7 min):** Generate a dedicated key pair and configure key-based login to a second lab account. **Pass:** login works without password and private key permissions are restrictive.
- **LNX-SSH-02 (7 min):** Inspect and verify a host key fingerprint. **Pass:** explain host identity and the purpose of known_hosts.
- **LNX-SSH-03 (8 min):** Copy a directory with scp, then synchronize it with rsync. **Pass:** preserve intended attributes and explain the trailing-slash behavior.
- **LNX-SSH-04 (10 min):** Use rsync dry-run and delete options safely between two temporary directories. **Pass:** show the proposed changes before applying them.
- **LNX-SSH-05 (10 min):** Create a local port forward to a service bound only on the remote host. **Pass:** reach the service through the tunnel and explain each endpoint.
- **LNX-SSH-06 (10 min):** Diagnose permission denied, host-key mismatch, and connection refused as three distinct failures. **Pass:** identify the layer and fix each in the lab.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
