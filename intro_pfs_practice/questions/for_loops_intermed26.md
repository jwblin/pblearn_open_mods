---
id: intro_pfs_practice.for_loops_intermed26
type: code
title: Splitting stations into gain and cut totals with a for loop
teaches: for_loops_intermed
requires: for_loops_basic
---
A surveyor logging elevation checks their instrument at `8` stations. Every station that's a multiple of `3` is a steep gain of `35` m; every other even-numbered station is a gentle gain of `15` m; every odd-numbered station that isn't a multiple of `3` is a cut of `10` m. Assign `gain_total` the value `0`, `cut_total` the value `0`, and `steep_count` the value `0`. Using a `for` loop over `range(1, 9)`: if the station number is evenly divisible by `3`, add `35` to `gain_total` and add `1` to `steep_count`; otherwise, if it is evenly divisible by `2`, add `15` to `gain_total`; otherwise add `10` to `cut_total`. Print `gain_total`, then `cut_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
115
30
2
```

```tests
assert gain_total == 115
assert cut_total == 30
assert steep_count == 2
```

```solution
gain_total = 0
cut_total = 0
steep_count = 0
for station in range(1, 9):
    if station % 3 == 0:
        gain_total += 35
        steep_count += 1
    elif station % 2 == 0:
        gain_total += 15
    else:
        cut_total += 10
print(gain_total)
print(cut_total)
print(steep_count)
```
