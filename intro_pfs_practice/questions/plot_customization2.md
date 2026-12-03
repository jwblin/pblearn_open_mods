---
id: intro_pfs_practice.plot_customization2
type: code
title: Labeling a beam-deflection plot's axes with units
teaches: plot_customization
requires: plotting_matplotlib
---
A beam's deflection under load was `[0.0, 1.2, 2.8, 5.1, 8.4]` mm at
loads `0`, `10`, `20`, `30`, `40` kN. Import `matplotlib.pyplot` under
its conventional alias `plt`. Assign `load_kn` the list `[0, 10, 20, 30,
40]` and `deflection_mm` the list `[0.0, 1.2, 2.8, 5.1, 8.4]`. Create a
line plot of `deflection_mm` (on the *y*-axis) against `load_kn` (on the
*x*-axis), then label the *x*-axis `"Load (kN)"` and the *y*-axis
`"Deflection (mm)"`. There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 10, 20, 30, 40]
assert list(line.get_ydata()) == [0.0, 1.2, 2.8, 5.1, 8.4]
assert ax.get_xlabel() == "Load (kN)"
assert ax.get_ylabel() == "Deflection (mm)"
```

```solution
import matplotlib.pyplot as plt

load_kn = [0, 10, 20, 30, 40]
deflection_mm = [0.0, 1.2, 2.8, 5.1, 8.4]
plt.plot(load_kn, deflection_mm)
plt.xlabel("Load (kN)")
plt.ylabel("Deflection (mm)")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
