---
id: intro_pfs_practice.plotting_matplotlib1
type: code
title: Plotting a titration's pH as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
During a titration, pH was recorded once per mL of titrant added: `[3.2,
3.8, 4.5, 6.8, 9.1]` at `0`, `5`, `10`, `15`, `20` mL. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign
`volume_ml` the list `[0, 5, 10, 15, 20]` and `ph` the list `[3.2, 3.8,
4.5, 6.8, 9.1]`. Create a line plot of `ph` (on the *y*-axis) against
`volume_ml` (on the *x*-axis). There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 5, 10, 15, 20]
assert list(line.get_ydata()) == [3.2, 3.8, 4.5, 6.8, 9.1]
```

```solution
import matplotlib.pyplot as plt

volume_ml = [0, 5, 10, 15, 20]
ph = [3.2, 3.8, 4.5, 6.8, 9.1]
plt.plot(volume_ml, ph)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
