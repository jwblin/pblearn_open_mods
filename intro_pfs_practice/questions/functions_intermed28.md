---
id: intro_pfs_practice.functions_intermed28
type: code
title: Packaging an outlier-excluding average into a function (response_time)
teaches: functions_intermed
requires: functions_basic, conditionals, for_loops_basic, for_loop_control
---
A team times a repeated process, but an occasional glitch logs an impossibly long response time that must be excluded entirely from any average, not just capped. Define a function named `average_response_time` that takes two parameters, `times` (a list) and `max_valid`, and returns the average of just the entries of `times` that are at or below `max_valid`, skipping the rest with `continue`. Use a `for` loop inside the function to compute the result. Call `average_response_time` with the list `[11.4, 10.2, 740.0, 18.0, 14.4, 739.0]` as `times` and `50.6` as `max_valid`, and print the result.

```starter
# your code here
```

```expected
13.5
```

```tests
result2 = average_response_time([19.0, 18.3, 863.6], 50.0)
assert abs(result2 - 18.65) < 1e-9
```

```solution
def average_response_time(times, max_valid):
    valid_total = 0
    valid_count = 0
    for time in times:
        if time > max_valid:
            continue
        valid_total += time
        valid_count += 1
    return valid_total / valid_count


print(average_response_time([11.4, 10.2, 740.0, 18.0, 14.4, 739.0], 50.6))
```
