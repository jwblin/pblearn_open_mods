---
id: intro_pfs_practice.functions_intermed42
type: code
title: Packaging an outlier-excluding average into a function (run_time)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long run time that must be excluded entirely from any average, not just capped. Define a function named `average_run_time` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_run_time` with the list `[14.0, 15.1, 537.1, 11.6, 10.4, 571.9]` as `times` and `59.2` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
12.775
```

```tests
result2 = average_run_time([18.6, 17.1, 949.8], 50.0)
assert abs(result2 - 17.85) < 1e-9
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


print(average_run_time([14.0, 15.1, 537.1, 11.6, 10.4, 571.9], 59.2))
```
