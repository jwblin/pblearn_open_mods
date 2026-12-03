---
id: intro_pfs_practice.classes_basic31
type: code
title: Giving a Orbit class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An orbital-mechanics tool bundles a satellite's apogee and perigee together with the ability to compute both its semi-major axis and the gap between the two on demand. Define a class named `Orbit` whose `__init__` method takes two parameters (besides `self`), `apogee` and `perigee`, storing each as an attribute of the same name. Give `Orbit` two methods, `semi_major_axis` and `apsis_gap`, each taking no parameters besides `self`: `semi_major_axis` returns `(apogee + perigee) / 2`, and `apsis_gap` returns `apogee - perigee` -- both computed from the instance's own `apogee` and `perigee`. Create a `Orbit` instance named `orbit` with `apogee` `800` and `perigee` `600`. Print its semi major axis, then print its apsis gap.

```starter
# your code here
```

```expected
700.0
200
```

```solution
class Orbit:
    def __init__(self, apogee, perigee):
        self.apogee = apogee
        self.perigee = perigee

    def semi_major_axis(self):
        return (self.apogee + self.perigee) / 2

    def apsis_gap(self):
        return self.apogee - self.perigee


orbit = Orbit(800, 600)
print(orbit.semi_major_axis())
print(orbit.apsis_gap())
```
