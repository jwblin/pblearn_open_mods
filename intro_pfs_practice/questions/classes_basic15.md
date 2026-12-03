---
id: intro_pfs_practice.classes_basic15
type: code
title: Giving a Mixture class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A chemistry tool bundles two reagent volumes in a mixture together with the ability to compute their own combined total. Define a class named `Mixture` whose `__init__` method takes two parameters (besides `self`), `volume_a` and `volume_b`, storing each as an attribute of the same name. Give `Mixture` a method named `total_volume` that takes no parameters (besides `self`) and returns $$V = \text{volume\_a} + \text{volume\_b}$$, computed from the instance's own `volume_a` and `volume_b`. Create a `Mixture` instance named `mix` with `volume_a` `15` and `volume_b` `25`. Print its total volume.

```starter
# your code here
```

```expected
40
```

```solution
class Mixture:
    def __init__(self, volume_a, volume_b):
        self.volume_a = volume_a
        self.volume_b = volume_b

    def total_volume(self):
        return self.volume_a + self.volume_b


mix = Mixture(15, 25)
print(mix.total_volume())
```
