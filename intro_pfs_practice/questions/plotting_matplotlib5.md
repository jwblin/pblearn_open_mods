---
id: intro_pfs_practice.plotting_matplotlib5
type: code
title: Plotting drug plasma concentration over time as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A pharmacologist tracks a drug's plasma concentration (in mg/L) over
time: `[0.0, 8.5, 6.2, 4.5, 3.3]` at hours `0`, `1`, `2`, `3`, `4`.
Import `matplotlib.pyplot` under its conventional alias `plt`. Assign
`hours` the list `[0, 1, 2, 3, 4]` and `concentration` the list `[0.0,
8.5, 6.2, 4.5, 3.3]`. Create a line plot of `concentration` (on the
*y*-axis) against `hours` (on the *x*-axis). There is no need to display
the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4]
assert list(line.get_ydata()) == [0.0, 8.5, 6.2, 4.5, 3.3]
```

```solution
import matplotlib.pyplot as plt

hours = [0, 1, 2, 3, 4]
concentration = [0.0, 8.5, 6.2, 4.5, 3.3]
plt.plot(hours, concentration)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
