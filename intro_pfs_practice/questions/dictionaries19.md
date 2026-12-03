---
id: intro_pfs_practice.dictionaries19
type: code
title: Counting turbine outputs below a threshold
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of turbine outputs is `{'S2': 16.5, 'S3': 23.6, 'S5': 4.4, 'S1': 3.2}`. Assign `station_data` that dictionary. Using a loop, count how many of the measurements in `station_data` are less than `22.0`, assigning the result to `count`. Print `count`.

```starter
# your code here
```

```expected
3
```

```tests
assert station_data == {'S2': 16.5, 'S3': 23.6, 'S5': 4.4, 'S1': 3.2}
assert count == 3
```

```solution
station_data = {'S2': 16.5, 'S3': 23.6, 'S5': 4.4, 'S1': 3.2}
count = 0
for value in station_data.values():
    if value < 22.0:
        count += 1
print(count)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
