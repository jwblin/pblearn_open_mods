---
id: intro_pfs_practice.while_loops_intermed30
type: code
title: Splitting pitchs into ascent and rappel totals for a climber
teaches: while_loops_intermed
requires: while_loops_basic
---
The climber's altimeter is checked at `9` pitchs. Every pitch that's a multiple of `3` is a steep ascent of `40` m; every other even-numbered pitch is a gentle ascent of `12` m; every odd-numbered pitch that isn't a multiple of `3` is a rappel of `10` m. Assign `pitch` the value `0`, `ascent_total` the value `0`, `rappel_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `pitch` is below `9`: add `1` to `pitch`; if `pitch` is evenly divisible by `3`, add `40` to `ascent_total` and add `1` to `steep_count`; otherwise, if `pitch` is evenly divisible by `2`, add `12` to `ascent_total`; otherwise add `10` to `rappel_total`. Print `ascent_total`, then `rappel_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
156
30
3
```

```tests
assert pitch == 9
assert ascent_total == 156
assert rappel_total == 30
assert steep_count == 3
```

```solution
pitch = 0
ascent_total = 0
rappel_total = 0
steep_count = 0
while pitch < 9:
    pitch += 1
    if pitch % 3 == 0:
        ascent_total += 40
        steep_count += 1
    elif pitch % 2 == 0:
        ascent_total += 12
    else:
        rappel_total += 10
print(ascent_total)
print(rappel_total)
print(steep_count)
```
