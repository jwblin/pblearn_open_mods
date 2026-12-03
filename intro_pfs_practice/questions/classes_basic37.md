---
id: intro_pfs_practice.classes_basic37
type: code
title: Giving a SolarField class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An energy-planning tool bundles a solar field's panel count, the area of each panel and their efficiency rating together with the ability to compute its own total power output. Define a class named `SolarField` whose `__init__` method takes three parameters (besides `self`), `panel_count`, `area_each` and `efficiency`, storing each as an attribute of the same name. Give `SolarField` a method named `total_power` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `SolarField` instance named `field` with `panel_count` `10`, `area_each` `2` and `efficiency` `5`, then print its total power.

```starter
# your code here
```

```expected
100
```

```solution
class SolarField:
    def __init__(self, panel_count, area_each, efficiency):
        self.panel_count = panel_count
        self.area_each = area_each
        self.efficiency = efficiency

    def total_power(self):
        return self.panel_count * self.area_each * self.efficiency


field = SolarField(10, 2, 5)
print(field.total_power())
```
