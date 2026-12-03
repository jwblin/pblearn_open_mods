---
id: intro_pfs_practice.classes_basic18
type: code
title: Giving a Battery3 class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A power-budget tool bundles a battery's capacity and draw rate together with the ability to compute its own remaining runtime. Define a class named `Battery3` whose `__init__` method takes two parameters (besides `self`), `capacity` and `draw_rate`, storing each as an attribute of the same name. Give `Battery3` a method named `hours_left` that takes no parameters (besides `self`) and returns $$h = \frac{\text{capacity}}{\text{draw\_rate}}$$, computed from the instance's own `capacity` and `draw_rate`. Create a `Battery3` instance named `batt` with `capacity` `100` and `draw_rate` `4`. Print its hours left.

```starter
# your code here
```

```expected
25.0
```

```solution
class Battery3:
    def __init__(self, capacity, draw_rate):
        self.capacity = capacity
        self.draw_rate = draw_rate

    def hours_left(self):
        return self.capacity / self.draw_rate


batt = Battery3(100, 4)
print(batt.hours_left())
```
