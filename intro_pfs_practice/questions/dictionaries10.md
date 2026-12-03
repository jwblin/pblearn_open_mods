---
id: intro_pfs_practice.dictionaries10
type: code
title: Building a list of station ids over a threshold in well depths
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of well depths is `{'S2': 7.4, 'S5': 22.1, 'S3': 31.8, 'S4': 23.7}`. Assign `station_data` that dictionary. Using a loop, build up `over_limit`, a new list containing the station id of every entry in `station_data` whose measurement is greater than `7.5`, in the order they appear in `station_data`, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
['S5', 'S3', 'S4']
```

```tests
assert station_data == {'S2': 7.4, 'S5': 22.1, 'S3': 31.8, 'S4': 23.7}
assert over_limit == ['S5', 'S3', 'S4']
```

```solution
station_data = {'S2': 7.4, 'S5': 22.1, 'S3': 31.8, 'S4': 23.7}
over_limit = []
for sid, value in station_data.items():
    if value > 7.5:
        over_limit.append(sid)
print(over_limit)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
