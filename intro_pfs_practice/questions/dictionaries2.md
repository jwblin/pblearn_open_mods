---
id: intro_pfs_practice.dictionaries2
type: code
title: Looking up a sensor reading by id
teaches: dictionaries
requires: lists
---
Three stations were measured, each named by its own id: `"S2"` at `32.4`, `"S5"` at `10.2`, `"S1"` at `4.5`. Assign `station_data` a dictionary mapping each station id to its measurement. Print the measurement for `"S2"`.

```starter
# your code here
```

```expected
32.4
```

```tests
assert station_data == {'S2': 32.4, 'S5': 10.2, 'S1': 4.5}
```

```solution
station_data = {'S2': 32.4, 'S5': 10.2, 'S1': 4.5}
print(station_data["S2"])
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
