---
id: intro_pfs_practice.plotting_matplotlib21
type: code
title: Plotting cooling rate against alloy composition as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A metallurgist tests `5` alloy samples: `copper_pct = [5, 10, 15, 20,
25]` and `cooling_rate = [12.0, 15.5, 18.0, 20.5, 22.0]`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign
`copper_pct` the list `[5, 10, 15, 20, 25]` and `cooling_rate` the list
`[12.0, 15.5, 18.0, 20.5, 22.0]`. Create a plot showing `cooling_rate`
(on the *y*-axis) against `copper_pct` (on the *x*-axis) as individual
points, without connecting them. There is no need to display the plot
(no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.collections) == 1
offsets = ax.collections[0].get_offsets().tolist()
expected = [[5.0, 12.0], [10.0, 15.5], [15.0, 18.0], [20.0, 20.5], [25.0, 22.0]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

copper_pct = [5, 10, 15, 20, 25]
cooling_rate = [12.0, 15.5, 18.0, 20.5, 22.0]
plt.scatter(copper_pct, cooling_rate)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
