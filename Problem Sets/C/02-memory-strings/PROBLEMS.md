# C 02 — dynamic memory and strings

**Read:** C Documentation.docx; [malloc/calloc/realloc/free](https://en.cppreference.com/w/c/memory), [string.h](https://en.cppreference.com/w/c/string/byte).

Understand heap allocation, allocation failure, ownership, leaks, double-free, use-after-free, capacity versus length, null terminators and safe size calculations.

- **C-MEM-01 (8 min):** Allocate an integer array based on user input, initialize it, print it and free it on every exit path. **Pass:** handles invalid input and allocation failure.
- **C-MEM-02 (10 min):** Implement a dynamic array with size/capacity and growth using realloc. **Pass:** append 10,000 integers, preserve values after growth and free all memory.
- **C-MEM-03 (10 min):** Implement strlen, strcmp and a bounded string copy without calling their standard equivalents. **Pass:** test empty strings, prefix strings and differing final characters.
- **C-MEM-04 (12 min):** Write a line reader that grows its buffer dynamically instead of assuming a fixed maximum line length. **Pass:** correctly reads a line longer than 10 KB and handles EOF.
- **C-MEM-05 (12 min):** Use AddressSanitizer or Valgrind to find and repair one leak, one out-of-bounds access and one use-after-free in a deliberately broken program. **Pass:** clean diagnostic run.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
