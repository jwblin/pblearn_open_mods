---
id: intro_pfs_practice.plotting_matplotlib27
type: code
title: Plotting case counts against population density as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An epidemiologist records `5` regions: `density = [100, 300, 500, 700,
900]` and `cases_per_1000 = [2.0, 4.5, 7.0, 9.5, 12.0]`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign `density`
the list `[100, 300, 500, 700, 900]` and `cases_per_1000` the list
`[2.0, 4.5, 7.0, 9.5, 12.0]`. Create a plot showing `cases_per_1000` (on
the *y*-axis) against `density` (on the *x*-axis) as individual points,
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
expected = [[100.0, 2.0], [300.0, 4.5], [500.0, 7.0], [700.0, 9.5], [900.0, 12.0]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

density = [100, 300, 500, 700, 900]
cases_per_1000 = [2.0, 4.5, 7.0, 9.5, 12.0]
plt.scatter(density, cases_per_1000)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
