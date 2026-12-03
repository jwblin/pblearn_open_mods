---
id: intro_pfs_practice.classes_basic28
type: code
title: Giving a ReactionVessel class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A chemistry tool bundles a reaction vessel's volume and reagent concentration together with the ability to compute both the moles present and an estimated reagent mass on demand. Define a class named `ReactionVessel` whose `__init__` method takes two parameters (besides `self`), `volume` and `concentration`, storing each as an attribute of the same name. Give `ReactionVessel` two methods, `moles` and `mass_estimate`, each taking no parameters besides `self`: `moles` returns `volume * concentration`, and `mass_estimate` returns `volume * concentration * 2` -- both computed from the instance's own `volume` and `concentration`. Create a `ReactionVessel` instance named `vessel` with `volume` `5` and `concentration` `2`. Print its moles, then print its mass estimate.

```starter
# your code here
```

```expected
10
20
```

```solution
class ReactionVessel:
    def __init__(self, volume, concentration):
        self.volume = volume
        self.concentration = concentration

    def moles(self):
        return self.volume * self.concentration

    def mass_estimate(self):
        return self.volume * self.concentration * 2


vessel = ReactionVessel(5, 2)
print(vessel.moles())
print(vessel.mass_estimate())
```
