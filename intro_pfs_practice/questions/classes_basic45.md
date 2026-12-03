---
id: intro_pfs_practice.classes_basic45
type: code
title: Storing a derived attribute computed once in __init__ (CircleDiameter)
teaches: classes_basic
requires: functions_intermed, scope
---
A geometry tool bundles a circle's radius with its diameter, computed once, up front, rather than recomputing it every time it's needed. Define a class named `CircleDiameter` whose `__init__` method takes one parameter (besides `self`), `radius`: store `radius` as an attribute of the same name, and also store a second attribute, `diameter`, set to twice `radius`, computed right there in `__init__` rather than in a separate method. Create a `CircleDiameter` instance named `circ` with `radius` `7`, then print its diameter.

```starter
# your code here
```

```expected
14
```

```solution
class CircleDiameter:
    def __init__(self, radius):
        self.radius = radius
        self.diameter = radius * 2


circ = CircleDiameter(7)
print(circ.diameter)
```
