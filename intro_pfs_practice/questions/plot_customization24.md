---
id: intro_pfs_practice.plot_customization24
type: code
title: Drawing a thicker line to highlight a key seismic result
teaches: plot_customization
requires: plotting_matplotlib
---
A key seismic amplitude result is `[0.3, 0.8, 0.5, 1.0]` at trial
numbers `0` through `3`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `trials` the list `[0, 1, 2, 3]` and
`amplitude` the list `[0.3, 0.8, 0.5, 1.0]`. Create a line plot of
`amplitude` (on the *y*-axis) against `trials` (on the *x*-axis), drawn
`4` points wide so it stands out from the default line weight. There is
no need to display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3]
assert list(line.get_ydata()) == [0.3, 0.8, 0.5, 1.0]
assert line.get_linewidth() == 4
```

```solution
import matplotlib.pyplot as plt

trials = [0, 1, 2, 3]
amplitude = [0.3, 0.8, 0.5, 1.0]
plt.plot(trials, amplitude, linewidth=4)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
