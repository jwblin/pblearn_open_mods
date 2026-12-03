---
id: intro_pfs_practice.classes_basic24
type: code
title: Giving a SolarArray class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An energy-planning tool bundles a rectangular solar array's width and height together with the ability to compute both its area and its perimeter on demand. Define a class named `SolarArray` whose `__init__` method takes two parameters (besides `self`), `width` and `height`, storing each as an attribute of the same name. Give `SolarArray` two methods, `area` and `perimeter`, each taking no parameters besides `self`: `area` returns `width * height`, and `perimeter` returns `2 * (width + height)` -- both computed from the instance's own `width` and `height`. Create a `SolarArray` instance named `arr` with `width` `5` and `height` `4`. Print its area, then print its perimeter.

```starter
# your code here
```

```expected
20
18
```

```solution
class SolarArray:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def perimeter(self):
        return 2 * (self.width + self.height)


arr = SolarArray(5, 4)
print(arr.area())
print(arr.perimeter())
```
