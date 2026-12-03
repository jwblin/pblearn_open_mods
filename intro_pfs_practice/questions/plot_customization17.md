---
id: intro_pfs_practice.plot_customization17
type: code
title: Fully labeling a weekly glucose plot
teaches: plot_customization
requires: plotting_matplotlib
---
Glucose readings over a week are `[95, 140, 105, 85, 160, 100, 90]` at
days `0` through `6`. Import `matplotlib.pyplot` under its conventional
alias `plt`. Assign `days` the list `[0, 1, 2, 3, 4, 5, 6]` and
`glucose_mgdl` the list `[95, 140, 105, 85, 160, 100, 90]`. Create a
line plot of `glucose_mgdl` (on the *y*-axis) against `days` (on the
*x*-axis), label the *x*-axis `"Day"`, label the *y*-axis `"Glucose
(mg/dL)"`, and give the plot the title `"Weekly Glucose Trend"`. There
is no need to display the plot (no `plt.show()` needed) -- just create
it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4, 5, 6]
assert list(line.get_ydata()) == [95, 140, 105, 85, 160, 100, 90]
assert ax.get_xlabel() == "Day"
assert ax.get_ylabel() == "Glucose (mg/dL)"
assert ax.get_title() == "Weekly Glucose Trend"
```

```solution
import matplotlib.pyplot as plt

days = [0, 1, 2, 3, 4, 5, 6]
glucose_mgdl = [95, 140, 105, 85, 160, 100, 90]
plt.plot(days, glucose_mgdl)
plt.xlabel("Day")
plt.ylabel("Glucose (mg/dL)")
plt.title("Weekly Glucose Trend")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
