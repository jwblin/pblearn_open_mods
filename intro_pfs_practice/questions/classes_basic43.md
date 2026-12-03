---
id: intro_pfs_practice.classes_basic43
type: code
title: Giving a WindTurbine class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An energy tool bundles a wind turbine's blade count, swept area and an air-density factor together with the ability to compute its own estimated power output. Define a class named `WindTurbine` whose `__init__` method takes three parameters (besides `self`), `blade_count`, `swept_area` and `density_factor`, storing each as an attribute of the same name. Give `WindTurbine` a method named `estimated_output` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `WindTurbine` instance named `turbine` with `blade_count` `3`, `swept_area` `20` and `density_factor` `2`, then print its estimated output.

```starter
# your code here
```

```expected
120
```

```solution
class WindTurbine:
    def __init__(self, blade_count, swept_area, density_factor):
        self.blade_count = blade_count
        self.swept_area = swept_area
        self.density_factor = density_factor

    def estimated_output(self):
        return self.blade_count * self.swept_area * self.density_factor


turbine = WindTurbine(3, 20, 2)
print(turbine.estimated_output())
```
