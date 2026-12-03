---
id: intro_pfs_practice.classes_basic34
type: code
title: Giving a ShippingContainer class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A logistics tool bundles a shipping container's weight, the distance it travels and the carrier's rate together with the ability to compute its own shipping cost. Define a class named `ShippingContainer` whose `__init__` method takes three parameters (besides `self`), `weight`, `distance` and `rate`, storing each as an attribute of the same name. Give `ShippingContainer` a method named `cost` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `ShippingContainer` instance named `container` with `weight` `20`, `distance` `100` and `rate` `0.05`, then print its cost.

```starter
# your code here
```

```expected
100.0
```

```solution
class ShippingContainer:
    def __init__(self, weight, distance, rate):
        self.weight = weight
        self.distance = distance
        self.rate = rate

    def cost(self):
        return self.weight * self.distance * self.rate


container = ShippingContainer(20, 100, 0.05)
print(container.cost())
```
