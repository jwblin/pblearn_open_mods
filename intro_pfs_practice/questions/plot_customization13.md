---
id: intro_pfs_practice.plot_customization13
type: code
title: Drawing a declining reservoir level line in red
teaches: plot_customization
requires: plotting_matplotlib
---
A reservoir's water level was measured as `[95, 88, 70, 55, 40]` at
weeks `0` through `4`. Import `matplotlib.pyplot` under its conventional
alias `plt`. Assign `weeks` the list `[0, 1, 2, 3, 4]` and `level_pct`
the list `[95, 88, 70, 55, 40]`. Create a line plot of `level_pct` (on
the *y*-axis) against `weeks` (on the *x*-axis), drawn in red to flag it
as an out-of-spec trend. There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4]
assert list(line.get_ydata()) == [95, 88, 70, 55, 40]
assert line.get_color() == "red"
```

```solution
import matplotlib.pyplot as plt

weeks = [0, 1, 2, 3, 4]
level_pct = [95, 88, 70, 55, 40]
plt.plot(weeks, level_pct, color="red")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
