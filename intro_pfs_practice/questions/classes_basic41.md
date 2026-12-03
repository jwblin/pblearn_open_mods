---
id: intro_pfs_practice.classes_basic41
type: code
title: Giving a MiningOperation class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A logistics tool bundles a mining operation's truck count, load per truck and trips per day together with the ability to compute its own total ore moved. Define a class named `MiningOperation` whose `__init__` method takes three parameters (besides `self`), `trucks`, `load_per_truck` and `trips`, storing each as an attribute of the same name. Give `MiningOperation` a method named `total_ore` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `MiningOperation` instance named `mine` with `trucks` `5`, `load_per_truck` `4` and `trips` `3`, then print its total ore.

```starter
# your code here
```

```expected
60
```

```solution
class MiningOperation:
    def __init__(self, trucks, load_per_truck, trips):
        self.trucks = trucks
        self.load_per_truck = load_per_truck
        self.trips = trips

    def total_ore(self):
        return self.trucks * self.load_per_truck * self.trips


mine = MiningOperation(5, 4, 3)
print(mine.total_ore())
```
