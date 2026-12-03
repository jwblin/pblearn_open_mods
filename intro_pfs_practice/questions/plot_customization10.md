---
id: intro_pfs_practice.plot_customization10
type: code
title: Marking each data point with a circle on a seismic plot
teaches: plot_customization
requires: plotting_matplotlib
---
Four seismic amplitude readings are `[0.2, 0.5, 0.3, 0.6]`, taken at
sample numbers `0` through `3`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `samples` the list `[0, 1, 2, 3]` and
`amplitude` the list `[0.2, 0.5, 0.3, 0.6]`. Create a line plot of
`amplitude` (on the *y*-axis) against `samples` (on the *x*-axis), with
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
assert list(line.get_ydata()) == [0.2, 0.5, 0.3, 0.6]
assert line.get_marker() == "o"
```

```solution
import matplotlib.pyplot as plt

samples = [0, 1, 2, 3]
amplitude = [0.2, 0.5, 0.3, 0.6]
plt.plot(samples, amplitude, marker="o")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
