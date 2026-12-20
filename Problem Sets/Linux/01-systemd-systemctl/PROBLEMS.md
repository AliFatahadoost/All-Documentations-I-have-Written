# Lesson 01 — systemd, systemctl and unit files

**Read first:** Linux source documentation; then [systemd documentation](https://systemd.io/), [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html), [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html), [systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html).

## Concepts to understand
systemd is a system and service manager commonly used as PID 1. It activates units and coordinates dependencies and ordering. `systemctl` is the control/query client; it talks to the system or user service manager over its IPC interface. A unit is a declarative resource (service, socket, timer, mount, target, etc.). Know the difference between runtime state and boot-time enablement: `start` activates now; `enable` configures activation through install symlinks. `After=` expresses ordering, while `Requires=` and `Wants=` express dependency relationships. `Type=` changes how systemd decides a service has started.

## Problems
- **LNX-SD-01 (5 min): Service inventory.** List running services, failed units, and all loaded service units. Explain the difference between loaded, active, and enabled. **Pass:** commands return the three lists and you correctly classify five units.
- **LNX-SD-02 (5 min): Lifecycle.** Choose a harmless installed service. Inspect it, stop it, verify inactive state, start it, then restart it. **Pass:** demonstrate each state transition and explain which commands affect current runtime state.
- **LNX-SD-03 (7 min): Enablement.** Pick a harmless service, inspect whether it is enabled, enable it without starting it, and verify both properties separately. Then disable it. **Pass:** distinguish enabled from active using command output.
- **LNX-SD-04 (15 min): Write a unit.** Create a script that appends a timestamp to a file, then write a system service unit with a dedicated working directory, explicit user, sensible restart policy, and correct execution path. Reload systemd and start it. **Pass:** service runs, writes the expected output, and `systemd-analyze verify` reports no unit syntax errors.
- **LNX-SD-05 (15 min): Dependency reasoning.** Create a second unit that is ordered after the first. Use `Wants=` and `After=`; then compare behavior with `Requires=`. **Pass:** explain ordering versus dependency and demonstrate the observed result.
- **LNX-SD-06 (10 min): Override safely.** Use `systemctl edit` to override one property of a harmless service. Inspect the merged configuration with `systemctl cat`, then revert the override. **Pass:** no vendor unit file is edited directly.
- **LNX-SD-07 (10 min): Diagnose failed startup.** Intentionally give your test service a nonexistent executable path. Reload, attempt start, inspect status and properties, repair it. **Pass:** identify the root cause from systemd diagnostics, not guesswork.
- **LNX-SD-08 (10 min): User versus system unit.** Create a user-level service and compare `systemctl --user` with system-level `systemctl`. **Pass:** explain manager scope and where each unit is stored.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
