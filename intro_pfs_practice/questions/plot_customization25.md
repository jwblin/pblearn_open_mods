---
id: intro_pfs_practice.plot_customization25
type: code
title: Drawing a thicker line to highlight a key dosage result
teaches: plot_customization
requires: plotting_matplotlib
---
A key dosage-response result is `[0.1, 0.4, 0.7, 0.9]` at trial numbers
`0` through `3`. Import `matplotlib.pyplot` under its conventional alias
`plt`. Assign `trials` the list `[0, 1, 2, 3]` and `response` the list
`[0.1, 0.4, 0.7, 0.9]`. Create a line plot of `response` (on the
*y*-axis) against `trials` (on the *x*-axis), drawn `3` points wide so
it stands out from the default line weight. There is no need to display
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
assert list(line.get_ydata()) == [0.1, 0.4, 0.7, 0.9]
assert line.get_linewidth() == 3
```

```solution
import matplotlib.pyplot as plt

trials = [0, 1, 2, 3]
response = [0.1, 0.4, 0.7, 0.9]
plt.plot(trials, response, linewidth=3)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
