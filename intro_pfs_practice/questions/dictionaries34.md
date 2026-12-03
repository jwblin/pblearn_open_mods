---
id: intro_pfs_practice.dictionaries34
type: code
title: Removing a faulty station from a dictionary of tank levels
teaches: dictionaries
requires: lists
---
Assign `station_data` the dictionary `{'S2': 24.3, 'S4': 10.3, 'S3': 29.1}`. Station `"S2"` is known to be faulty and must be removed entirely using `del`. Print `station_data`.

```starter
# your code here
```

```expected
{'S4': 10.3, 'S3': 29.1}
```

```tests
assert station_data == {'S4': 10.3, 'S3': 29.1}
```

```solution
station_data = {'S2': 24.3, 'S4': 10.3, 'S3': 29.1}
del station_data["S2"]
print(station_data)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
