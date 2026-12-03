---
id: intro_pfs_practice.dictionaries27
type: code
title: Counting turbine outputs below a threshold
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of turbine outputs is `{'S1': 6.3, 'S2': 36.1, 'S3': 43.5, 'S5': 50.0}`. Assign `station_data` that dictionary. Using a loop, count how many of the measurements in `station_data` are less than `41.7`, assigning the result to `count`. Print `count`.

```starter
# your code here
```

```expected
2
```

```tests
assert station_data == {'S1': 6.3, 'S2': 36.1, 'S3': 43.5, 'S5': 50.0}
assert count == 2
```

```solution
station_data = {'S1': 6.3, 'S2': 36.1, 'S3': 43.5, 'S5': 50.0}
count = 0
for value in station_data.values():
    if value < 41.7:
        count += 1
print(count)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
