---
id: intro_pfs_practice.plot_customization32
type: code
title: Plotting pressure as a blue line with square markers
teaches: plot_customization
requires: plotting_matplotlib
---
Hourly pressure readings are `[1008, 1010, 1009, 1012]` at hours `0`
through `3`. Import `matplotlib.pyplot` under its conventional alias
`plt`. Assign `hours` the list `[0, 1, 2, 3]` and `pressure_hpa` the
list `[1008, 1010, 1009, 1012]`. Plot `pressure_hpa` (on the *y*-axis)
against `hours` (on the *x*-axis) as a solid blue line with a square
marker at each data point, using `plt.plot()`'s compact color-marker-
line format string -- its optional third positional argument, such as
`"k:"` for a black dotted line with no markers. There is no need to
display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3]
assert list(line.get_ydata()) == [1008, 1010, 1009, 1012]
assert line.get_marker() == "s"
assert line.get_color() == "b"
assert line.get_linestyle() == "-"
```

```solution
import matplotlib.pyplot as plt

hours = [0, 1, 2, 3]
pressure_hpa = [1008, 1010, 1009, 1012]
plt.plot(hours, pressure_hpa, "bs-")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
