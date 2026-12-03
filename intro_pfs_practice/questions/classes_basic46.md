---
id: intro_pfs_practice.classes_basic46
type: code
title: Storing a derived attribute computed once in __init__ (SphereOutline)
teaches: classes_basic
requires: functions_intermed, scope
---
A geometry tool bundles a sphere's radius with its radius squared (a factor used repeatedly in later surface-area and volume work), computed once, up front, rather than recomputing it every time it's needed. Define a class named `SphereOutline` whose `__init__` method takes one parameter (besides `self`), `radius`: store `radius` as an attribute of the same name, and also store a second attribute, `radius_squared`, set to `radius` squared, computed right there in `__init__` rather than in a separate method. Create a `SphereOutline` instance named `sph` with `radius` `5`, then print its radius squared.

```starter
# your code here
```

```expected
25
```

```solution
class SphereOutline:
    def __init__(self, radius):
        self.radius = radius
        self.radius_squared = radius ** 2


sph = SphereOutline(5)
print(sph.radius_squared)
```
