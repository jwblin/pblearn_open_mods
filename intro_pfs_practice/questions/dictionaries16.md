---
id: intro_pfs_practice.dictionaries16
type: code
title: Building a list of station ids over a threshold in sample measurements
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of sample measurements is `{'S5': 42.7, 'S1': 2.8, 'S2': 16.7, 'S3': 8.6}`. Assign `station_data` that dictionary. Using a loop, build up `over_limit`, a new list containing the station id of every entry in `station_data` whose measurement is greater than `25.1`, in the order they appear in `station_data`, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
['S5']
```

```tests
assert station_data == {'S5': 42.7, 'S1': 2.8, 'S2': 16.7, 'S3': 8.6}
assert over_limit == ['S5']
```

```solution
station_data = {'S5': 42.7, 'S1': 2.8, 'S2': 16.7, 'S3': 8.6}
over_limit = []
for sid, value in station_data.items():
    if value > 25.1:
        over_limit.append(sid)
print(over_limit)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
