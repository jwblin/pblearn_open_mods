---
id: intro_pfs_practice.while_loops_intermed26
type: code
title: Splitting stations into gain and cut totals for a surveyor
teaches: while_loops_intermed
requires: while_loops_basic
---
The surveyor's level is checked at `11` stations. Every station that's a multiple of `3` is a steep gain of `30` m; every other even-numbered station is a gentle gain of `12` m; every odd-numbered station that isn't a multiple of `3` is a cut of `10` m. Assign `station` the value `0`, `gain_total` the value `0`, `cut_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `station` is below `11`: add `1` to `station`; if `station` is evenly divisible by `3`, add `30` to `gain_total` and add `1` to `steep_count`; otherwise, if `station` is evenly divisible by `2`, add `12` to `gain_total`; otherwise add `10` to `cut_total`. Print `gain_total`, then `cut_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
138
40
3
```

```tests
assert station == 11
assert gain_total == 138
assert cut_total == 40
assert steep_count == 3
```

```solution
station = 0
gain_total = 0
cut_total = 0
steep_count = 0
while station < 11:
    station += 1
    if station % 3 == 0:
        gain_total += 30
        steep_count += 1
    elif station % 2 == 0:
        gain_total += 12
    else:
        cut_total += 10
print(gain_total)
print(cut_total)
print(steep_count)
```
