---
id: intro_pfs_practice.classes_basic8
type: code
title: Defining a minimal SoilPlot class with two stored attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A soil survey bundles a plot's id code together with its pH, rather than tracking them as two separate variables. Define a class named `SoilPlot` whose `__init__` method takes two parameters (besides `self`), `id_code` and `ph`, and stores each as an attribute of the same name. Create a `SoilPlot` instance named `plot` with `id_code` `"Plot-9"` and `ph` `6.5`. Print its id code, then print its ph.

```starter
# your code here
```

```expected
Plot-9
6.5
```

```solution
class SoilPlot:
    def __init__(self, id_code, ph):
        self.id_code = id_code
        self.ph = ph


plot = SoilPlot("Plot-9", 6.5)
print(plot.id_code)
print(plot.ph)
```
