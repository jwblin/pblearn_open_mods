---
id: intro_pfs_practice.plotting_matplotlib12
type: code
title: Plotting new case counts over an outbreak as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An epidemiologist tracks new case counts over an outbreak: `[5, 22, 48,
60, 35]` at days `0`, `7`, `14`, `21`, `28`. Import `matplotlib.pyplot`
under its conventional alias `plt`. Assign `days` the list `[0, 7, 14,
21, 28]` and `new_cases` the list `[5, 22, 48, 60, 35]`. Create a line
plot of `new_cases` (on the *y*-axis) against `days` (on the *x*-axis).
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
assert list(line.get_xdata()) == [0, 7, 14, 21, 28]
assert list(line.get_ydata()) == [5, 22, 48, 60, 35]
```

```solution
import matplotlib.pyplot as plt

days = [0, 7, 14, 21, 28]
new_cases = [5, 22, 48, 60, 35]
plt.plot(days, new_cases)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
