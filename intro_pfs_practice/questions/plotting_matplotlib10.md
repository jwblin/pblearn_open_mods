---
id: intro_pfs_practice.plotting_matplotlib10
type: code
title: Plotting a rover's distance traveled as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A robotics team logs a rover's cumulative distance traveled (in meters)
over a test run: `[0.0, 3.5, 7.0, 10.5, 14.0]` at seconds `0`, `10`,
`20`, `30`, `40`. Import `matplotlib.pyplot` under its conventional
alias `plt`. Assign `seconds` the list `[0, 10, 20, 30, 40]` and
`distance_m` the list `[0.0, 3.5, 7.0, 10.5, 14.0]`. Create a line plot
of `distance_m` (on the *y*-axis) against `seconds` (on the *x*-axis).
There is no need to display the plot (no `plt.show()` needed) -- just
create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 10, 20, 30, 40]
assert list(line.get_ydata()) == [0.0, 3.5, 7.0, 10.5, 14.0]
```

```solution
import matplotlib.pyplot as plt

seconds = [0, 10, 20, 30, 40]
distance_m = [0.0, 3.5, 7.0, 10.5, 14.0]
plt.plot(seconds, distance_m)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
