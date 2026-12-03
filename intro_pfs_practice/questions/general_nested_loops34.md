---
id: intro_pfs_practice.general_nested_loops34
type: code
title: Simulating a battery charge cycle with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A battery charge cycle starts at a charge of `65` degrees. Each time the charge is below `100`, the simulation rebuilds `voltage` from `0`, adding `10` on each step as long as it stays below `50`, before raising `charge` by `15` and repeating. Assign `charge` the value `65` and `total_increments` the value `0`. Using a `while` loop that runs as long as `charge` is below `100`, with a nested `while` loop that rebuilds `voltage` from `0` in steps of `10` as long as it stays below `50` (counting every step in `total_increments`), then raises `charge` by `15` after the inner loop finishes, print `charge` followed by `total_increments`, separated by a space.

```starter
# your code here
```

```expected
110 15
```

```tests
assert charge == 110
assert total_increments == 15
```

```solution
charge = 65
total_increments = 0
while charge < 100:
    voltage = 0
    while voltage < 50:
        voltage += 10
        total_increments += 1
    charge += 15
print(charge, total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
