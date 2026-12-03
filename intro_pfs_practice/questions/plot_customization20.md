---
id: intro_pfs_practice.plot_customization20
type: code
title: Plotting measurements as green triangles with no connecting line
teaches: plot_customization
requires: plotting_matplotlib
---
Four measurements are `[8, 14, 11, 17]`, taken at sample numbers `0`
through `3`. Import `matplotlib.pyplot` under its conventional alias
`plt`. Assign `samples` the list `[0, 1, 2, 3]` and `values` the list
`[8, 14, 11, 17]`. Plot `values` (on the *y*-axis) against `samples` (on
the *x*-axis) as green triangles only, with no line connecting them,
using `plt.plot()`'s compact color-marker-line format string -- its
optional third positional argument, such as `"k:"` for a black dotted
line with no markers. There is no need to display the plot (no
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
assert list(line.get_ydata()) == [8, 14, 11, 17]
assert line.get_marker() == "^"
assert line.get_color() == "g"
assert line.get_linestyle() == "None"
```

```solution
import matplotlib.pyplot as plt

samples = [0, 1, 2, 3]
values = [8, 14, 11, 17]
plt.plot(samples, values, "g^")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
