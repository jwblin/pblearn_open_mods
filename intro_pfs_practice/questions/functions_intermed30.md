---
id: intro_pfs_practice.functions_intermed30
type: code
title: Packaging an outlier-excluding average into a function (latency)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long latency that must be excluded entirely from any average, not just capped. Define a function named `average_latency` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_latency` with the list `[19.4, 16.8, 865.2, 18.4, 10.4, 725.5]` as `times` and `42.0` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
16.25
```

```tests
result2 = average_latency([18.2, 17.4, 955.2], 50.0)
assert abs(result2 - 17.799999999999997) < 1e-9
```

```solution
def average_latency(times, max_valid):
    valid_total = 0
    valid_count = 0
    for time in times:
        if time > max_valid:
            continue
        valid_total += time
        valid_count += 1
    return valid_total / valid_count


print(average_latency([19.4, 16.8, 865.2, 18.4, 10.4, 725.5], 42.0))
```
