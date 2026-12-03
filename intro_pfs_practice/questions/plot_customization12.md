---
id: intro_pfs_practice.plot_customization12
type: code
title: Marking each data point with a circle on a canopy-cover plot
teaches: plot_customization
requires: plotting_matplotlib
---
Four canopy-cover measurements are `[20, 35, 55, 70]`, taken at week
numbers `0` through `3`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `weeks` the list `[0, 1, 2, 3]` and
`canopy_pct` the list `[20, 35, 55, 70]`. Create a line plot of
`canopy_pct` (on the *y*-axis) against `weeks` (on the *x*-axis), with
each individual data point also marked with a circle so the actual
measured locations stand out along the line. There is no need to display
the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3]
assert list(line.get_ydata()) == [20, 35, 55, 70]
assert line.get_marker() == "o"
```

```solution
import matplotlib.pyplot as plt

weeks = [0, 1, 2, 3]
canopy_pct = [20, 35, 55, 70]
plt.plot(weeks, canopy_pct, marker="o")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
