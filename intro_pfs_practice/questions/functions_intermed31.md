---
id: intro_pfs_practice.functions_intermed31
type: code
title: Packaging an outlier-excluding average into a function (cycle_time)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long cycle time that must be excluded entirely from any average, not just capped. Define a function named `average_cycle_time` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_cycle_time` with the list `[17.4, 19.1, 892.4, 14.3, 15.6, 726.8]` as `times` and `34.1` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
16.599999999999998
```

```tests
result2 = average_cycle_time([15.9, 18.7, 935.3], 50.0)
assert abs(result2 - 17.3) < 1e-9
```

```solution
def average_cycle_time(times, max_valid):
    valid_total = 0
    valid_count = 0
    for time in times:
        if time > max_valid:
            continue
        valid_total += time
        valid_count += 1
    return valid_total / valid_count


print(average_cycle_time([17.4, 19.1, 892.4, 14.3, 15.6, 726.8], 34.1))
```
