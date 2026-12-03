---
id: intro_pfs_practice.dictionaries1
type: code
title: Looking up a sample measurement by id
teaches: dictionaries
requires: lists
---
Three stations were measured, each named by its own id: `"S3"` at `45.6`, `"S5"` at `40.3`, `"S4"` at `44.6`. Assign `station_data` a dictionary mapping each station id to its measurement. Print the measurement for `"S4"`.

```starter
# your code here
```

```expected
44.6
```

```tests
assert station_data == {'S3': 45.6, 'S5': 40.3, 'S4': 44.6}
```

```solution
station_data = {'S3': 45.6, 'S5': 40.3, 'S4': 44.6}
print(station_data["S4"])
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
