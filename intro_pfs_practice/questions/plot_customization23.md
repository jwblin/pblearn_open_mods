---
id: intro_pfs_practice.plot_customization23
type: code
title: Drawing a forecasted crop-yield trend as a dashed line
teaches: plot_customization
requires: plotting_matplotlib
---
A forecasted (not yet measured) crop-yield trend is `[40, 48, 55, 60]`
bushels at seasons `0` through `3`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `seasons` the list `[0, 1, 2, 3]` and
`yield_bu` the list `[40, 48, 55, 60]`. Create a line plot of `yield_bu`
(on the *y*-axis) against `seasons` (on the *x*-axis), drawn as a dashed
line rather than a solid one, to distinguish it visually from measured
data. There is no need to display the plot (no `plt.show()` needed) --
just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3]
assert list(line.get_ydata()) == [40, 48, 55, 60]
assert line.get_linestyle() == "--"
```

```solution
import matplotlib.pyplot as plt

seasons = [0, 1, 2, 3]
yield_bu = [40, 48, 55, 60]
plt.plot(seasons, yield_bu, linestyle="--")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
