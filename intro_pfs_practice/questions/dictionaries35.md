---
id: intro_pfs_practice.dictionaries35
type: code
title: Removing a faulty station from a dictionary of panel voltages
teaches: dictionaries
requires: lists
---
Assign `station_data` the dictionary `{'S4': 6.0, 'S2': 29.9, 'S1': 16.1}`. Station `"S2"` is known to be faulty and must be removed entirely using `del`. Print `station_data`.

```starter
# your code here
```

```expected
{'S4': 6.0, 'S1': 16.1}
```

```tests
assert station_data == {'S4': 6.0, 'S1': 16.1}
```

```solution
station_data = {'S4': 6.0, 'S2': 29.9, 'S1': 16.1}
del station_data["S2"]
print(station_data)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
