---
id: intro_pfs_practice.classes_basic35
type: code
title: Giving a ReactorBatch class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A chemistry tool bundles a reactor batch's volume, concentration and molar mass together with the ability to compute its own total dissolved mass. Define a class named `ReactorBatch` whose `__init__` method takes three parameters (besides `self`), `volume`, `concentration` and `molar_mass`, storing each as an attribute of the same name. Give `ReactorBatch` a method named `total_mass` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `ReactorBatch` instance named `batch2` with `volume` `2`, `concentration` `3` and `molar_mass` `5`, then print its total mass.

```starter
# your code here
```

```expected
30
```

```solution
class ReactorBatch:
    def __init__(self, volume, concentration, molar_mass):
        self.volume = volume
        self.concentration = concentration
        self.molar_mass = molar_mass

    def total_mass(self):
        return self.volume * self.concentration * self.molar_mass


batch2 = ReactorBatch(2, 3, 5)
print(batch2.total_mass())
```
