---
id: intro_pfs_practice.classes_basic33
type: code
title: Giving a ThermalSystem class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A thermodynamics tool bundles a system's incoming and outgoing heat together with the ability to compute both its net heat and its efficiency ratio on demand. Define a class named `ThermalSystem` whose `__init__` method takes two parameters (besides `self`), `heat_in` and `heat_out`, storing each as an attribute of the same name. Give `ThermalSystem` two methods, `net_heat` and `efficiency_ratio`, each taking no parameters besides `self`: `net_heat` returns `heat_in - heat_out`, and `efficiency_ratio` returns `heat_out / heat_in` -- both computed from the instance's own `heat_in` and `heat_out`. Create a `ThermalSystem` instance named `sys` with `heat_in` `100` and `heat_out` `25`. Print its net heat, then print its efficiency ratio.

```starter
# your code here
```

```expected
75
0.25
```

```solution
class ThermalSystem:
    def __init__(self, heat_in, heat_out):
        self.heat_in = heat_in
        self.heat_out = heat_out

    def net_heat(self):
        return self.heat_in - self.heat_out

    def efficiency_ratio(self):
        return self.heat_out / self.heat_in


sys = ThermalSystem(100, 25)
print(sys.net_heat())
print(sys.efficiency_ratio())
```
