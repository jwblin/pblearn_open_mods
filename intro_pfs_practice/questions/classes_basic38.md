---
id: intro_pfs_practice.classes_basic38
type: code
title: Giving a WaterTreatment class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A utilities tool bundles a water-treatment process's flow rate, run time and chemical dose rate together with the ability to compute its own total chemical usage. Define a class named `WaterTreatment` whose `__init__` method takes three parameters (besides `self`), `flow_rate`, `hours` and `dose_rate`, storing each as an attribute of the same name. Give `WaterTreatment` a method named `chemical_used` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `WaterTreatment` instance named `plant` with `flow_rate` `5`, `hours` `4` and `dose_rate` `2`, then print its chemical used.

```starter
# your code here
```

```expected
40
```

```solution
class WaterTreatment:
    def __init__(self, flow_rate, hours, dose_rate):
        self.flow_rate = flow_rate
        self.hours = hours
        self.dose_rate = dose_rate

    def chemical_used(self):
        return self.flow_rate * self.hours * self.dose_rate


plant = WaterTreatment(5, 4, 2)
print(plant.chemical_used())
```
