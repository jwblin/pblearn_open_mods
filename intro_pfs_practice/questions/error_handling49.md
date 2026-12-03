---
id: intro_pfs_practice.error_handling49
type: code
title: Stopping a torque-test batch once too many readings are rejected
teaches: error_handling
requires: functions_intermed, for_loops_basic, for_loop_control
---
A batch of measured torque readings needs validating one at a
time, but inspection should stop entirely once `2` rejections
have occurred, rather than checking the rest. Assign `torques`
the list `[40.0, -15.0, 30.0, -5.0, 25.0]`. Define a function
named `validate_torque` that takes one parameter, `torque`: if
`torque` is negative, `raise` a `ValueError` with the message
`"torque cannot be negative"`; otherwise return `torque`. Using
a `for` loop over `torques`, use a `try`/`except` block inside
the loop body to call `validate_torque` on each entry and
append the result to a list named `valid`; if a `ValueError`
occurs, add `1` to a counter named `rejected_count`, then
`break` out of the loop entirely once `rejected_count` reaches
`2`. Print `valid`, then print `rejected_count`.

```starter
torques = [40.0, -15.0, 30.0, -5.0, 25.0]
# your code here
```

```expected
[40.0, 30.0]
2
```

```tests
assert valid == [40.0, 30.0]
assert rejected_count == 2
```

```solution
torques = [40.0, -15.0, 30.0, -5.0, 25.0]
valid = []
rejected_count = 0


def validate_torque(torque):
    if torque < 0:
        raise ValueError("torque cannot be negative")
    return torque


for item in torques:
    try:
        valid.append(validate_torque(item))
    except ValueError:
        rejected_count += 1
        if rejected_count >= 2:
            break

print(valid)
print(rejected_count)
```
