# DSA practice — Himanshu Sharma

Working implementations from two sources, written for understanding rather than
pure problem-count:

- [`leetcode.py`](leetcode.py) — LeetCode problems, with the reasoning behind
  each solution inline.
- [`main.py`](main.py) — CLRS — *Introduction to Algorithms* (Cormen,
  Leiserson, Rivest, Stein): the core algorithms built by hand, from insertions
  sort through Strassen's matrix multiplication.

Both files run standalone — every implementation prints its result:

```bash
python3 leetcode.py
python3 main.py
```

## LeetCode ([leetcode.py](leetcode.py))

| # | Problem | Function | Time | Notes |
|---|---------|-------------|------|-------|
| 1 | Two Sum | `two_sum1` | O(n) | Hash-map complement lookup; returns the pair of indices |
| 50 | Pow(x, n) | `pow` | O(log n) | Fast exponentiation by squaring |
| 53 | Maximum Subarray | `maxSubArray` | O(n) | Kadane's algorithm |
| 53 | Maximum Subarray | `find_max_crossing_subarray` + `find_max_subarray` | O(n log n) | Divide & conquer form — see CLRS §4.1 |
| 88 | Merge Sorted Array | `merge` | O(n) | Out-of-place variant, returns a new merged list |
| 88 | Merge Sorted Array | `merge` | O(n) | In-place variant, fills from the back |
| 121 | Best Time to Buy and Sell Stock | `maxProfit` | O(n) | Kadane's-style single pass |
| 169 | Majority Element | `majorityelement` | O(n) | Counting approach with early return |
| 217 | Contains Duplicate | `containsduplicate` | O(n) | Set-based check |

## CLRS ([main.py](main.py))

### Sorting & searching

| Algorithm | Function | Time | Notes |
|-----------|-------------|------|-------|
| Insertion sort (increasing & decreasing) | `insertion`, `insertion_sort_decreasing` | O(n²) | O(n) when nearly sorted; in place |
| Selection sort | `selection_sort` | O(n²) | O(1) space |
| Bubble sort | `bubble_sort` | O(n²) | Early exit when a full pass makes no swaps |
| Merge sort | `merge`, `merge_sort` | O(n log n) | With and without sentinels; the `A, p, q, r` CLRS form plus wrapper variants |
| Linear search | `linear_search` | O(n) | |
| Binary search | `binary_search` | O(log n) | Requires sorted input |

### Divide & conquer

| Algorithm | Function | Time | Notes |
|-----------|-------------|------|-------|
| Maximum subarray (crossing) | `find_max_crossing_subarray` / `find_maximum_subarray` / `maximum_crossing_subarray` / `maximum_subarray` | O(n log n) | Recursion + combining both halves; index-tracking variants |
| Maximum subarray (Kadane) | `lin`, `lingo` | O(n) | `lingo` also returns the (low, high) window |
| Maximum subarray (brute force) | `brute_fr` | O(n²) | Baseline to compare against |
| Counting inversions | `inversion_count` / `merge_and_count` | O(n log n) | Merge-sort based, also returns the sorted array |
| Counting inversions | `inversion_count_small` | O(n²) | Nested-loop baseline |

### Numerical methods

| Algorithm | Function | Time | Notes |
|-----------|-------------|------|-------|
| Horner's rule | `horners_rule` | O(n) | Evaluates a degree-n polynomial in n multiplications and n additions |
| N-bit binary addition | `two_n_bit_add` | O(n) | Schoolbook carry propagation, LSB → MSB |

### Matrix multiplication

| Algorithm | Function | Time | Notes |
|-----------|-------------|------|-------|
| Naive matrix multiply | `mult` | O(n³) | Triple loop, O(n²) extra space |
| Recursive split multiply | `square_multiply_matrix_recurisvely` | O(n^log₂8) | Divide into quadrants, combine 8 sub-products (uses `split_matrix` + `add_matrix`) |
| Strassen | `strassen` | O(n^log₂7) | Two versions: a plain recursive one, and a NumPy version with a size threshold |

## Study approach

The point here is the reasoning, not the count — every implementation is the one
I wrote while working the CLRS examples and the LeetCode problem set in order,
with the "why" left in the comments.
