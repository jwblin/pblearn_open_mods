---
id: intro_pfs_practice.functions_intermed34
type: code
title: Packaging an outlier-excluding average into a function (settle_time)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long settle time that must be excluded entirely from any average, not just capped. Define a function named `average_settle_time` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_settle_time` with the list `[17.8, 14.3, 899.9, 10.8, 10.9, 771.0]` as `times` and `44.6` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
13.450000000000001
```

```tests
result2 = average_settle_time([13.5, 16.9, 741.2], 50.0)
assert abs(result2 - 15.2) < 1e-9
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


print(average_settle_time([17.8, 14.3, 899.9, 10.8, 10.9, 771.0], 44.6))
```
