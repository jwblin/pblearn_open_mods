---
id: intro_pfs_practice.error_handling47
type: code
title: Stopping a load-test batch once too many readings are rejected
teaches: error_handling
requires: functions_intermed, for_loops_basic, for_loop_control
---
A batch of measured structural loads needs validating one at a
time, but inspection should stop entirely once `2` rejections
have occurred, rather than checking the rest. Assign `loads`
the list `[300.0, -50.0, 220.0, -40.0, 180.0]`. Define a
function named `validate_load` that takes one parameter,
`load`: if `load` is negative, `raise` a `ValueError` with the
message `"load cannot be negative"`; otherwise return `load`.
Using a `for` loop over `loads`, use a `try`/`except` block
inside the loop body to call `validate_load` on each entry and
append the result to a list named `valid`; if a `ValueError`
occurs, add `1` to a counter named `rejected_count`, then
`break` out of the loop entirely once `rejected_count` reaches
`2`. Print `valid`, then print `rejected_count`.

```starter
loads = [300.0, -50.0, 220.0, -40.0, 180.0]
# your code here
```

```expected
[300.0, 220.0]
2
```

```tests
assert valid == [300.0, 220.0]
assert rejected_count == 2
```

```solution
loads = [300.0, -50.0, 220.0, -40.0, 180.0]
valid = []
rejected_count = 0


def validate_load(load):
    if load < 0:
        raise ValueError("load cannot be negative")
    return load


for item in loads:
    try:
        valid.append(validate_load(item))
    except ValueError:
        rejected_count += 1
        if rejected_count >= 2:
            break

print(valid)
print(rejected_count)
```
