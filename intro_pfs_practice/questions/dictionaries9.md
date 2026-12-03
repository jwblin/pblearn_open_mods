---
id: intro_pfs_practice.dictionaries9
type: code
title: Looking up a sample measurement by id
teaches: dictionaries
requires: lists
---
Three stations were measured, each named by its own id: `"S3"` at `44.6`, `"S5"` at `29.3`, `"S2"` at `28.0`. Assign `station_data` a dictionary mapping each station id to its measurement. Print the measurement for `"S2"`.

```starter
# your code here
```

```expected
28.0
```

```tests
assert station_data == {'S3': 44.6, 'S5': 29.3, 'S2': 28.0}
```

```solution
station_data = {'S3': 44.6, 'S5': 29.3, 'S2': 28.0}
print(station_data["S2"])
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
