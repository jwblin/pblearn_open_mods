---
id: intro_pfs_practice.plot_customization31
type: code
title: Plotting a forecast as a dotted cyan line with no markers
teaches: plot_customization
requires: plotting_matplotlib
---
A forecasted sea-level-rise trend is `[0.0, 1.2, 2.5, 3.8, 5.0]` cm at
years `0` through `4`. Import `matplotlib.pyplot` under its conventional
alias `plt`. Assign `years` the list `[0, 1, 2, 3, 4]` and
`sea_level_cm` the list `[0.0, 1.2, 2.5, 3.8, 5.0]`. Plot `sea_level_cm`
(on the *y*-axis) against `years` (on the *x*-axis) as a dotted cyan
line with no markers at the data points, using `plt.plot()`'s compact
color-marker-line format string -- its optional third positional
argument, such as `"k:"` for a black dotted line with no markers. There
is no need to display the plot (no `plt.show()` needed) -- just create
it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4]
assert list(line.get_ydata()) == [0.0, 1.2, 2.5, 3.8, 5.0]
assert line.get_marker() == "None"
assert line.get_color() == "c"
assert line.get_linestyle() == ":"
```

```solution
import matplotlib.pyplot as plt

years = [0, 1, 2, 3, 4]
sea_level_cm = [0.0, 1.2, 2.5, 3.8, 5.0]
plt.plot(years, sea_level_cm, "c:")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
