---
id: intro_pfs_practice.classes_basic36
type: code
title: Giving a BeamLoad class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A structural tool bundles a beam's applied force, length and a safety factor together with the ability to compute its own design moment. Define a class named `BeamLoad` whose `__init__` method takes three parameters (besides `self`), `force`, `length` and `factor`, storing each as an attribute of the same name. Give `BeamLoad` a method named `moment` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `BeamLoad` instance named `beam` with `force` `10`, `length` `4` and `factor` `2`, then print its moment.

```starter
# your code here
```

```expected
80
```

```solution
class BeamLoad:
    def __init__(self, force, length, factor):
        self.force = force
        self.length = length
        self.factor = factor

    def moment(self):
        return self.force * self.length * self.factor


beam = BeamLoad(10, 4, 2)
print(beam.moment())
```
