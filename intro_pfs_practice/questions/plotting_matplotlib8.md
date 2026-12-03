---
id: intro_pfs_practice.plotting_matplotlib8
type: code
title: Plotting a reservoir's water level over a season as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A hydrologist tracks a reservoir's water level (percent of capacity)
across a season: `[95, 88, 70, 55, 60]` at weeks `0`, `4`, `8`, `12`,
`16`. Import `matplotlib.pyplot` under its conventional alias `plt`.
Assign `weeks` the list `[0, 4, 8, 12, 16]` and `level_pct` the list
`[95, 88, 70, 55, 60]`. Create a line plot of `level_pct` (on the
*y*-axis) against `weeks` (on the *x*-axis). There is no need to display
the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 4, 8, 12, 16]
assert list(line.get_ydata()) == [95, 88, 70, 55, 60]
```

```solution
import matplotlib.pyplot as plt

weeks = [0, 4, 8, 12, 16]
level_pct = [95, 88, 70, 55, 60]
plt.plot(weeks, level_pct)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
