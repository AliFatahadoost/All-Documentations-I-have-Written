# Lesson 07 — grep, sed, awk and find

**Read first:** Linux source documents; [GNU grep](https://www.gnu.org/software/grep/manual/grep.html), [GNU sed](https://www.gnu.org/software/sed/manual/sed.html), [GNU awk](https://www.gnu.org/software/gawk/manual/gawk.html), [GNU find](https://www.gnu.org/software/findutils/manual/html_mono/find.html).

## Concepts to understand
Regular expressions, fixed versus extended patterns, recursive search, exit status, stream editing, fields and records in awk, quoting, null-delimited filenames, and safe pipelines.

## Problems
- **LNX-TXT-01 (5 min):** Search a directory tree for a literal phrase and a regex pattern; include line numbers and filenames. **Pass:** avoid matching binary noise and explain grep's exit codes.
- **LNX-TXT-02 (7 min):** Extract timestamps and error messages from a sample log using grep and sed. **Pass:** output only the requested fields.
- **LNX-TXT-03 (8 min):** Given CSV-like data, use awk to count records by category and sum a numeric field. **Pass:** results match a manually checked small sample.
- **LNX-TXT-04 (8 min):** Find files by size, age and extension, including filenames containing spaces. **Pass:** use safe null-delimited handling.
- **LNX-TXT-05 (10 min):** Build a pipeline that reports the top five most frequent client IPs in an access log. **Pass:** correct counts, deterministic sorting, no temporary manual edits.
- **LNX-TXT-06 (10 min):** Replace a configuration value in a copy of a file using sed, preserving unrelated lines. **Pass:** show a diff and explain the expression.
- **LNX-TXT-07 (10 min):** Find empty files and files modified in the last day, then archive only the matching set. **Pass:** selection is correct and paths with spaces work.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
