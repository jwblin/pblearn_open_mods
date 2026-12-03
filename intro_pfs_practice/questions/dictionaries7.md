---
id: intro_pfs_practice.dictionaries7
type: code
title: Looking up a tank level by id
teaches: dictionaries
requires: lists
---
Three stations were measured, each named by its own id: `"S3"` at `30.9`, `"S4"` at `49.4`, `"S5"` at `22.6`. Assign `station_data` a dictionary mapping each station id to its measurement. Print the measurement for `"S5"`.

```starter
# your code here
```

```expected
22.6
```

```tests
assert station_data == {'S3': 30.9, 'S4': 49.4, 'S5': 22.6}
```

```solution
station_data = {'S3': 30.9, 'S4': 49.4, 'S5': 22.6}
print(station_data["S5"])
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
