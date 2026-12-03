---
id: intro_pfs_practice.classes_basic22
type: code
title: Giving a PumpStation class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A utilities tool bundles a pump station's flow rate and operating hours together with the ability to compute its own total volume pumped. Define a class named `PumpStation` whose `__init__` method takes two parameters (besides `self`), `flow_rate` and `hours`, storing each as an attribute of the same name. Give `PumpStation` a method named `total_pumped` that takes no parameters (besides `self`) and returns $$V = \text{flow\_rate} \times \text{hours}$$, computed from the instance's own `flow_rate` and `hours`. Create a `PumpStation` instance named `pump` with `flow_rate` `20` and `hours` `3`. Print its total pumped.

```starter
# your code here
```

```expected
60
```

```solution
class PumpStation:
    def __init__(self, flow_rate, hours):
        self.flow_rate = flow_rate
        self.hours = hours

    def total_pumped(self):
        return self.flow_rate * self.hours


pump = PumpStation(20, 3)
print(pump.total_pumped())
```
