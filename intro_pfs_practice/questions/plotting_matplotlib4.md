---
id: intro_pfs_practice.plotting_matplotlib4
type: code
title: Plotting a patient's heart rate during recovery as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A physician records a patient's heart rate (in bpm) once per minute
during recovery: `[140, 120, 105, 95, 88]` at minutes `0` through `4`.
Import `matplotlib.pyplot` under its conventional alias `plt`. Assign
`minutes` the list `[0, 1, 2, 3, 4]` and `heart_rate` the list `[140,
120, 105, 95, 88]`. Create a line plot of `heart_rate` (on the *y*-axis)
against `minutes` (on the *x*-axis). There is no need to display the
plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4]
assert list(line.get_ydata()) == [140, 120, 105, 95, 88]
```

```solution
import matplotlib.pyplot as plt

minutes = [0, 1, 2, 3, 4]
heart_rate = [140, 120, 105, 95, 88]
plt.plot(minutes, heart_rate)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
