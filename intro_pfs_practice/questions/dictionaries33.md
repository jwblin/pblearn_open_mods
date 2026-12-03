---
id: intro_pfs_practice.dictionaries33
type: code
title: Removing a faulty station from a dictionary of soil moistures
teaches: dictionaries
requires: lists
---
Assign `station_data` the dictionary `{'S4': 8.6, 'S5': 29.3, 'S2': 47.9}`. Station `"S5"` is known to be faulty and must be removed entirely using `del`. Print `station_data`.

```starter
# your code here
```

```expected
{'S4': 8.6, 'S2': 47.9}
```

```tests
assert station_data == {'S4': 8.6, 'S2': 47.9}
```

```solution
station_data = {'S4': 8.6, 'S5': 29.3, 'S2': 47.9}
del station_data["S5"]
print(station_data)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
