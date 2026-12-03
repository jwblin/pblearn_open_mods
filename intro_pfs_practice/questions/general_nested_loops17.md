---
id: intro_pfs_practice.general_nested_loops17
type: code
title: Simulating a water treatment cycle with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A water treatment cycle runs `3` outer cycles. On each outer cycle, a `for` loop over `range(3)` adds `1` to `total_increments` each time. Assign `cycle` the value `0` and `total_increments` the value `0`. Using a `while` loop that runs while `cycle` is below `3`, with a nested `for` loop over `range(3)` that adds `1` to `total_increments` on each pass, then adds `1` to `cycle` after the inner loop finishes, print `cycle` followed by `total_increments`, separated by a space.

```starter
# your code here
```

```expected
3 9
```

```tests
assert cycle == 3
assert total_increments == 9
```

```solution
cycle = 0
total_increments = 0
while cycle < 3:
    for _ in range(3):
        total_increments += 1
    cycle += 1
print(cycle, total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
