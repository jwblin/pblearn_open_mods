---
id: intro_pfs_practice.dictionaries22
type: code
title: Counting panel voltages below a threshold
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of panel voltages is `{'S2': 22.7, 'S1': 43.9, 'S5': 49.5, 'S3': 3.1}`. Assign `station_data` that dictionary. Using a loop, count how many of the measurements in `station_data` are less than `27.9`, assigning the result to `count`. Print `count`.

```starter
# your code here
```

```expected
2
```

```tests
assert station_data == {'S2': 22.7, 'S1': 43.9, 'S5': 49.5, 'S3': 3.1}
assert count == 2
```

```solution
station_data = {'S2': 22.7, 'S1': 43.9, 'S5': 49.5, 'S3': 3.1}
count = 0
for value in station_data.values():
    if value < 27.9:
        count += 1
print(count)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
