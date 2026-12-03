---
id: intro_pfs_practice.classes_basic47
type: code
title: Storing a derived attribute computed once in __init__ (Interval)
teaches: classes_basic
requires: functions_intermed, scope
---
A scheduling tool bundles a time interval's length in seconds with its length in minutes, computed once, up front, rather than recomputing it every time it's needed. Define a class named `Interval` whose `__init__` method takes one parameter (besides `self`), `seconds`: store `seconds` as an attribute of the same name, and also store a second attribute, `minutes`, set to `seconds` divided by `60`, computed right there in `__init__` rather than in a separate method. Create a `Interval` instance named `iv` with `seconds` `180`, then print its minutes.

```starter
# your code here
```

```expected
3.0
```

```solution
class Interval:
    def __init__(self, seconds):
        self.seconds = seconds
        self.minutes = seconds / 60


iv = Interval(180)
print(iv.minutes)
```
