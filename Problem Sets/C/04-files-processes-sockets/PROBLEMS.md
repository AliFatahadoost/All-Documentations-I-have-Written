# C 04 — files, processes and sockets

**Read:** C Documentation.docx; [stdio](https://en.cppreference.com/w/c/io), [POSIX file I/O](https://man7.org/linux/man-pages/man2/open.2.html), [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/).

Understand FILE streams versus file descriptors, buffering, binary serialization, argc/argv, errno, process creation and TCP socket lifecycle.

- **C-SYS-01 (8 min):** Copy a file using fread/fwrite with a fixed-size buffer and check every I/O result. **Pass:** binary files copy byte-for-byte, including zero bytes.
- **C-SYS-02 (10 min):** Parse command-line flags for input path, output path and buffer size. **Pass:** reject missing, duplicate and invalid arguments with usage output.
- **C-SYS-03 (12 min):** Write and read a small binary record format with a version field. **Pass:** detect truncated/corrupt input and document portability limitations.
- **C-SYS-04 (15 min):** Build a TCP echo server and client on localhost. **Pass:** handles partial reads/writes, multiple messages and clean connection close.
- **C-SYS-05 (12 min):** Use gdb to set a breakpoint, inspect variables, step through a pointer bug and obtain a backtrace. **Pass:** explain the faulting line and reproduce the fix.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
