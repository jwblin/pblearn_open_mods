---
id: intro_pfs_practice.plot_customization22
type: code
title: Drawing a forecasted glacier-retreat trend as a dashed line
teaches: plot_customization
requires: plotting_matplotlib
---
A forecasted (not yet measured) glacier retreat trend is `[0, 12, 25,
40]` meters at years `0` through `3`. Import `matplotlib.pyplot` under
its conventional alias `plt`. Assign `years` the list `[0, 1, 2, 3]` and
`retreat_m` the list `[0, 12, 25, 40]`. Create a line plot of
`retreat_m` (on the *y*-axis) against `years` (on the *x*-axis), drawn
as a dashed line rather than a solid one, to distinguish it visually
from measured data. There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3]
assert list(line.get_ydata()) == [0, 12, 25, 40]
assert line.get_linestyle() == "--"
```

```solution
import matplotlib.pyplot as plt

years = [0, 1, 2, 3]
retreat_m = [0, 12, 25, 40]
plt.plot(years, retreat_m, linestyle="--")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
