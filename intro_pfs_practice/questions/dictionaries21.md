---
id: intro_pfs_practice.dictionaries21
type: code
title: Counting tank levels below a threshold
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of tank levels is `{'S2': 41.4, 'S1': 11.7, 'S4': 15.9, 'S5': 20.0}`. Assign `station_data` that dictionary. Using a loop, count how many of the measurements in `station_data` are less than `12.7`, assigning the result to `count`. Print `count`.

```starter
# your code here
```

```expected
1
```

```tests
assert station_data == {'S2': 41.4, 'S1': 11.7, 'S4': 15.9, 'S5': 20.0}
assert count == 1
```

```solution
station_data = {'S2': 41.4, 'S1': 11.7, 'S4': 15.9, 'S5': 20.0}
count = 0
for value in station_data.values():
    if value < 12.7:
        count += 1
print(count)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
