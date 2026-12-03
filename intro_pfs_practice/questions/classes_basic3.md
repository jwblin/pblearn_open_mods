---
id: intro_pfs_practice.classes_basic3
type: code
title: Defining a minimal WeatherStation class with two stored attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A weather network bundles a station's name together with its elevation, rather than tracking them as two separate variables. Define a class named `WeatherStation` whose `__init__` method takes two parameters (besides `self`), `name` and `elevation`, and stores each as an attribute of the same name. Create a `WeatherStation` instance named `station` with `name` `"Ridge Station"` and `elevation` `1450`. Print its name, then print its elevation.

```starter
# your code here
```

```expected
Ridge Station
1450
```

```solution
class WeatherStation:
    def __init__(self, name, elevation):
        self.name = name
        self.elevation = elevation


station = WeatherStation("Ridge Station", 1450)
print(station.name)
print(station.elevation)
```
