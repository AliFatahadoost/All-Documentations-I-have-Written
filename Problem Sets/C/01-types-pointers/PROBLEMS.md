# C 01 — types, arrays and pointers

**Read:** C Documentation.docx, matching sections; [cppreference C](https://en.cppreference.com/w/c), [C pointer declarations](https://en.cppreference.com/w/c/language/pointer).

Understand object representation, integer promotions, array-to-pointer decay, pointer arithmetic, const qualification, lifetime, undefined behavior and function parameters.

- **C-PTR-01 (5 min):** Given an array, print each element using indexing, pointer arithmetic and a pointer increment loop. **Pass:** all versions produce identical output; explain why the array parameter loses its length.
- **C-PTR-02 (8 min):** Implement swap(int *, int *) and use it to reverse an array in place. **Pass:** works for odd, even, empty and one-element arrays.
- **C-PTR-03 (8 min):** Write a function that finds the first occurrence of a value and returns a pointer to it or NULL. **Pass:** no out-of-bounds access; caller handles NULL.
- **C-PTR-04 (10 min):** Implement a bounded string-length routine using pointer traversal without indexing. **Pass:** correct for empty and non-empty strings; no read beyond terminator.
- **C-PTR-05 (12 min):** Diagnose five snippets containing dangling pointers, invalid arithmetic, uninitialized pointers and incorrect const usage. **Pass:** identify the exact undefined/constraint behavior and repair each.

Cold passes: L ___ | C1 ___ | C2 ___ | C3 ___ | C4 ___ | C5 ___
