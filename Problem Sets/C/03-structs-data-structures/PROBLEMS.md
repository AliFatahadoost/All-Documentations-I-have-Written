# C 03 — structs and data structures

**Read:** C Documentation.docx; [struct declarations](https://en.cppreference.com/w/c/language/struct), [qsort](https://en.cppreference.com/w/c/algorithm/qsort).

Understand struct layout and padding, pointer-to-struct, ownership of nested allocations, linked-list invariants, sentinel nodes and comparator contracts.

- **C-DS-01 (8 min):** Define a Student struct and sort an array by grade, then name. **Pass:** comparator handles equal values and does not subtract potentially overflowing integers.
- **C-DS-02 (12 min):** Implement a singly linked list with push-front, append, find and delete. **Pass:** correct for empty list, head deletion, tail deletion and missing value.
- **C-DS-03 (12 min):** Reverse a singly linked list iteratively using three pointers. **Pass:** O(n) time, O(1) extra space, no lost nodes.
- **C-DS-04 (12 min):** Detect a cycle in a linked list using Floyd's algorithm. **Pass:** explain why slow/fast pointers meet and test cyclic and acyclic lists.
- **C-DS-05 (15 min):** Implement a stack and queue using dynamically allocated nodes. **Pass:** API handles underflow and frees every node at destruction.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
