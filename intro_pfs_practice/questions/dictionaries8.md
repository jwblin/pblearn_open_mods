---
id: intro_pfs_practice.dictionaries8
type: code
title: Looking up a panel voltage by id
teaches: dictionaries
requires: lists
---
Three stations were measured, each named by its own id: `"S4"` at `10.9`, `"S2"` at `26.6`, `"S5"` at `13.4`. Assign `station_data` a dictionary mapping each station id to its measurement. Print the measurement for `"S2"`.

```starter
# your code here
```

```expected
26.6
```

```tests
assert station_data == {'S4': 10.9, 'S2': 26.6, 'S5': 13.4}
```

```solution
station_data = {'S4': 10.9, 'S2': 26.6, 'S5': 13.4}
print(station_data["S2"])
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
