---
id: intro_pfs_practice.functions_intermed50
type: code
title: Packaging an outlier-excluding average into a function (latency)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long latency that must be excluded entirely from any average, not just capped. Define a function named `average_latency` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_latency` with the list `[19.4, 17.0, 950.0, 16.3, 11.0, 699.5]` as `times` and `44.0` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
15.925
```

```tests
result2 = average_latency([15.6, 14.5, 976.8], 50.0)
assert abs(result2 - 15.05) < 1e-9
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


print(average_latency([19.4, 17.0, 950.0, 16.3, 11.0, 699.5], 44.0))
```
