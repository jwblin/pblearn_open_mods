---
id: intro_pfs_practice.classes_basic9
type: code
title: Giving a Resistor class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A circuit-analysis tool bundles a resistor's current and resistance together with the ability to compute its own dissipated power. Define a class named `Resistor` whose `__init__` method takes two parameters (besides `self`), `current` and `resistance`, storing each as an attribute of the same name. Give `Resistor` a method named `power` that takes no parameters (besides `self`) and returns $$P = I^2 \times R$$, computed from the instance's own `current` and `resistance`. Create a `Resistor` instance named `res` with `current` `2` and `resistance` `5`. Print its power.

```starter
# your code here
```

```expected
20
```

```solution
class Resistor:
    def __init__(self, current, resistance):
        self.current = current
        self.resistance = resistance

    def power(self):
        return self.current ** 2 * self.resistance


res = Resistor(2, 5)
print(res.power())
```
