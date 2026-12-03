---
id: intro_pfs_practice.classes_basic1
type: code
title: Defining a minimal StarCatalogEntry class with two stored attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An astronomy catalog bundles a star's name together with its apparent magnitude, rather than tracking them as two separate variables. Define a class named `StarCatalogEntry` whose `__init__` method takes two parameters (besides `self`), `name` and `magnitude`, and stores each as an attribute of the same name. Create a `StarCatalogEntry` instance named `star` with `name` `"Vega"` and `magnitude` `0.03`. Print its name, then print its magnitude.

```starter
# your code here
```

```expected
Vega
0.03
```

```solution
class StarCatalogEntry:
    def __init__(self, name, magnitude):
        self.name = name
        self.magnitude = magnitude


star = StarCatalogEntry("Vega", 0.03)
print(star.name)
print(star.magnitude)
```
