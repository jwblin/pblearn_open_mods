---
id: intro_pfs_practice.plotting_matplotlib26
type: code
title: Plotting thrust against fuel flow rate as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An aerospace engineer tests `5` burns: `fuel_flow = [2.0, 4.0, 6.0, 8.0,
10.0]` and `thrust_kn = [18.0, 36.5, 54.0, 70.0, 88.5]`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign
`fuel_flow` the list `[2.0, 4.0, 6.0, 8.0, 10.0]` and `thrust_kn` the
list `[18.0, 36.5, 54.0, 70.0, 88.5]`. Create a plot showing `thrust_kn`
(on the *y*-axis) against `fuel_flow` (on the *x*-axis) as individual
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
expected = [[2.0, 18.0], [4.0, 36.5], [6.0, 54.0], [8.0, 70.0], [10.0, 88.5]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

fuel_flow = [2.0, 4.0, 6.0, 8.0, 10.0]
thrust_kn = [18.0, 36.5, 54.0, 70.0, 88.5]
plt.scatter(fuel_flow, thrust_kn)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
