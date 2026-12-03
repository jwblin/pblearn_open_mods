---
id: intro_pfs_practice.while_loops_intermed16
type: code
title: Splitting stations into gain and cut totals for a surveyor
teaches: while_loops_intermed
requires: while_loops_basic
---
The surveyor's level is checked at `8` stations. Every station that's a multiple of `3` is a steep gain of `45` m; every other even-numbered station is a gentle gain of `10` m; every odd-numbered station that isn't a multiple of `3` is a cut of `10` m. Assign `station` the value `0`, `gain_total` the value `0`, `cut_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `station` is below `8`: add `1` to `station`; if `station` is evenly divisible by `3`, add `45` to `gain_total` and add `1` to `steep_count`; otherwise, if `station` is evenly divisible by `2`, add `10` to `gain_total`; otherwise add `10` to `cut_total`. Print `gain_total`, then `cut_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
120
30
2
```

```tests
assert station == 8
assert gain_total == 120
assert cut_total == 30
assert steep_count == 2
```

```solution
station = 0
gain_total = 0
cut_total = 0
steep_count = 0
while station < 8:
    station += 1
    if station % 3 == 0:
        gain_total += 45
        steep_count += 1
    elif station % 2 == 0:
        gain_total += 10
    else:
        cut_total += 10
print(gain_total)
print(cut_total)
print(steep_count)
```
