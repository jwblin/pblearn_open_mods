---
id: intro_pfs_practice.classes_basic27
type: code
title: Giving a Battery4 class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A circuit-test tool bundles a battery's voltage and current together with the ability to compute both its delivered power and its effective resistance on demand. Define a class named `Battery4` whose `__init__` method takes two parameters (besides `self`), `voltage` and `current`, storing each as an attribute of the same name. Give `Battery4` two methods, `power` and `resistance`, each taking no parameters besides `self`: `power` returns `voltage * current`, and `resistance` returns `voltage / current` -- both computed from the instance's own `voltage` and `current`. Create a `Battery4` instance named `bat4` with `voltage` `12` and `current` `4`. Print its power, then print its resistance.

```starter
# your code here
```

```expected
48
3.0
```

```solution
class Battery4:
    def __init__(self, voltage, current):
        self.voltage = voltage
        self.current = current

    def power(self):
        return self.voltage * self.current

    def resistance(self):
        return self.voltage / self.current


bat4 = Battery4(12, 4)
print(bat4.power())
print(bat4.resistance())
```
