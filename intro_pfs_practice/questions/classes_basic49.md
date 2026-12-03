---
id: intro_pfs_practice.classes_basic49
type: code
title: Storing a derived attribute computed once in __init__ (Population)
teaches: classes_basic
requires: functions_intermed, scope
---
A population-model tool bundles a colony's initial count with its count after one doubling, computed once, up front, rather than recomputing it every time it's needed. Define a class named `Population` whose `__init__` method takes one parameter (besides `self`), `initial_count`: store `initial_count` as an attribute of the same name, and also store a second attribute, `doubled`, set to twice `initial_count`, computed right there in `__init__` rather than in a separate method. Create a `Population` instance named `pop` with `initial_count` `50`, then print its doubled.

```starter
# your code here
```

```expected
100
```

```solution
class Population:
    def __init__(self, initial_count):
        self.initial_count = initial_count
        self.doubled = initial_count * 2


pop = Population(50)
print(pop.doubled)
```
