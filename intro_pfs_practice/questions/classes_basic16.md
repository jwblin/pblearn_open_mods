---
id: intro_pfs_practice.classes_basic16
type: code
title: Giving a ReactionBatch class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A chemistry tool bundles a reaction batch's raw yield and waste together with the ability to compute its own net yield. Define a class named `ReactionBatch` whose `__init__` method takes two parameters (besides `self`), `yield_g` and `waste_g`, storing each as an attribute of the same name. Give `ReactionBatch` a method named `net_yield` that takes no parameters (besides `self`) and returns $$Y_{net} = \text{yield\_g} - \text{waste\_g}$$, computed from the instance's own `yield_g` and `waste_g`. Create a `ReactionBatch` instance named `batch` with `yield_g` `80` and `waste_g` `20`. Print its net yield.

```starter
# your code here
```

```expected
60
```

```solution
class ReactionBatch:
    def __init__(self, yield_g, waste_g):
        self.yield_g = yield_g
        self.waste_g = waste_g

    def net_yield(self):
        return self.yield_g - self.waste_g


batch = ReactionBatch(80, 20)
print(batch.net_yield())
```
