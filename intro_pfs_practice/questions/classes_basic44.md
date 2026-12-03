---
id: intro_pfs_practice.classes_basic44
type: code
title: Storing a derived attribute computed once in __init__ (Cube)
teaches: classes_basic
requires: functions_intermed, scope
---
A geometry tool bundles a cube's side length with its volume, computed once, up front, rather than recomputing it every time it's needed. Define a class named `Cube` whose `__init__` method takes one parameter (besides `self`), `side`: store `side` as an attribute of the same name, and also store a second attribute, `volume`, set to `side` cubed, computed right there in `__init__` rather than in a separate method. Create a `Cube` instance named `cube` with `side` `3`, then print its volume.

```starter
# your code here
```

```expected
27
```

```solution
class Cube:
    def __init__(self, side):
        self.side = side
        self.volume = side ** 3


cube = Cube(3)
print(cube.volume)
```
