---
id: intro_pfs_practice.classes_basic20
type: code
title: Giving a HeatExchanger class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A thermal tool bundles a heat exchanger's hot-side and cold-side temperatures together with the ability to compute its own temperature difference. Define a class named `HeatExchanger` whose `__init__` method takes two parameters (besides `self`), `hot_temp` and `cold_temp`, storing each as an attribute of the same name. Give `HeatExchanger` a method named `delta_t` that takes no parameters (besides `self`) and returns $$\Delta T = \text{hot\_temp} - \text{cold\_temp}$$, computed from the instance's own `hot_temp` and `cold_temp`. Create a `HeatExchanger` instance named `hx` with `hot_temp` `90` and `cold_temp` `30`. Print its temperature difference.

```starter
# your code here
```

```expected
60
```

```solution
class HeatExchanger:
    def __init__(self, hot_temp, cold_temp):
        self.hot_temp = hot_temp
        self.cold_temp = cold_temp

    def delta_t(self):
        return self.hot_temp - self.cold_temp


hx = HeatExchanger(90, 30)
print(hx.delta_t())
```
