---
id: intro_pfs_practice.dictionaries15
type: code
title: Building a list of station ids over a threshold in panel voltages
teaches: dictionaries
requires: lists, for_loops_basic
---
A dictionary of panel voltages is `{'S1': 26.8, 'S4': 7.2, 'S2': 16.2, 'S5': 21.0}`. Assign `station_data` that dictionary. Using a loop, build up `over_limit`, a new list containing the station id of every entry in `station_data` whose measurement is greater than `25.0`, in the order they appear in `station_data`, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
['S1']
```

```tests
assert station_data == {'S1': 26.8, 'S4': 7.2, 'S2': 16.2, 'S5': 21.0}
assert over_limit == ['S1']
```

```solution
station_data = {'S1': 26.8, 'S4': 7.2, 'S2': 16.2, 'S5': 21.0}
over_limit = []
for sid, value in station_data.items():
    if value > 25.0:
        over_limit.append(sid)
print(over_limit)
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
