---
id: intro_pfs_practice.dictionaries31
type: code
title: Adding a new station to a dictionary of turbine outputs
teaches: dictionaries
requires: lists
---
Assign `station_data` the dictionary `{'S1': 27.1, 'S5': 14.5}`. A new station, `"S2"`, was just measured at `12.1`. Add it to `station_data`, then print `station_data`.

```starter
# your code here
```

```expected
{'S1': 27.1, 'S5': 14.5, 'S2': 12.1}
```

```tests
assert station_data == {'S1': 27.1, 'S5': 14.5, 'S2': 12.1}
```

```solution
station_data = {'S1': 27.1, 'S5': 14.5}
station_data["S2"] = 12.1
print(station_data)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
