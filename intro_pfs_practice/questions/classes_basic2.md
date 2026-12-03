---
id: intro_pfs_practice.classes_basic2
type: code
title: Defining a minimal ChemicalSample class with two stored attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A chemistry inventory bundles a sample's label together with its mass, rather than tracking them as two separate variables. Define a class named `ChemicalSample` whose `__init__` method takes two parameters (besides `self`), `label` and `mass`, and stores each as an attribute of the same name. Create a `ChemicalSample` instance named `sample` with `label` `"NaCl batch 7"` and `mass` `12.5`. Print its label, then print its mass.

```starter
# your code here
```

```expected
NaCl batch 7
12.5
```

```solution
class ChemicalSample:
    def __init__(self, label, mass):
        self.label = label
        self.mass = mass


sample = ChemicalSample("NaCl batch 7", 12.5)
print(sample.label)
print(sample.mass)
```
