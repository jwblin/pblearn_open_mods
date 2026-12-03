---
id: intro_pfs_practice.plotting_matplotlib2
type: code
title: Plotting a star's brightness over a transit as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An astronomer records a star's relative brightness during a planetary
transit: `[1.0, 0.98, 0.95, 0.98, 1.0]` at minutes `0`, `10`, `20`,
`30`, `40`. Import `matplotlib.pyplot` under its conventional alias
`plt`. Assign `minutes` the list `[0, 10, 20, 30, 40]` and `brightness`
the list `[1.0, 0.98, 0.95, 0.98, 1.0]`. Create a line plot of
`brightness` (on the *y*-axis) against `minutes` (on the *x*-axis).
There is no need to display the plot (no `plt.show()` needed) -- just
create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 10, 20, 30, 40]
assert list(line.get_ydata()) == [1.0, 0.98, 0.95, 0.98, 1.0]
```

```solution
import matplotlib.pyplot as plt

minutes = [0, 10, 20, 30, 40]
brightness = [1.0, 0.98, 0.95, 0.98, 1.0]
plt.plot(minutes, brightness)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
