---
id: intro_pfs_practice.dictionaries11
type: code
title: Building a list of station ids over a threshold in buoy temperatures
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of buoy temperatures is `{'S4': 25.4, 'S1': 35.2, 'S5': 22.8, 'S3': 13.4}`. Assign `station_data` that dictionary. Using a loop, build up `over_limit`, a new list containing the station id of every entry in `station_data` whose measurement is greater than `29.4`, in the order they appear in `station_data`, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
['S1']
```

```tests
assert station_data == {'S4': 25.4, 'S1': 35.2, 'S5': 22.8, 'S3': 13.4}
assert over_limit == ['S1']
```

```solution
station_data = {'S4': 25.4, 'S1': 35.2, 'S5': 22.8, 'S3': 13.4}
over_limit = []
for sid, value in station_data.items():
    if value > 29.4:
        over_limit.append(sid)
print(over_limit)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
