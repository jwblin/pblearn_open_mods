---
id: intro_pfs_practice.plotting_matplotlib14
type: code
title: Plotting seismic tremor amplitude over a week as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A seismologist tracks tremor amplitude (in mm/s) over a week of volcanic
unrest: `[0.2, 0.5, 1.1, 0.8, 0.3]` at days `0`, `1`, `2`, `3`, `4`.
Import `matplotlib.pyplot` under its conventional alias `plt`. Assign
`days` the list `[0, 1, 2, 3, 4]` and `amplitude` the list `[0.2, 0.5,
1.1, 0.8, 0.3]`. Create a line plot of `amplitude` (on the *y*-axis)
against `days` (on the *x*-axis). There is no need to display the plot
(no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4]
assert list(line.get_ydata()) == [0.2, 0.5, 1.1, 0.8, 0.3]
```

```solution
import matplotlib.pyplot as plt

days = [0, 1, 2, 3, 4]
amplitude = [0.2, 0.5, 1.1, 0.8, 0.3]
plt.plot(days, amplitude)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
