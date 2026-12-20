# Lesson 04 — processes, signals and inspection

**Read first:** Linux source documents; [ps](https://man7.org/linux/man-pages/man1/ps.1.html), [kill](https://man7.org/linux/man-pages/man1/kill.1.html), [lsof](https://man7.org/linux/man-pages/man8/lsof.8.html), [strace](https://man7.org/linux/man-pages/man1/strace.1.html).

## Concepts to understand
PID/PPID, process states, foreground/background jobs, signals, graceful shutdown, file descriptors, open files, resource usage, and the difference between observing a process and tracing its system calls.

## Problems
- **LNX-PR-01 (5 min):** Find a process by name, show PID/PPID/user/state/CPU/memory, and explain the columns. **Pass:** identify the process and its parent accurately.
- **LNX-PR-02 (5 min):** Start a long-running process in the background, inspect it, bring it to the foreground, suspend it, and resume it. **Pass:** demonstrate job control without losing the process.
- **LNX-PR-03 (7 min):** Send SIGTERM to a test process and observe graceful exit; compare with SIGKILL on a disposable process. **Pass:** explain why SIGKILL cannot be handled or caught.
- **LNX-PR-04 (8 min):** Find which process owns a listening port and which files a process has open. **Pass:** correctly identify PID and file descriptor evidence.
- **LNX-PR-05 (10 min):** Trace a simple command with strace and identify file-open and network-related system calls. **Pass:** explain at least three observed calls.
- **LNX-PR-06 (10 min):** Diagnose a process consuming CPU using process tools, then stop it safely. **Pass:** provide evidence before terminating it.
- **LNX-PR-07 (10 min):** Create a process tree and explain orphan and zombie process states. **Pass:** distinguish parent-child relationship from process state.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
