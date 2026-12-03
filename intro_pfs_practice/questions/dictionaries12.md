---
id: intro_pfs_practice.dictionaries12
type: code
title: Building a list of station ids over a threshold in turbine outputs
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of turbine outputs is `{'S3': 26.5, 'S5': 33.2, 'S1': 45.2, 'S2': 35.5}`. Assign `station_data` that dictionary. Using a loop, build up `over_limit`, a new list containing the station id of every entry in `station_data` whose measurement is greater than `30.9`, in the order they appear in `station_data`, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
['S5', 'S1', 'S2']
```

```tests
assert station_data == {'S3': 26.5, 'S5': 33.2, 'S1': 45.2, 'S2': 35.5}
assert over_limit == ['S5', 'S1', 'S2']
```

```solution
station_data = {'S3': 26.5, 'S5': 33.2, 'S1': 45.2, 'S2': 35.5}
over_limit = []
for sid, value in station_data.items():
    if value > 30.9:
        over_limit.append(sid)
print(over_limit)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
