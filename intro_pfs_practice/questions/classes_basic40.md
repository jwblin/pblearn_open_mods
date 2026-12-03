---
id: intro_pfs_practice.classes_basic40
type: code
title: Giving a DroneFlight class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A drone-planning tool bundles a flight's speed, duration and a battery-draw factor together with the ability to compute its own estimated energy use. Define a class named `DroneFlight` whose `__init__` method takes three parameters (besides `self`), `speed`, `time` and `battery_factor`, storing each as an attribute of the same name. Give `DroneFlight` a method named `energy_used` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `DroneFlight` instance named `drone` with `speed` `10`, `time` `3` and `battery_factor` `2`, then print its energy used.

```starter
# your code here
```

```expected
60
```

```solution
class DroneFlight:
    def __init__(self, speed, time, battery_factor):
        self.speed = speed
        self.time = time
        self.battery_factor = battery_factor

    def energy_used(self):
        return self.speed * self.time * self.battery_factor


drone = DroneFlight(10, 3, 2)
print(drone.energy_used())
```
