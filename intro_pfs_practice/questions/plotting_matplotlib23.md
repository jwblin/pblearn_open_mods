---
id: intro_pfs_practice.plotting_matplotlib23
type: code
title: Plotting infiltration rate against soil clay content as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A hydrologist tests `5` soil samples: `clay_pct = [5, 15, 25, 35, 45]`
and `infiltration_rate = [8.5, 6.0, 4.0, 2.5, 1.2]`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign
`clay_pct` the list `[5, 15, 25, 35, 45]` and `infiltration_rate` the
list `[8.5, 6.0, 4.0, 2.5, 1.2]`. Create a plot showing
`infiltration_rate` (on the *y*-axis) against `clay_pct` (on the
*x*-axis) as individual points, without connecting them. There is no
need to display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.collections) == 1
offsets = ax.collections[0].get_offsets().tolist()
expected = [[5.0, 8.5], [15.0, 6.0], [25.0, 4.0], [35.0, 2.5], [45.0, 1.2]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

clay_pct = [5, 15, 25, 35, 45]
infiltration_rate = [8.5, 6.0, 4.0, 2.5, 1.2]
plt.scatter(clay_pct, infiltration_rate)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
