# Design Notes

## Scenario
A university library system. Members can borrow and return books, reserve books that are on loan, search the catalogue, and the library can see which loans are overdue. Loans last 14 days, each member can hold up to 5 loans, and late returns are fined 50p per day.

## Data structures and algorithms chosen
- Hash table (separate chaining): finds books, members and loans by ID in O(1) average time.
- Merge sort: builds the sorted catalogue in O(n log n). It is stable and its worst case is still O(n log n).
- Binary search: title-prefix search in O(log n + k) on the sorted catalogue.
- Min-heap: keeps loans ordered by due date, so overdue loans can be found without checking every loan.
- Linked queue: first-in first-out reservation list for each book, with O(1) add and remove.

## Alternatives considered
- Open addressing instead of separate chaining for the hash table.
- Bubble sort and insertion sort instead of merge sort.
- Linear search instead of binary search.
- Scanning all loans instead of using a heap.

## Testing plan
Unit tests cover an empty library, zero/None values, 1,000,000 values and numbers larger than 64 bits.

## Development log
- 1 Dec 2026: created repository, README and issues.
- 1 Dec 2026: uploaded source code and tests; closed issues #1 to #5.