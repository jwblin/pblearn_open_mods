---
id: intro_pfs_practice.while_loops_intermed15
type: code
title: Splitting checkpoints into rise and fall totals for a hot air balloon
teaches: while_loops_intermed
requires: while_loops_basic
---
The hot air balloon's altimeter is checked at `11` checkpoints. Every checkpoint that's a multiple of `3` is a steep rise of `35` ft; every other even-numbered checkpoint is a gentle rise of `10` ft; every odd-numbered checkpoint that isn't a multiple of `3` is a fall of `10` ft. Assign `checkpoint` the value `0`, `rise_total` the value `0`, `fall_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `checkpoint` is below `11`: add `1` to `checkpoint`; if `checkpoint` is evenly divisible by `3`, add `35` to `rise_total` and add `1` to `steep_count`; otherwise, if `checkpoint` is evenly divisible by `2`, add `10` to `rise_total`; otherwise add `10` to `fall_total`. Print `rise_total`, then `fall_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
145
40
3
```

```tests
assert checkpoint == 11
assert rise_total == 145
assert fall_total == 40
assert steep_count == 3
```

```solution
checkpoint = 0
rise_total = 0
fall_total = 0
steep_count = 0
while checkpoint < 11:
    checkpoint += 1
    if checkpoint % 3 == 0:
        rise_total += 35
        steep_count += 1
    elif checkpoint % 2 == 0:
        rise_total += 10
    else:
        fall_total += 10
print(rise_total)
print(fall_total)
print(steep_count)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
