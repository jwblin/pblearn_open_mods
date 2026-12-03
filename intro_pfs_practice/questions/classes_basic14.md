---
id: intro_pfs_practice.classes_basic14
type: code
title: Giving a Vehicle class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A dynamics simulation bundles a vehicle's mass and acceleration together with the ability to compute its own driving force. Define a class named `Vehicle` whose `__init__` method takes two parameters (besides `self`), `mass` and `acceleration`, storing each as an attribute of the same name. Give `Vehicle` a method named `force` that takes no parameters (besides `self`) and returns $$F = \text{mass} \times \text{acceleration}$$, computed from the instance's own `mass` and `acceleration`. Create a `Vehicle` instance named `car` with `mass` `10` and `acceleration` `5`. Print its force.

```starter
# your code here
```

```expected
50
```

```solution
class Vehicle:
    def __init__(self, mass, acceleration):
        self.mass = mass
        self.acceleration = acceleration

    def force(self):
        return self.mass * self.acceleration


car = Vehicle(10, 5)
print(car.force())
```
