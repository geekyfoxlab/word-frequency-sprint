# Strategy — C-Level `bytes.translate` Tokenization & Cutoff Top-100 Selection

## Approach

1. **Raw UTF-8 Byte Invariance (`bytes.translate`)**:
   Because every byte of a multi-byte UTF-8 character (`é`, `ß`, `ı`, non-Latin scripts, emoji, BOM) has its high bit set ($\ge 128$), ASCII letters (`A-Z`, `a-z`) never collide with UTF-8 continuation or leading bytes. A 256-byte translation table folds `A-Z` to `a-z`, preserves `a-z`, and maps all other 204 byte values to ASCII space (`0x20`).
2. **100% C-Loop Tokenization & Counting**:
   `Counter(raw.translate(_TRANS).split())` executes case folding, separator splitting, and hash-table counting entirely inside CPython's C implementations (`bytes_translate`, `bytes_split`, and `_collections._count_elements`), avoiding regex overhead and Unicode `casefold`/`IGNORECASE` pitfalls on `ß` and `ı`.
3. **Frequency-Cutoff Top-100 Pruning**:
   For large vocabularies (e.g., 120,000 distinct words), sorting raw integer counts finds the 100th-place frequency threshold first, constructing and sorting `(-count, word)` tuples only for words at or above that cutoff (handling large ties across 100th place in alphabetical order).
