---
id: intro_pfs_practice.dictionaries14
type: code
title: Building a list of station ids over a threshold in tank levels
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of tank levels is `{'S3': 45.1, 'S2': 9.2, 'S1': 22.0, 'S5': 30.2}`. Assign `station_data` that dictionary. Using a loop, build up `over_limit`, a new list containing the station id of every entry in `station_data` whose measurement is greater than `38.2`, in the order they appear in `station_data`, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
['S3']
```

```tests
assert station_data == {'S3': 45.1, 'S2': 9.2, 'S1': 22.0, 'S5': 30.2}
assert over_limit == ['S3']
```

```solution
station_data = {'S3': 45.1, 'S2': 9.2, 'S1': 22.0, 'S5': 30.2}
over_limit = []
for sid, value in station_data.items():
    if value > 38.2:
        over_limit.append(sid)
print(over_limit)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
