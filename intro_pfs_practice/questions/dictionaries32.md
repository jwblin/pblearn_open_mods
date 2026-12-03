---
id: intro_pfs_practice.dictionaries32
type: code
title: Adding a new station to a dictionary of soil moistures
teaches: dictionaries
requires: lists
---
Assign `station_data` the dictionary `{'S2': 21.4, 'S3': 49.7}`. A new station, `"S1"`, was just measured at `38.3`. Add it to `station_data`, then print `station_data`.

```starter
# your code here
```

```expected
{'S2': 21.4, 'S3': 49.7, 'S1': 38.3}
```

```tests
assert station_data == {'S2': 21.4, 'S3': 49.7, 'S1': 38.3}
```

```solution
station_data = {'S2': 21.4, 'S3': 49.7}
station_data["S1"] = 38.3
print(station_data)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
