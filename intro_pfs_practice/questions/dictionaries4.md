---
id: intro_pfs_practice.dictionaries4
type: code
title: Looking up a buoy temperature by id
teaches: dictionaries
requires: lists
---
Three stations were measured, each named by its own id: `"S2"` at `41.5`, `"S1"` at `37.5`, `"S5"` at `47.5`. Assign `station_data` a dictionary mapping each station id to its measurement. Print the measurement for `"S1"`.

```starter
# your code here
```

```expected
37.5
```

```tests
assert station_data == {'S2': 41.5, 'S1': 37.5, 'S5': 47.5}
```

```solution
station_data = {'S2': 41.5, 'S1': 37.5, 'S5': 47.5}
print(station_data["S1"])
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
