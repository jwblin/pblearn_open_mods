---
id: intro_pfs_practice.plot_customization16
type: code
title: Fully labeling a weekly salinity plot
teaches: plot_customization
requires: plotting_matplotlib
---
Salinity readings over a week are `[34, 33, 35, 32, 36, 34, 33]` at days
`0` through `6`. Import `matplotlib.pyplot` under its conventional alias
`plt`. Assign `days` the list `[0, 1, 2, 3, 4, 5, 6]` and `salinity_ppt`
the list `[34, 33, 35, 32, 36, 34, 33]`. Create a line plot of
`salinity_ppt` (on the *y*-axis) against `days` (on the *x*-axis), label
the *x*-axis `"Day"`, label the *y*-axis `"Salinity (ppt)"`, and give
the plot the title `"Weekly Salinity Trend"`. There is no need to
display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4, 5, 6]
assert list(line.get_ydata()) == [34, 33, 35, 32, 36, 34, 33]
assert ax.get_xlabel() == "Day"
assert ax.get_ylabel() == "Salinity (ppt)"
assert ax.get_title() == "Weekly Salinity Trend"
```

```solution
import matplotlib.pyplot as plt

days = [0, 1, 2, 3, 4, 5, 6]
salinity_ppt = [34, 33, 35, 32, 36, 34, 33]
plt.plot(days, salinity_ppt)
plt.xlabel("Day")
plt.ylabel("Salinity (ppt)")
plt.title("Weekly Salinity Trend")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
