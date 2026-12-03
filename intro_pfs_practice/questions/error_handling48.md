---
id: intro_pfs_practice.error_handling48
type: code
title: Stopping a wind-speed batch once too many readings are rejected
teaches: error_handling
requires: functions_intermed, for_loops_basic, for_loop_control
---
A batch of measured wind speeds needs validating one at a time,
but inspection should stop entirely once `3` rejections have
occurred, rather than checking the rest. Assign `speeds` the
list `[14.0, -6.0, 11.0, -2.0, 9.0, -8.0]`. Define a function
named `validate_speed` that takes one parameter, `speed`: if
`speed` is negative, `raise` a `ValueError` with the message
`"speed cannot be negative"`; otherwise return `speed`. Using a
`for` loop over `speeds`, use a `try`/`except` block inside the
loop body to call `validate_speed` on each entry and append the
result to a list named `valid`; if a `ValueError` occurs, add
`1` to a counter named `rejected_count`, then `break` out of
the loop entirely once `rejected_count` reaches `3`. Print
`valid`, then print `rejected_count`.

```starter
speeds = [14.0, -6.0, 11.0, -2.0, 9.0, -8.0]
# your code here
```

```expected
[14.0, 11.0, 9.0]
3
```

```tests
assert valid == [14.0, 11.0, 9.0]
assert rejected_count == 3
```

```solution
speeds = [14.0, -6.0, 11.0, -2.0, 9.0, -8.0]
valid = []
rejected_count = 0


def validate_speed(speed):
    if speed < 0:
        raise ValueError("speed cannot be negative")
    return speed


for item in speeds:
    try:
        valid.append(validate_speed(item))
    except ValueError:
        rejected_count += 1
        if rejected_count >= 3:
            break

print(valid)
print(rejected_count)
```
