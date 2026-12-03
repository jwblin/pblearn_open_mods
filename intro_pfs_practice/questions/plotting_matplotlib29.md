---
id: intro_pfs_practice.plotting_matplotlib29
type: code
title: Plotting tremor magnitude against depth as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A seismologist records `5` quakes: `depth_km = [5, 10, 20, 35, 50]` and
`magnitude = [2.1, 2.8, 3.5, 4.2, 4.8]`. Import `matplotlib.pyplot`
under its conventional alias `plt`. Assign `depth_km` the list `[5, 10,
20, 35, 50]` and `magnitude` the list `[2.1, 2.8, 3.5, 4.2, 4.8]`.
Create a plot showing `magnitude` (on the *y*-axis) against `depth_km`
(on the *x*-axis) as individual points, without connecting them. There
is no need to display the plot (no `plt.show()` needed) -- just create
it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.collections) == 1
offsets = ax.collections[0].get_offsets().tolist()
expected = [[5.0, 2.1], [10.0, 2.8], [20.0, 3.5], [35.0, 4.2], [50.0, 4.8]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

depth_km = [5, 10, 20, 35, 50]
magnitude = [2.1, 2.8, 3.5, 4.2, 4.8]
plt.scatter(depth_km, magnitude)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
