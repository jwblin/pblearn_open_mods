---
id: intro_pfs_practice.plot_customization14
type: code
title: Drawing a radon-concentration line in orange as a warning
teaches: plot_customization
requires: plotting_matplotlib
---
A basement's radon concentration was measured as `[2.1, 3.5, 4.8, 6.0,
7.2]` at days `0` through `4`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `days` the list `[0, 1, 2, 3, 4]` and
`radon_pcil` the list `[2.1, 3.5, 4.8, 6.0, 7.2]`. Create a line plot of
`radon_pcil` (on the *y*-axis) against `days` (on the *x*-axis), drawn
in orange as a warning that levels are rising. There is no need to
display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4]
assert list(line.get_ydata()) == [2.1, 3.5, 4.8, 6.0, 7.2]
assert line.get_color() == "orange"
```

```solution
import matplotlib.pyplot as plt

days = [0, 1, 2, 3, 4]
radon_pcil = [2.1, 3.5, 4.8, 6.0, 7.2]
plt.plot(days, radon_pcil, color="orange")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
