---
id: intro_pfs_practice.classes_basic29
type: code
title: Giving a Circuit4 class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An electronics tool bundles two resistors' values together with the ability to compute both their series total and their difference on demand. Define a class named `Circuit4` whose `__init__` method takes two parameters (besides `self`), `resistance1` and `resistance2`, storing each as an attribute of the same name. Give `Circuit4` two methods, `series_total` and `difference`, each taking no parameters besides `self`: `series_total` returns `resistance1 + resistance2`, and `difference` returns `resistance1 - resistance2` -- both computed from the instance's own `resistance1` and `resistance2`. Create a `Circuit4` instance named `ckt4` with `resistance1` `10` and `resistance2` `4`. Print its series total, then print its difference.

```starter
# your code here
```

```expected
14
6
```

```solution
class Circuit4:
    def __init__(self, resistance1, resistance2):
        self.resistance1 = resistance1
        self.resistance2 = resistance2

    def series_total(self):
        return self.resistance1 + self.resistance2

    def difference(self):
        return self.resistance1 - self.resistance2


ckt4 = Circuit4(10, 4)
print(ckt4.series_total())
print(ckt4.difference())
```
