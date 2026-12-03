---
id: intro_pfs_practice.plotting_matplotlib17
type: code
title: Plotting star color against luminosity as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An astronomer records paired measurements for `5` stars: `color_index =
[0.2, 0.5, 0.9, 1.2, 1.5]` and `luminosity = [12.5, 8.1, 3.4, 1.0,
0.3]`. Import `matplotlib.pyplot` under its conventional alias `plt`.
Assign `color_index` the list `[0.2, 0.5, 0.9, 1.2, 1.5]` and
`luminosity` the list `[12.5, 8.1, 3.4, 1.0, 0.3]`. Create a plot
showing `luminosity` (on the *y*-axis) against `color_index` (on the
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
expected = [[0.2, 12.5], [0.5, 8.1], [0.9, 3.4], [1.2, 1.0], [1.5, 0.3]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

color_index = [0.2, 0.5, 0.9, 1.2, 1.5]
luminosity = [12.5, 8.1, 3.4, 1.0, 0.3]
plt.scatter(color_index, luminosity)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
