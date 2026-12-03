---
id: intro_pfs_practice.classes_basic32
type: code
title: Giving a FluidFlow class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A fluid-dynamics tool bundles a pipe's flow rate and cross-sectional area together with the ability to compute both its flow velocity and its flux on demand. Define a class named `FluidFlow` whose `__init__` method takes two parameters (besides `self`), `flow_rate` and `cross_area`, storing each as an attribute of the same name. Give `FluidFlow` two methods, `velocity` and `flux`, each taking no parameters besides `self`: `velocity` returns `flow_rate / cross_area`, and `flux` returns `flow_rate * cross_area` -- both computed from the instance's own `flow_rate` and `cross_area`. Create a `FluidFlow` instance named `flow` with `flow_rate` `20` and `cross_area` `4`. Print its velocity, then print its flux.

```starter
# your code here
```

```expected
5.0
80
```

```solution
class FluidFlow:
    def __init__(self, flow_rate, cross_area):
        self.flow_rate = flow_rate
        self.cross_area = cross_area

    def velocity(self):
        return self.flow_rate / self.cross_area

    def flux(self):
        return self.flow_rate * self.cross_area


flow = FluidFlow(20, 4)
print(flow.velocity())
print(flow.flux())
```
