---
id: intro_pfs_practice.dictionaries3
type: code
title: Looking up a well depth by id
teaches: dictionaries
requires: lists
---
Three stations were measured, each named by its own id: `"S3"` at `7.2`, `"S1"` at `34.5`, `"S2"` at `49.9`. Assign `station_data` a dictionary mapping each station id to its measurement. Print the measurement for `"S1"`.

```starter
# your code here
```

```expected
34.5
```

```tests
assert station_data == {'S3': 7.2, 'S1': 34.5, 'S2': 49.9}
```

```solution
station_data = {'S3': 7.2, 'S1': 34.5, 'S2': 49.9}
print(station_data["S1"])
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
