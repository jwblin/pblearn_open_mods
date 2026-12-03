---
id: intro_pfs_practice.classes_basic17
type: code
title: Giving a Gearbox class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A drivetrain tool bundles a gearbox's input speed and gear ratio together with the ability to compute its own output speed. Define a class named `Gearbox` whose `__init__` method takes two parameters (besides `self`), `input_rpm` and `ratio`, storing each as an attribute of the same name. Give `Gearbox` a method named `output_rpm` that takes no parameters (besides `self`) and returns $$\text{rpm}_{out} = \frac{\text{input\_rpm}}{\text{ratio}}$$, computed from the instance's own `input_rpm` and `ratio`. Create a `Gearbox` instance named `gb` with `input_rpm` `3000` and `ratio` `5`. Print its output speed.

```starter
# your code here
```

```expected
600.0
```

```solution
class Gearbox:
    def __init__(self, input_rpm, ratio):
        self.input_rpm = input_rpm
        self.ratio = ratio

    def output_rpm(self):
        return self.input_rpm / self.ratio


gb = Gearbox(3000, 5)
print(gb.output_rpm())
```
