---
id: intro_pfs_practice.classes_basic26
type: code
title: Giving a Vehicle2 class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A dynamics tool bundles a vehicle's mass and velocity together with the ability to compute both its momentum and its kinetic energy on demand. Define a class named `Vehicle2` whose `__init__` method takes two parameters (besides `self`), `mass` and `velocity`, storing each as an attribute of the same name. Give `Vehicle2` two methods, `momentum` and `kinetic_energy`, each taking no parameters besides `self`: `momentum` returns `mass * velocity`, and `kinetic_energy` returns `0.5 * mass * velocity ** 2` -- both computed from the instance's own `mass` and `velocity`. Create a `Vehicle2` instance named `car2` with `mass` `4` and `velocity` `5`. Print its momentum, then print its kinetic energy.

```starter
# your code here
```

```expected
20
50.0
```

```solution
class Vehicle2:
    def __init__(self, mass, velocity):
        self.mass = mass
        self.velocity = velocity

    def momentum(self):
        return self.mass * self.velocity

    def kinetic_energy(self):
        return 0.5 * self.mass * self.velocity ** 2


car2 = Vehicle2(4, 5)
print(car2.momentum())
print(car2.kinetic_energy())
```
