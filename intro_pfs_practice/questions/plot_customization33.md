---
id: intro_pfs_practice.plot_customization33
type: code
title: Plotting voltage as a red line with circle markers
teaches: plot_customization
requires: plotting_matplotlib
---
Hourly voltage readings are `[3.6, 3.7, 3.5, 3.8]` at hours `0` through
`3`. Import `matplotlib.pyplot` under its conventional alias `plt`.
Assign `hours` the list `[0, 1, 2, 3]` and `voltage` the list `[3.6,
3.7, 3.5, 3.8]`. Plot `voltage` (on the *y*-axis) against `hours` (on
the *x*-axis) as a solid red line with a circle marker at each data
point, using `plt.plot()`'s compact color-marker-line format string --
its optional third positional argument, such as `"k:"` for a black
dotted line with no markers. There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3]
assert list(line.get_ydata()) == [3.6, 3.7, 3.5, 3.8]
assert line.get_marker() == "o"
assert line.get_color() == "r"
assert line.get_linestyle() == "-"
```

```solution
import matplotlib.pyplot as plt

hours = [0, 1, 2, 3]
voltage = [3.6, 3.7, 3.5, 3.8]
plt.plot(hours, voltage, "ro-")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
