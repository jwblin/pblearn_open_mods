---
id: intro_pfs_practice.plotting_matplotlib30
type: code
title: Plotting condensation against humidity as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A horticulturist tests `5` greenhouse readings: `humidity_pct = [40, 55,
70, 85, 95]` and `condensation_ml = [0.5, 1.2, 2.5, 4.0, 5.5]`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign
`humidity_pct` the list `[40, 55, 70, 85, 95]` and `condensation_ml` the
list `[0.5, 1.2, 2.5, 4.0, 5.5]`. Create a plot showing
`condensation_ml` (on the *y*-axis) against `humidity_pct` (on the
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
expected = [[40.0, 0.5], [55.0, 1.2], [70.0, 2.5], [85.0, 4.0], [95.0, 5.5]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

humidity_pct = [40, 55, 70, 85, 95]
condensation_ml = [0.5, 1.2, 2.5, 4.0, 5.5]
plt.scatter(humidity_pct, condensation_ml)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
