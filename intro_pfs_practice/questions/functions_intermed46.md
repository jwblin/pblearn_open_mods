---
id: intro_pfs_practice.functions_intermed46
type: code
title: Packaging an outlier-excluding average into a function (cycle_time)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long cycle time that must be excluded entirely from any average, not just capped. Define a function named `average_cycle_time` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_cycle_time` with the list `[19.7, 14.7, 716.7, 17.2, 13.8, 783.5]` as `times` and `59.4` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
16.349999999999998
```

```tests
result2 = average_cycle_time([10.4, 14.6, 668.2], 50.0)
assert abs(result2 - 12.5) < 1e-9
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


print(average_cycle_time([19.7, 14.7, 716.7, 17.2, 13.8, 783.5], 59.4))
```
