# Lesson 03 — files, permissions and users

**Read first:** Linux source documents; [chmod](https://man7.org/linux/man-pages/man1/chmod.1.html), [chown](https://man7.org/linux/man-pages/man1/chown.1.html), [umask](https://man7.org/linux/man-pages/man2/umask.2.html), [useradd](https://man7.org/linux/man-pages/man8/useradd.8.html).

## Concepts to understand
Understand inode metadata, owner/group/other permission bits, directory execute semantics, symbolic and octal modes, umask, ACLs, hard links and symbolic links, SUID/SGID/sticky bit, and the account databases.

## Problems
- **LNX-FS-01 (5 min):** Given modes 640, 750, 2750 and 1777, decode every permission and special bit. **Pass:** explain what a user can do to both files and directories.
- **LNX-FS-02 (7 min):** Create a shared team directory where new files inherit the group. **Pass:** two users in the group can collaborate; unrelated users cannot list or modify it.
- **LNX-FS-03 (7 min):** Set a restrictive umask, create files and directories, and predict their resulting modes before checking. **Pass:** predictions match observed permissions.
- **LNX-FS-04 (10 min):** Create a directory with sticky-bit semantics and test deletion as two unprivileged users. **Pass:** explain why one user cannot delete another user's file.
- **LNX-FS-05 (10 min):** Create a user, group, home directory and shell; lock and unlock the account. **Pass:** verify account metadata and explain password lock versus account expiration.
- **LNX-FS-06 (10 min):** Diagnose a program that can be read but not executed, then a directory that can be entered but not listed. **Pass:** fix the minimum required permission without using 777.
- **LNX-FS-07 (10 min):** Create a symbolic link and hard link, inspect inode numbers, remove the original name, and explain what remains. **Pass:** demonstrate the different link semantics.
- **LNX-FS-08 (12 min):** Use POSIX ACLs to grant one named user access without changing the owning group. **Pass:** inspect the ACL and verify access as that user.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
