---
id: intro_pfs_practice.dictionaries26
type: code
title: Counting buoy temperatures below a threshold
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of buoy temperatures is `{'S5': 15.7, 'S3': 48.1, 'S4': 15.6, 'S2': 5.3}`. Assign `station_data` that dictionary. Using a loop, count how many of the measurements in `station_data` are less than `7.5`, assigning the result to `count`. Print `count`.

```starter
# your code here
```

```expected
1
```

```tests
assert station_data == {'S5': 15.7, 'S3': 48.1, 'S4': 15.6, 'S2': 5.3}
assert count == 1
```

```solution
station_data = {'S5': 15.7, 'S3': 48.1, 'S4': 15.6, 'S2': 5.3}
count = 0
for value in station_data.values():
    if value < 7.5:
        count += 1
print(count)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
