---
id: intro_pfs_practice.plotting_matplotlib3
type: code
title: Plotting a beam's deflection under increasing load as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A structural engineer measures a beam's deflection (in mm) under
increasing load (in kN): deflection `[0.0, 1.2, 2.8, 5.1, 8.4]` at loads
`0`, `10`, `20`, `30`, `40`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `load_kn` the list `[0, 10, 20, 30,
40]` and `deflection_mm` the list `[0.0, 1.2, 2.8, 5.1, 8.4]`. Create a
line plot of `deflection_mm` (on the *y*-axis) against `load_kn` (on the
*x*-axis). There is no need to display the plot (no `plt.show()` needed)
-- just create it.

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
```

```solution
import matplotlib.pyplot as plt

load_kn = [0, 10, 20, 30, 40]
deflection_mm = [0.0, 1.2, 2.8, 5.1, 8.4]
plt.plot(load_kn, deflection_mm)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
