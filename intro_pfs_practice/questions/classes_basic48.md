---
id: intro_pfs_practice.classes_basic48
type: code
title: Storing a derived attribute computed once in __init__ (Sample2)
teaches: classes_basic
requires: functions_intermed, scope
---
A lab-inventory tool bundles a sample's mass in milligrams with its mass in grams, computed once, up front, rather than recomputing it every time it's needed. Define a class named `Sample2` whose `__init__` method takes one parameter (besides `self`), `mass_mg`: store `mass_mg` as an attribute of the same name, and also store a second attribute, `mass_g`, set to `mass_mg` divided by `1000`, computed right there in `__init__` rather than in a separate method. Create a `Sample2` instance named `samp` with `mass_mg` `5000`, then print its mass in grams.

```starter
# your code here
```

```expected
5.0
```

```solution
class Sample2:
    def __init__(self, mass_mg):
        self.mass_mg = mass_mg
        self.mass_g = mass_mg / 1000


samp = Sample2(5000)
print(samp.mass_g)
```
