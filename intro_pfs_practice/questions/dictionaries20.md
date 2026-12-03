---
id: intro_pfs_practice.dictionaries20
type: code
title: Counting soil moistures below a threshold
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of soil moistures is `{'S3': 49.6, 'S2': 20.1, 'S4': 4.0, 'S5': 26.9}`. Assign `station_data` that dictionary. Using a loop, count how many of the measurements in `station_data` are less than `47.4`, assigning the result to `count`. Print `count`.

```starter
# your code here
```

```expected
3
```

```tests
assert station_data == {'S3': 49.6, 'S2': 20.1, 'S4': 4.0, 'S5': 26.9}
assert count == 3
```

```solution
station_data = {'S3': 49.6, 'S2': 20.1, 'S4': 4.0, 'S5': 26.9}
count = 0
for value in station_data.values():
    if value < 47.4:
        count += 1
print(count)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
