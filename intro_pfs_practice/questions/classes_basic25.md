---
id: intro_pfs_practice.classes_basic25
type: code
title: Giving a Plot class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A land-survey tool bundles a rectangular plot's length and width together with the ability to compute both its area and its perimeter on demand. Define a class named `Plot` whose `__init__` method takes two parameters (besides `self`), `length` and `width`, storing each as an attribute of the same name. Give `Plot` two methods, `area` and `perimeter`, each taking no parameters besides `self`: `area` returns `length * width`, and `perimeter` returns `2 * (length + width)` -- both computed from the instance's own `length` and `width`. Create a `Plot` instance named `plot` with `length` `10` and `width` `6`. Print its area, then print its perimeter.

```starter
# your code here
```

```expected
60
32
```

```solution
class Plot:
    def __init__(self, length, width):
        self.length = length
        self.width = width

    def area(self):
        return self.length * self.width

    def perimeter(self):
        return 2 * (self.length + self.width)


plot = Plot(10, 6)
print(plot.area())
print(plot.perimeter())
```
