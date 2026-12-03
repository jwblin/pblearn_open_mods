---
id: intro_pfs_practice.plotting_matplotlib13
type: code
title: Plotting ambient noise level through a workday as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An acoustics engineer records ambient noise level (in dB) through a
workday: `[45, 62, 75, 68, 50]` at hours `8`, `10`, `12`, `14`, `16`.
Import `matplotlib.pyplot` under its conventional alias `plt`. Assign
`hour_of_day` the list `[8, 10, 12, 14, 16]` and `decibels` the list
`[45, 62, 75, 68, 50]`. Create a line plot of `decibels` (on the
*y*-axis) against `hour_of_day` (on the *x*-axis). There is no need to
display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [8, 10, 12, 14, 16]
assert list(line.get_ydata()) == [45, 62, 75, 68, 50]
```

```solution
import matplotlib.pyplot as plt

hour_of_day = [8, 10, 12, 14, 16]
decibels = [45, 62, 75, 68, 50]
plt.plot(hour_of_day, decibels)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
