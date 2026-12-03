---
id: intro_pfs_practice.classes_basic5
type: code
title: Defining a minimal RockSample class with two stored attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A geology lab bundles a rock sample's type together with its density, rather than tracking them as two separate variables. Define a class named `RockSample` whose `__init__` method takes two parameters (besides `self`), `type_name` and `density`, and stores each as an attribute of the same name. Create a `RockSample` instance named `rock` with `type_name` `"basalt"` and `density` `2.9`. Print its type name, then print its density.

```starter
# your code here
```

```expected
basalt
2.9
```

```solution
class RockSample:
    def __init__(self, type_name, density):
        self.type_name = type_name
        self.density = density


rock = RockSample("basalt", 2.9)
print(rock.type_name)
print(rock.density)
```
