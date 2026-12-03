---
id: intro_pfs_practice.classes_basic11
type: code
title: Giving a Projectile class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A ballistics simulation bundles a projectile's mass and speed together with the ability to compute its own momentum. Define a class named `Projectile` whose `__init__` method takes two parameters (besides `self`), `mass` and `speed`, storing each as an attribute of the same name. Give `Projectile` a method named `momentum` that takes no parameters (besides `self`) and returns $$p = \text{mass} \times \text{speed}$$, computed from the instance's own `mass` and `speed`. Create a `Projectile` instance named `proj` with `mass` `5` and `speed` `6`. Print its momentum.

```starter
# your code here
```

```expected
30
```

```solution
class Projectile:
    def __init__(self, mass, speed):
        self.mass = mass
        self.speed = speed

    def momentum(self):
        return self.mass * self.speed


proj = Projectile(5, 6)
print(proj.momentum())
```
