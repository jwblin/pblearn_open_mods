---
id: intro_pfs_practice.functions_intermed37
type: code
title: Packaging an outlier-excluding average into a function (run_time)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long run time that must be excluded entirely from any average, not just capped. Define a function named `average_run_time` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_run_time` with the list `[19.8, 12.6, 574.2, 10.7, 16.1, 984.8]` as `times` and `44.2` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
14.799999999999999
```

```tests
result2 = average_run_time([15.3, 18.2, 934.9], 50.0)
assert abs(result2 - 16.75) < 1e-9
```

```solution
def average_run_time(times, max_valid):
    valid_total = 0
    valid_count = 0
    for time in times:
        if time > max_valid:
            continue
        valid_total += time
        valid_count += 1
    return valid_total / valid_count


print(average_run_time([19.8, 12.6, 574.2, 10.7, 16.1, 984.8], 44.2))
```
