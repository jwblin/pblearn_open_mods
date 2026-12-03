---
id: intro_pfs_practice.dictionaries18
type: code
title: Building a list of station ids over a threshold in well depths
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of well depths is `{'S3': 13.7, 'S4': 29.8, 'S5': 18.4, 'S1': 13.0}`. Assign `station_data` that dictionary. Using a loop, build up `over_limit`, a new list containing the station id of every entry in `station_data` whose measurement is greater than `17.8`, in the order they appear in `station_data`, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
['S4', 'S5']
```

```tests
assert station_data == {'S3': 13.7, 'S4': 29.8, 'S5': 18.4, 'S1': 13.0}
assert over_limit == ['S4', 'S5']
```

```solution
station_data = {'S3': 13.7, 'S4': 29.8, 'S5': 18.4, 'S1': 13.0}
over_limit = []
for sid, value in station_data.items():
    if value > 17.8:
        over_limit.append(sid)
print(over_limit)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
