# Lesson 10 — tmux, cron, tar and storage utilities

**Read first:** Linux source documents; [tmux man page](https://man.openbsd.org/tmux), [crontab manual](https://man7.org/linux/man-pages/man5/crontab.5.html), [tar manual](https://www.gnu.org/software/tar/manual/).

## Concepts to understand
tmux sessions/windows/panes and detach/reattach; cron's restricted environment and scheduling syntax; archive creation and extraction; compression; disk usage versus filesystem capacity; mounts and persistent storage.

## Problems
- **LNX-OPS-01 (5 min):** Create a named tmux session, split panes, detach, list sessions, reattach and kill the session. **Pass:** demonstrate each operation without losing the shell process.
- **LNX-OPS-02 (7 min):** Schedule a harmless recurring job that writes a timestamp to a file. **Pass:** verify execution and explain cron environment differences.
- **LNX-OPS-03 (7 min):** Create a tar archive of a directory, list its contents, extract it elsewhere and compare checksums. **Pass:** contents and checksums match.
- **LNX-OPS-04 (8 min):** Compare `df`, `du`, `lsblk` and `findmnt) for a test filesystem. **Pass:** explain what each reports and why values differ.
- **LNX-OPS-05 (10 min):** Write a backup-and-rotation script that retains the newest seven archives and safely handles spaces in paths. **Pass:** repeated runs never delete the newest seven valid backups.
- **LNX-OPS-06 (10 min):** Diagnose a simulated disk-full condition using inode and block usage. **Pass:** identify whether blocks or inodes are exhausted.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
