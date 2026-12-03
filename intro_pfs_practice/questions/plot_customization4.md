---
id: intro_pfs_practice.plot_customization4
type: code
title: Giving a tidal-height plot a title
teaches: plot_customization
requires: plotting_matplotlib
---
Tidal height over a day was `[1.2, 2.8, 1.5, 0.3, 1.1]` at hours `0`,
`6`, `12`, `18`, `24`. Import `matplotlib.pyplot` under its conventional
alias `plt`. Assign `hours` the list `[0, 6, 12, 18, 24]` and `tide_m`
the list `[1.2, 2.8, 1.5, 0.3, 1.1]`. Create a line plot of `tide_m` (on
the *y*-axis) against `hours` (on the *x*-axis), then give the plot the
title `"Tidal Height"`. There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 6, 12, 18, 24]
assert list(line.get_ydata()) == [1.2, 2.8, 1.5, 0.3, 1.1]
assert ax.get_title() == "Tidal Height"
```

```solution
import matplotlib.pyplot as plt

hours = [0, 6, 12, 18, 24]
tide_m = [1.2, 2.8, 1.5, 0.3, 1.1]
plt.plot(hours, tide_m)
plt.title("Tidal Height")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
