---
id: intro_pfs_practice.error_handling50
type: code
title: Stopping a depth-survey batch once too many readings are rejected
teaches: error_handling
requires: functions_intermed, for_loops_basic, for_loop_control
---
A batch of measured ocean depths needs validating one at a
time, but inspection should stop entirely once `2` rejections
have occurred, rather than checking the rest. Assign `depths`
the list `[1200.0, -300.0, 950.0, -100.0, 700.0]`. Define a
function named `validate_depth` that takes one parameter,
`depth`: if `depth` is negative, `raise` a `ValueError` with
the message `"depth cannot be negative"`; otherwise return
`depth`. Using a `for` loop over `depths`, use a `try`/`except`
block inside the loop body to call `validate_depth` on each
entry and append the result to a list named `valid`; if a
`ValueError` occurs, add `1` to a counter named
`rejected_count`, then `break` out of the loop entirely once
`rejected_count` reaches `2`. Print `valid`, then print
`rejected_count`.

```starter
depths = [1200.0, -300.0, 950.0, -100.0, 700.0]
# your code here
```

```expected
[1200.0, 950.0]
2
```

```tests
assert valid == [1200.0, 950.0]
assert rejected_count == 2
```

```solution
depths = [1200.0, -300.0, 950.0, -100.0, 700.0]
valid = []
rejected_count = 0


def validate_depth(depth):
    if depth < 0:
        raise ValueError("depth cannot be negative")
    return depth


for item in depths:
    try:
        valid.append(validate_depth(item))
    except ValueError:
        rejected_count += 1
        if rejected_count >= 2:
            break

print(valid)
print(rejected_count)
```
