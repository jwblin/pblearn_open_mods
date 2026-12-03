---
id: intro_pfs_practice.plotting_matplotlib16
type: code
title: Plotting enzyme activity against substrate concentration as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A biochemist measures enzyme activity at different substrate
concentrations: `concentration = [1.0, 2.0, 3.0, 4.0, 5.0]` and
`activity = [0.4, 0.8, 1.1, 1.3, 1.4]`. Import `matplotlib.pyplot` under
its conventional alias `plt`. Assign `concentration` the list `[1.0,
2.0, 3.0, 4.0, 5.0]` and `activity` the list `[0.4, 0.8, 1.1, 1.3,
1.4]`. Create a plot showing `activity` (on the *y*-axis) against
`concentration` (on the *x*-axis) as individual points, without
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
expected = [[1.0, 0.4], [2.0, 0.8], [3.0, 1.1], [4.0, 1.3], [5.0, 1.4]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

concentration = [1.0, 2.0, 3.0, 4.0, 5.0]
activity = [0.4, 0.8, 1.1, 1.3, 1.4]
plt.scatter(concentration, activity)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
