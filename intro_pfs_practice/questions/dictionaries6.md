---
id: intro_pfs_practice.dictionaries6
type: code
title: Looking up a soil moisture by id
teaches: dictionaries
requires: lists
---
Three stations were measured, each named by its own id: `"S3"` at `16.4`, `"S4"` at `6.8`, `"S5"` at `41.2`. Assign `station_data` a dictionary mapping each station id to its measurement. Print the measurement for `"S5"`.

```starter
# your code here
```

```expected
41.2
```

```tests
assert station_data == {'S3': 16.4, 'S4': 6.8, 'S5': 41.2}
```

```solution
station_data = {'S3': 16.4, 'S4': 6.8, 'S5': 41.2}
print(station_data["S5"])
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
