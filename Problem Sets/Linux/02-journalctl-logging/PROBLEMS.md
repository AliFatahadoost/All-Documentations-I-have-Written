# Lesson 02 — journalctl and Linux logging

**Read first:** Linux source documentation; [journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html), [systemd-journald](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html).

## Concepts to understand
The systemd journal collects structured log records from the kernel, services, and applications. Learn filtering by unit, boot, priority, time, executable, and fields; follow mode; output formats; volatile versus persistent storage; and how journald retention differs from application log rotation.

## Problems
- **LNX-JR-01 (4 min):** Show logs for the current boot, previous boot (if retained), and kernel messages. Explain why previous-boot logs may be unavailable. **Pass:** retrieve each relevant view and state the retention reason.
- **LNX-JR-02 (5 min):** Follow logs for one service while restarting it in another terminal. **Pass:** capture the restart-related entries without dumping the entire journal.
- **LNX-JR-03 (7 min):** Filter journal entries by priority and time window. **Pass:** return only warning-or-higher entries from a specified interval.
- **LNX-JR-04 (8 min):** Find all entries for a service since the last boot and export them in a readable format. **Pass:** produce a file and explain the selected output format.
- **LNX-JR-05 (10 min):** Make a test service fail, locate the first causal error, and distinguish it from later cascading errors. **Pass:** write a three-line incident note: symptom, root cause, evidence.
- **LNX-JR-06 (10 min):** Inspect journal disk usage and apply a safe retention limit in the VM. **Pass:** verify the configured limit and explain that vacuuming deletes old records.
- **LNX-JR-07 (8 min):** Compare `journalctl -u service` with reading an application log file. **Pass:** explain which source contains the event and why.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
