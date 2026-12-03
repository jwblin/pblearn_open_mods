---
id: intro_pfs_practice.plotting_matplotlib7
type: code
title: Plotting tidal height over a day as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An oceanographer records tidal height (in meters) through a day: `[1.2,
2.8, 1.5, 0.3, 1.1]` at hours `0`, `6`, `12`, `18`, `24`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign `hours`
the list `[0, 6, 12, 18, 24]` and `tide_m` the list `[1.2, 2.8, 1.5,
0.3, 1.1]`. Create a line plot of `tide_m` (on the *y*-axis) against
`hours` (on the *x*-axis). There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 6, 12, 18, 24]
assert list(line.get_ydata()) == [1.2, 2.8, 1.5, 0.3, 1.1]
```

```solution
import matplotlib.pyplot as plt

hours = [0, 6, 12, 18, 24]
tide_m = [1.2, 2.8, 1.5, 0.3, 1.1]
plt.plot(hours, tide_m)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
