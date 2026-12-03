---
id: intro_pfs_practice.classes_basic23
type: code
title: Giving a Thruster class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
An aerospace tool bundles a thruster's thrust and burn time together with the ability to compute its own total impulse. Define a class named `Thruster` whose `__init__` method takes two parameters (besides `self`), `thrust` and `burn_time`, storing each as an attribute of the same name. Give `Thruster` a method named `impulse` that takes no parameters (besides `self`) and returns $$J = \text{thrust} \times \text{burn\_time}$$, computed from the instance's own `thrust` and `burn_time`. Create a `Thruster` instance named `thr` with `thrust` `50` and `burn_time` `4`. Print its impulse.

```starter
# your code here
```

```expected
200
```

```solution
class Thruster:
    def __init__(self, thrust, burn_time):
        self.thrust = thrust
        self.burn_time = burn_time

    def impulse(self):
        return self.thrust * self.burn_time


thr = Thruster(50, 4)
print(thr.impulse())
```
