# Python 03 — files, errors and modules

**Read:** Python.docx; [Errors and exceptions](https://docs.python.org/3/tutorial/errors.html), [pathlib](https://docs.python.org/3/library/pathlib.html), [argparse](https://docs.python.org/3/library/argparse.html).

- **PY-IO-01 (7 min):** Read a CSV file, validate each row and write valid/invalid rows to separate outputs. **Pass:** malformed rows do not abort the entire run.
- **PY-IO-02 (8 min):** Build a small package with two modules and a clean public API. **Pass:** imports work both as a module and from tests.
- **PY-IO-03 (8 min):** Use pathlib to recursively find files by suffix and size. **Pass:** paths with spaces and symlinks are considered deliberately.
- **PY-IO-04 (10 min):** Implement custom exceptions and preserve the original cause when wrapping an error. **Pass:** traceback retains useful context.
- **PY-IO-05 (12 min):** Write a command-line backup utility with argparse, logging, checksums and safe overwrite behavior. **Pass:** invalid arguments fail safely and a restore verification succeeds.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
