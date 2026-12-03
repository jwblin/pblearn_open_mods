---
id: intro_pfs_practice.classes_basic39
type: code
title: Giving a EngineTest class a method combining three attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A test-bench tool bundles an engine's rpm, a torque factor and its cylinder count together with the ability to compute its own test output score. Define a class named `EngineTest` whose `__init__` method takes three parameters (besides `self`), `rpm`, `torque_factor` and `cylinders`, storing each as an attribute of the same name. Give `EngineTest` a method named `output` that takes no parameters besides `self` and returns the product of all three of the instance's own attributes. Create a `EngineTest` instance named `engine` with `rpm` `100`, `torque_factor` `2` and `cylinders` `4`, then print its output.

```starter
# your code here
```

```expected
800
```

```solution
class EngineTest:
    def __init__(self, rpm, torque_factor, cylinders):
        self.rpm = rpm
        self.torque_factor = torque_factor
        self.cylinders = cylinders

    def output(self):
        return self.rpm * self.torque_factor * self.cylinders


engine = EngineTest(100, 2, 4)
print(engine.output())
```
