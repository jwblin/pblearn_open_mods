---
id: intro_pfs_practice.dictionaries29
type: code
title: Adding a new station to a dictionary of well depths
teaches: dictionaries
requires: lists
---
Assign `station_data` the dictionary `{'S3': 6.4, 'S1': 16.1}`. A new station, `"S2"`, was just measured at `49.8`. Add it to `station_data`, then print `station_data`.

```starter
# your code here
```

```expected
{'S3': 6.4, 'S1': 16.1, 'S2': 49.8}
```

```tests
assert station_data == {'S3': 6.4, 'S1': 16.1, 'S2': 49.8}
```

```solution
station_data = {'S3': 6.4, 'S1': 16.1}
station_data["S2"] = 49.8
print(station_data)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
