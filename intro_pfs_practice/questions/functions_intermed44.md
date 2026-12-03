---
id: intro_pfs_practice.functions_intermed44
type: code
title: Packaging an outlier-excluding average into a function (settle_time)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long settle time that must be excluded entirely from any average, not just capped. Define a function named `average_settle_time` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_settle_time` with the list `[12.6, 10.1, 783.9, 15.6, 19.2, 574.3]` as `times` and `50.7` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
14.375
```

```tests
result2 = average_settle_time([16.5, 11.1, 957.1], 50.0)
assert abs(result2 - 13.8) < 1e-9
```

```solution
def average_settle_time(times, max_valid):
    valid_total = 0
    valid_count = 0
    for time in times:
        if time > max_valid:
            continue
        valid_total += time
        valid_count += 1
    return valid_total / valid_count


print(average_settle_time([12.6, 10.1, 783.9, 15.6, 19.2, 574.3], 50.7))
```
