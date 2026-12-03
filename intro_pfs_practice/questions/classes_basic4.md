---
id: intro_pfs_practice.classes_basic4
type: code
title: Defining a minimal Patient class with two stored attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A clinic bundles a patient's id code together with their weight, rather than tracking them as two separate variables. Define a class named `Patient` whose `__init__` method takes two parameters (besides `self`), `id_code` and `weight`, and stores each as an attribute of the same name. Create a `Patient` instance named `patient` with `id_code` `"P-204"` and `weight` `68.0`. Print its id code, then print its weight.

```starter
# your code here
```

```expected
P-204
68.0
```

```solution
class Patient:
    def __init__(self, id_code, weight):
        self.id_code = id_code
        self.weight = weight


patient = Patient("P-204", 68.0)
print(patient.id_code)
print(patient.weight)
```
