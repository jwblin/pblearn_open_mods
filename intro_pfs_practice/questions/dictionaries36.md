---
id: intro_pfs_practice.dictionaries36
type: code
title: Removing a faulty station from a dictionary of sample measurements
teaches: dictionaries
requires: lists
---
Assign `station_data` the dictionary `{'S5': 35.6, 'S1': 45.6, 'S4': 34.9}`. Station `"S5"` is known to be faulty and must be removed entirely using `del`. Print `station_data`.

```starter
# your code here
```

```expected
{'S1': 45.6, 'S4': 34.9}
```

```tests
assert station_data == {'S1': 45.6, 'S4': 34.9}
```

```solution
station_data = {'S5': 35.6, 'S1': 45.6, 'S4': 34.9}
del station_data["S5"]
print(station_data)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
