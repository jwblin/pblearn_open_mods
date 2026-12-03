---
id: intro_pfs_practice.dictionaries23
type: code
title: Counting sample measurements below a threshold
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of sample measurements is `{'S2': 44.8, 'S1': 27.7, 'S5': 7.2, 'S4': 1.2}`. Assign `station_data` that dictionary. Using a loop, count how many of the measurements in `station_data` are less than `12.0`, assigning the result to `count`. Print `count`.

```starter
# your code here
```

```expected
2
```

```tests
assert station_data == {'S2': 44.8, 'S1': 27.7, 'S5': 7.2, 'S4': 1.2}
assert count == 2
```

```solution
station_data = {'S2': 44.8, 'S1': 27.7, 'S5': 7.2, 'S4': 1.2}
count = 0
for value in station_data.values():
    if value < 12.0:
        count += 1
print(count)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
