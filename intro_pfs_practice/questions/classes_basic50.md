---
id: intro_pfs_practice.classes_basic50
type: code
title: Storing a derived attribute computed once in __init__ (SquareField)
teaches: classes_basic
requires: functions_intermed, scope
---
A land-survey tool bundles a square field's side length with its perimeter, computed once, up front, rather than recomputing it every time it's needed. Define a class named `SquareField` whose `__init__` method takes one parameter (besides `self`), `side`: store `side` as an attribute of the same name, and also store a second attribute, `perimeter`, set to `4` times `side`, computed right there in `__init__` rather than in a separate method. Create a `SquareField` instance named `field2` with `side` `9`, then print its perimeter.

```starter
# your code here
```

```expected
36
```

```solution
class SquareField:
    def __init__(self, side):
        self.side = side
        self.perimeter = 4 * side


field2 = SquareField(9)
print(field2.perimeter)
```
