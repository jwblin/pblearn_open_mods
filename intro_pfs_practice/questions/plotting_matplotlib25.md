---
id: intro_pfs_practice.plotting_matplotlib25
type: code
title: Plotting servo error against command angle as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A robotics engineer tests `5` servo commands: `command_deg = [0, 45, 90,
135, 180]` and `error_deg = [0.1, 0.3, 0.5, 0.4, 0.2]`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign
`command_deg` the list `[0, 45, 90, 135, 180]` and `error_deg` the list
`[0.1, 0.3, 0.5, 0.4, 0.2]`. Create a plot showing `error_deg` (on the
*y*-axis) against `command_deg` (on the *x*-axis) as individual points,
without connecting them. There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.collections) == 1
offsets = ax.collections[0].get_offsets().tolist()
expected = [[0.0, 0.1], [45.0, 0.3], [90.0, 0.5], [135.0, 0.4], [180.0, 0.2]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

command_deg = [0, 45, 90, 135, 180]
error_deg = [0.1, 0.3, 0.5, 0.4, 0.2]
plt.scatter(command_deg, error_deg)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
