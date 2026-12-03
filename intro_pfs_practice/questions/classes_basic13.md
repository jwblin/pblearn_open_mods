---
id: intro_pfs_practice.classes_basic13
type: code
title: Giving a Circuit3 class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An electronics tool bundles a circuit's voltage and current together with the ability to compute its own power. Define a class named `Circuit3` whose `__init__` method takes two parameters (besides `self`), `voltage` and `current`, storing each as an attribute of the same name. Give `Circuit3` a method named `power` that takes no parameters (besides `self`) and returns $$P = V \times I$$, computed from the instance's own `voltage` and `current`. Create a `Circuit3` instance named `ckt` with `voltage` `12` and `current` `3`. Print its power.

```starter
# your code here
```

```expected
36
```

```solution
class Circuit3:
    def __init__(self, voltage, current):
        self.voltage = voltage
        self.current = current

    def power(self):
        return self.voltage * self.current


ckt = Circuit3(12, 3)
print(ckt.power())
```
