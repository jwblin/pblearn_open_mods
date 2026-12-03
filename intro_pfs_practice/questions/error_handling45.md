---
id: intro_pfs_practice.error_handling45
type: code
title: Stopping a titration batch once too many samples are rejected
teaches: error_handling
requires: functions_intermed, for_loops_basic, for_loop_control
---
A batch of titration volumes needs validating one at a time,
but inspection should stop entirely once `2` rejections have
occurred, rather than checking the rest. Assign `volumes` the
list `[12.0, -4.0, 9.0, -1.0, 6.0]`. Define a function named
`validate_volume` that takes one parameter, `volume`: if
`volume` is negative, `raise` a `ValueError` with the message
`"volume cannot be negative"`; otherwise return `volume`. Using
a `for` loop over `volumes`, use a `try`/`except` block inside
the loop body to call `validate_volume` on each entry and
append the result to a list named `valid`; if a `ValueError`
occurs, add `1` to a counter named `rejected_count`, then
`break` out of the loop entirely once `rejected_count` reaches
`2`. Print `valid`, then print `rejected_count`.

```starter
volumes = [12.0, -4.0, 9.0, -1.0, 6.0]
# your code here
```

```expected
[12.0, 9.0]
2
```

```tests
assert valid == [12.0, 9.0]
assert rejected_count == 2
```

```solution
volumes = [12.0, -4.0, 9.0, -1.0, 6.0]
valid = []
rejected_count = 0


def validate_volume(volume):
    if volume < 0:
        raise ValueError("volume cannot be negative")
    return volume


for item in volumes:
    try:
        valid.append(validate_volume(item))
    except ValueError:
        rejected_count += 1
        if rejected_count >= 2:
            break

print(valid)
print(rejected_count)
```
