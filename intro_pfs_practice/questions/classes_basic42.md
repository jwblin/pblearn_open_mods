---
id: intro_pfs_practice.classes_basic42
type: code
title: Giving a IrrigationSystem class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An agriculture tool bundles an irrigation system's flow rate, run time and number of fields together with the ability to compute its own total water delivered. Define a class named `IrrigationSystem` whose `__init__` method takes three parameters (besides `self`), `rate`, `hours` and `fields`, storing each as an attribute of the same name. Give `IrrigationSystem` a method named `total_water` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `IrrigationSystem` instance named `irrigation` with `rate` `8`, `hours` `3` and `fields` `2`, then print its total water.

```starter
# your code here
```

```expected
48
```

```solution
class IrrigationSystem:
    def __init__(self, rate, hours, fields):
        self.rate = rate
        self.hours = hours
        self.fields = fields

    def total_water(self):
        return self.rate * self.hours * self.fields


irrigation = IrrigationSystem(8, 3, 2)
print(irrigation.total_water())
```
