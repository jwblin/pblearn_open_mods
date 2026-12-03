---
id: intro_pfs_practice.classes_basic19
type: code
title: Giving a Antenna class a method that uses its own attributes
teaches: classes_basic
requires: functions_intermed, scope
---
A communications tool bundles an antenna's raw gain and cable loss together with the ability to compute its own net gain. Define a class named `Antenna` whose `__init__` method takes two parameters (besides `self`), `gain_db` and `loss_db`, storing each as an attribute of the same name. Give `Antenna` a method named `net_gain` that takes no parameters (besides `self`) and returns $$G_{net} = \text{gain\_db} - \text{loss\_db}$$, computed from the instance's own `gain_db` and `loss_db`. Create a `Antenna` instance named `ant` with `gain_db` `30` and `loss_db` `8`. Print its net gain.

```starter
# your code here
```

```expected
22
```

```solution
class Antenna:
    def __init__(self, gain_db, loss_db):
        self.gain_db = gain_db
        self.loss_db = loss_db

    def net_gain(self):
        return self.gain_db - self.loss_db


ant = Antenna(30, 8)
print(ant.net_gain())
```
