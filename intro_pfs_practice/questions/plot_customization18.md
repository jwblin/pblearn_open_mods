---
id: intro_pfs_practice.plot_customization18
type: code
title: Fully labeling a weekly noise-level plot
teaches: plot_customization
requires: plotting_matplotlib
---
Noise-level readings over a week are `[55, 62, 58, 70, 65, 60, 57]` at
days `0` through `6`. Import `matplotlib.pyplot` under its conventional
alias `plt`. Assign `days` the list `[0, 1, 2, 3, 4, 5, 6]` and
`decibels` the list `[55, 62, 58, 70, 65, 60, 57]`. Create a line plot
of `decibels` (on the *y*-axis) against `days` (on the *x*-axis), label
the *x*-axis `"Day"`, label the *y*-axis `"Noise Level (dB)"`, and give
the plot the title `"Weekly Noise Trend"`. There is no need to display
the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4, 5, 6]
assert list(line.get_ydata()) == [55, 62, 58, 70, 65, 60, 57]
assert ax.get_xlabel() == "Day"
assert ax.get_ylabel() == "Noise Level (dB)"
assert ax.get_title() == "Weekly Noise Trend"
```

```solution
import matplotlib.pyplot as plt

days = [0, 1, 2, 3, 4, 5, 6]
decibels = [55, 62, 58, 70, 65, 60, 57]
plt.plot(days, decibels)
plt.xlabel("Day")
plt.ylabel("Noise Level (dB)")
plt.title("Weekly Noise Trend")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
