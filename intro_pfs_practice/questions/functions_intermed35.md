---
id: intro_pfs_practice.functions_intermed35
type: code
title: Packaging an outlier-excluding average into a function (latency)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long latency that must be excluded entirely from any average, not just capped. Define a function named `average_latency` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_latency` with the list `[10.6, 16.0, 774.5, 13.1, 18.5, 886.9]` as `times` and `33.6` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
14.55
```

```tests
result2 = average_latency([17.1, 16.1, 925.5], 50.0)
assert abs(result2 - 16.6) < 1e-9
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


print(average_latency([10.6, 16.0, 774.5, 13.1, 18.5, 886.9], 33.6))
```
