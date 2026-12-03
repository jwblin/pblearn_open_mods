---
id: intro_pfs_practice.plotting_matplotlib9
type: code
title: Plotting crop canopy cover over the growing season as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An agronomist records crop canopy cover (percent) over the growing
season: `[5, 25, 55, 80, 90]` at weeks `0`, `3`, `6`, `9`, `12`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign `weeks`
the list `[0, 3, 6, 9, 12]` and `canopy_pct` the list `[5, 25, 55, 80,
90]`. Create a line plot of `canopy_pct` (on the *y*-axis) against
`weeks` (on the *x*-axis). There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 3, 6, 9, 12]
assert list(line.get_ydata()) == [5, 25, 55, 80, 90]
```

```solution
import matplotlib.pyplot as plt

weeks = [0, 3, 6, 9, 12]
canopy_pct = [5, 25, 55, 80, 90]
plt.plot(weeks, canopy_pct)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
