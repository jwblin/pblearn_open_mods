---
id: intro_pfs_practice.classes_basic21
type: code
title: Giving a SolarPanel class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An energy tool bundles a solar panel's area and efficiency rating together with the ability to compute its own power output. Define a class named `SolarPanel` whose `__init__` method takes two parameters (besides `self`), `area` and `efficiency`, storing each as an attribute of the same name. Give `SolarPanel` a method named `power_output` that takes no parameters (besides `self`) and returns $$P = \text{area} \times \text{efficiency}$$, computed from the instance's own `area` and `efficiency`. Create a `SolarPanel` instance named `pnl` with `area` `10` and `efficiency` `15`. Print its power output.

```starter
# your code here
```

```expected
150
```

```solution
class SolarPanel:
    def __init__(self, area, efficiency):
        self.area = area
        self.efficiency = efficiency

    def power_output(self):
        return self.area * self.efficiency


pnl = SolarPanel(10, 15)
print(pnl.power_output())
```
