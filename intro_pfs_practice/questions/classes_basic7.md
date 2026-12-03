---
id: intro_pfs_practice.classes_basic7
type: code
title: Defining a minimal Circuit class with two stored attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A bench-test tool bundles a circuit's label together with its resistance, rather than tracking them as two separate variables. Define a class named `Circuit` whose `__init__` method takes two parameters (besides `self`), `label` and `resistance`, and stores each as an attribute of the same name. Create a `Circuit` instance named `circuit` with `label` `"Board A"` and `resistance` `220`. Print its label, then print its resistance.

```starter
# your code here
```

```expected
Board A
220
```

```solution
class Circuit:
    def __init__(self, label, resistance):
        self.label = label
        self.resistance = resistance


circuit = Circuit("Board A", 220)
print(circuit.label)
print(circuit.resistance)
```
