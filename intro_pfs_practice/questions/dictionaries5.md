---
id: intro_pfs_practice.dictionaries5
type: code
title: Looking up a turbine output by id
teaches: dictionaries
requires: lists
---
Three stations were measured, each named by its own id: `"S3"` at `45.0`, `"S2"` at `27.9`, `"S4"` at `49.1`. Assign `station_data` a dictionary mapping each station id to its measurement. Print the measurement for `"S4"`.

```starter
# your code here
```

```expected
49.1
```

```tests
assert station_data == {'S3': 45.0, 'S2': 27.9, 'S4': 49.1}
```

```solution
station_data = {'S3': 45.0, 'S2': 27.9, 'S4': 49.1}
print(station_data["S4"])
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
