---
id: intro_pfs_practice.classes_basic6
type: code
title: Defining a minimal Satellite class with two stored attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A mission-control tool bundles a satellite's name together with its altitude, rather than tracking them as two separate variables. Define a class named `Satellite` whose `__init__` method takes two parameters (besides `self`), `name` and `altitude`, and stores each as an attribute of the same name. Create a `Satellite` instance named `sat` with `name` `"Relay-3"` and `altitude` `550`. Print its name, then print its altitude.

```starter
# your code here
```

```expected
Relay-3
550
```

```solution
class Satellite:
    def __init__(self, name, altitude):
        self.name = name
        self.altitude = altitude


sat = Satellite("Relay-3", 550)
print(sat.name)
print(sat.altitude)
```
