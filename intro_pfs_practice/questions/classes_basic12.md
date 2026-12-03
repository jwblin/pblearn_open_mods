---
id: intro_pfs_practice.classes_basic12
type: code
title: Giving a Beam class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A structural-analysis tool bundles a beam's length and applied load together with the ability to compute its own bending moment. Define a class named `Beam` whose `__init__` method takes two parameters (besides `self`), `length` and `load`, storing each as an attribute of the same name. Give `Beam` a method named `moment` that takes no parameters (besides `self`) and returns $$M = \text{length} \times \text{load}$$, computed from the instance's own `length` and `load`. Create a `Beam` instance named `bm` with `length` `4` and `load` `10`. Print its moment.

```starter
# your code here
```

```expected
40
```

```solution
class Beam:
    def __init__(self, length, load):
        self.length = length
        self.load = load

    def moment(self):
        return self.length * self.load


bm = Beam(4, 10)
print(bm.moment())
```
