---
id: intro_pfs_practice.classes_basic10
type: code
title: Giving a Spring class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A mechanics simulation bundles a spring's stiffness and displacement together with the ability to compute its own stored energy. Define a class named `Spring` whose `__init__` method takes two parameters (besides `self`), `k` and `displacement`, storing each as an attribute of the same name. Give `Spring` a method named `energy` that takes no parameters (besides `self`) and returns $$E = \frac{1}{2} \times k \times \text{displacement}^2$$, computed from the instance's own `k` and `displacement`. Create a `Spring` instance named `spr` with `k` `4` and `displacement` `3`. Print its energy.

```starter
# your code here
```

```expected
18.0
```

```solution
class Spring:
    def __init__(self, k, displacement):
        self.k = k
        self.displacement = displacement

    def energy(self):
        return 0.5 * self.k * self.displacement ** 2


spr = Spring(4, 3)
print(spr.energy())
```
