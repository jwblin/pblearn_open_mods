---
id: intro_pfs_practice.dictionaries24
type: code
title: Counting sensor readings below a threshold
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of sensor readings is `{'S2': 4.4, 'S1': 13.9, 'S5': 41.3, 'S3': 3.3}`. Assign `station_data` that dictionary. Using a loop, count how many of the measurements in `station_data` are less than `12.3`, assigning the result to `count`. Print `count`.

```starter
# your code here
```

```expected
2
```

```tests
assert station_data == {'S2': 4.4, 'S1': 13.9, 'S5': 41.3, 'S3': 3.3}
assert count == 2
```

```solution
station_data = {'S2': 4.4, 'S1': 13.9, 'S5': 41.3, 'S3': 3.3}
count = 0
for value in station_data.values():
    if value < 12.3:
        count += 1
print(count)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
