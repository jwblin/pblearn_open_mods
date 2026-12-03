---
id: intro_pfs_practice.dictionaries37
type: code
title: Removing a faulty station from a dictionary of sensor readings
teaches: dictionaries
requires: lists
---
Assign `station_data` the dictionary `{'S5': 8.0, 'S1': 42.1, 'S3': 8.5}`. Station `"S5"` is known to be faulty and must be removed entirely using `del`. Print `station_data`.

```starter
# your code here
```

```expected
{'S1': 42.1, 'S3': 8.5}
```

```tests
assert station_data == {'S1': 42.1, 'S3': 8.5}
```

```solution
station_data = {'S5': 8.0, 'S1': 42.1, 'S3': 8.5}
del station_data["S5"]
print(station_data)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
