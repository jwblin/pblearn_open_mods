---
id: intro_pfs_practice.dictionaries13
type: code
title: Building a list of station ids over a threshold in soil moistures
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of soil moistures is `{'S4': 29.5, 'S2': 30.0, 'S3': 18.6, 'S1': 36.7}`. Assign `station_data` that dictionary. Using a loop, build up `over_limit`, a new list containing the station id of every entry in `station_data` whose measurement is greater than `24.8`, in the order they appear in `station_data`, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
['S4', 'S2', 'S1']
```

```tests
assert station_data == {'S4': 29.5, 'S2': 30.0, 'S3': 18.6, 'S1': 36.7}
assert over_limit == ['S4', 'S2', 'S1']
```

```solution
station_data = {'S4': 29.5, 'S2': 30.0, 'S3': 18.6, 'S1': 36.7}
over_limit = []
for sid, value in station_data.items():
    if value > 24.8:
        over_limit.append(sid)
print(over_limit)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
