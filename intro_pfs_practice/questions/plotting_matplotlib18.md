---
id: intro_pfs_practice.plotting_matplotlib18
type: code
title: Plotting weld strength against current as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A welding engineer tests `5` welds: `current = [100, 120, 140, 160,
180]` and `strength = [210, 245, 268, 290, 275]`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign `current`
the list `[100, 120, 140, 160, 180]` and `strength` the list `[210, 245,
268, 290, 275]`. Create a plot showing `strength` (on the *y*-axis)
against `current` (on the *x*-axis) as individual points, without
connecting them. There is no need to display the plot (no `plt.show()`
needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.collections) == 1
offsets = ax.collections[0].get_offsets().tolist()
expected = [[100.0, 210.0], [120.0, 245.0], [140.0, 268.0], [160.0, 290.0], [180.0, 275.0]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

current = [100, 120, 140, 160, 180]
strength = [210, 245, 268, 290, 275]
plt.scatter(current, strength)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
