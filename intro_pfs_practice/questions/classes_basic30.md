---
id: intro_pfs_practice.classes_basic30
type: code
title: Giving a SignalPath class two methods built from the same attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A communications tool bundles a signal path's gain and loss together with the ability to compute both its net gain and its total decibel swing on demand. Define a class named `SignalPath` whose `__init__` method takes two parameters (besides `self`), `gain` and `loss`, storing each as an attribute of the same name. Give `SignalPath` two methods, `net_gain` and `total_db`, each taking no parameters besides `self`: `net_gain` returns `gain - loss`, and `total_db` returns `gain + loss` -- both computed from the instance's own `gain` and `loss`. Create a `SignalPath` instance named `path` with `gain` `20` and `loss` `5`. Print its net gain, then print its total db.

```starter
# your code here
```

```expected
15
25
```

```solution
class SignalPath:
    def __init__(self, gain, loss):
        self.gain = gain
        self.loss = loss

    def net_gain(self):
        return self.gain - self.loss

    def total_db(self):
        return self.gain + self.loss


path = SignalPath(20, 5)
print(path.net_gain())
print(path.total_db())
```
