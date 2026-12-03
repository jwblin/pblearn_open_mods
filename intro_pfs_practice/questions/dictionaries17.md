---
id: intro_pfs_practice.dictionaries17
type: code
title: Building a list of station ids over a threshold in sensor readings
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of sensor readings is `{'S5': 15.5, 'S4': 2.6, 'S1': 25.6, 'S3': 45.6}`. Assign `station_data` that dictionary. Using a loop, build up `over_limit`, a new list containing the station id of every entry in `station_data` whose measurement is greater than `34.4`, in the order they appear in `station_data`, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
['S3']
```

```tests
assert station_data == {'S5': 15.5, 'S4': 2.6, 'S1': 25.6, 'S3': 45.6}
assert over_limit == ['S3']
```

```solution
station_data = {'S5': 15.5, 'S4': 2.6, 'S1': 25.6, 'S3': 45.6}
over_limit = []
for sid, value in station_data.items():
    if value > 34.4:
        over_limit.append(sid)
print(over_limit)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
