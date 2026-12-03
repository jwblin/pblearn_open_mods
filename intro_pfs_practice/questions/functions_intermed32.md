---
id: intro_pfs_practice.functions_intermed32
type: code
title: Packaging an outlier-excluding average into a function (run_time)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long run time that must be excluded entirely from any average, not just capped. Define a function named `average_run_time` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_run_time` with the list `[11.3, 13.8, 979.7, 12.3, 13.4, 710.5]` as `times` and `39.4` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
12.700000000000001
```

```tests
result2 = average_run_time([12.7, 14.4, 834.9], 50.0)
assert abs(result2 - 13.55) < 1e-9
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


print(average_run_time([11.3, 13.8, 979.7, 12.3, 13.4, 710.5], 39.4))
```
