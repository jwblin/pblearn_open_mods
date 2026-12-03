---
id: intro_pfs_practice.dictionaries30
type: code
title: Adding a new station to a dictionary of buoy temperatures
teaches: dictionaries
requires: lists
---
Assign `station_data` the dictionary `{'S4': 14.1, 'S5': 39.5}`. A new station, `"S1"`, was just measured at `23.1`. Add it to `station_data`, then print `station_data`.

```starter
# your code here
```

```expected
{'S4': 14.1, 'S5': 39.5, 'S1': 23.1}
```

```tests
assert station_data == {'S4': 14.1, 'S5': 39.5, 'S1': 23.1}
```

```solution
station_data = {'S4': 14.1, 'S5': 39.5}
station_data["S1"] = 23.1
print(station_data)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
